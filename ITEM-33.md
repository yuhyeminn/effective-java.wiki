# 아이템 33. 타입 안전 이종 컨테이너를 고려하라
 
<br/>
 
제네릭은 Set<E>, Map<K, V> 등의 컬렉션과 ThreadLocal<T>, AtomicReference<T> 등의 단일원소 컨테이너에도 흔히 쓰인다.

- 이런 쓰임에서 매개변수화되는 대상은 원소가 아닌 컨테이너 자신
- 따라서 하나의 컨테이너에서 매개변수화 할 수 있는 타입의 수가 제한됨
 
<br/>
 
## 타입 안전 이종 컨테이너 패턴

데이터베이스의 행은 임의 개수의 열을 가지는데, 모든 열을 타입 안전하게 이용할 수 있게 하려면?

**컨테이너 대신 키를 매개변수화한 다음, 컨테이너에 값을 넣거나 뺄 때 매개변수화한 키를 함께 제공해주면 된다.** 이렇게 하면 제네릭 타입 시스템이 **값의 타입이 키와 같음을 보장**해 줄 것이다. 

→ 이러한 설계방식을 **타입 안전 이종 컨테이너 패턴(type safe heterogeneous container pattern)**이라 한다.
 
<br/>
 
### 예제. Favorites 클래스

타입별로 즐겨 찾는 인스턴스를 저장하고 검색할 수 있는 Favorites 클래스

- 각 타입의 Class 객체를 매개변수화한 키 역할로 사용하면 됨
    - class의 클래스가 제네릭이기 때문 
    → class의 리터럴 타입은 `Class<T>`
        ( String.class의 타입은 Class<String>, Integer의 타입은 Class<Integer> )
    - 컴파일타임 타입 정보와 런타임 타입 정보를 알아내기 위해 메소드들이 주고받는 class 리터럴을 `타입 토큰(type token)`이라 함

```java
// 타입 안전 이종 컨테이너 패턴 - API
// Favorites의 API - 키가 매개변수화된 점만 빼면 일반 맵과 비슷함
public class Favorites {
    public <T> void putFavorite(Class<T> type, T instance);
    public <T> T getFavorite(Class<T> type);
}
```

```java
// 타입 안전 이종 컨테이너 패턴 - 클라이언트
public static void amin(Stringp[] args) {
    Favorites f = new Favorites();
    
    f.putFavorite(String.class, "Java");
    f.putFavorite(Integer.class, 0xcafebabe);
    f.putFavorite(Class.class, Favorite.class);
    
    String favoriteString = f.getFavorite(String.class);
    int favoriteInteger = f.getFavorite(Integer.class);
    Class<?> favoriteClass = f.getFavorite(Class.class);
    
    System.out.printf("%s %x %s%n", favoriteString,
                      favoriteInteger, favoriteClass.getName());
    // 출력
    // Java cafebabe Favorites
}
```

Favorite 인스턴스는 타입 안전하다. ( String을 요청했는데 Integer를 반환하는 일은 절대 없음 )

또한, 모든 키의 타입이 제각각이라 일반적인 맵과 달리 여러 가지 타입의 원소를 담을 수 있다.

**→ Favorite는 타입 안전 이종컨테이너**

```java
// 타입 안전 이종 컨테이너 패턴 - 구현
public class Favorites {
    private Map<Class<?>, Object> favorites = new HashMap<>();

    public <T> void putFavorite(Class<T> type, T instance) {
        favorites.put(Objects.requireNonNull(type), instance);
    }

    public <T> T getFavorite(Class<T> type) {
        return type.cast(favorites.get(type));
    }
}
```

- favorites의 타입이 Map<Class<?>, Object>으로, 와일드카드 타입이 중첩됨
    - 맵이 아니라 키가 와일드카드 타입인 것 → 모든 키가 서로 다른 매개변수화 타입일 수 있음
- favorites 맵의 값 타입은 단순히 Object
    - 키와 값 사이의 타입 관계를 보증하지 않음 
    ( =모든 값이 키로 명시한 타입임을 보증하지 않음 )
 
<br/>
 
🔍 `putFavorite` 구현

**주어진 Class 객체와 즐겨찾기 인스턴스를 favorite에 추가해 관계를 지음**

- 키와 값 사이의 `타입 링크(type linkag)` 정보는 버려짐
    - 그 값이 그 키 타입의 인스턴스라는 정보가 사라짐
- 하지만 getFavorite 메소드에서 되살릴 수 있으니 상관 없음
 
<br/>
 
🔍 `getFavorite` 구현

- 먼저, 주어진 Class 객체에 해당하는 값을 favorites 맵에서 꺼냄
- 이 객체의 타입은 맵의 값 타입인 Object이지만 T로 바꿔 반환해야 함

**→ Class의 cast 메소드를 사용해 이 객체 참조를 Class 객체가 가리키는 타입으로 동적 형변환함**
 
<br/>
 
🔍 `cast` 메소드

단순히 주어진 인수가 Class객체가 알려주는 타입의 인스턴스인지를 검사한 다음, 맞으면 그 인수를 그대로 반환하고, 아니면 ClassCastException을 던진다. (형변환 연산자의 동적 버전)

- favorites 맵 안의 값은 해당 키의 타입과 항상 일치하므로 인수를 그대로 반환함
- 그럼 cast 메소드를 굳이 왜 사용할까?

    → cast 메소드의 시그니처가 Class 클래스가 제네릭이라는 이점을 완벽히 활용하기 때문

    ```java
    public class Class<T> {
        T cast(Object obj);
    }
    ```

    cast의 반환 타입은 Class 객체의 타입 매개변수와 같음

    → 이것이 getFavorite 메소드에 필요한 기능으로, T로 비검사 형변환하는 손실 없이도 Favorites를 타입 안전하게 만듦
 
<br/>
 
**💡 Favorites 클래스의 제약**

1. **악의적인 클라이언트가 Class 객체를 `로 타입`으로 넘기면 Favorites 인스턴스의 타입 안전성이 쉽게 깨진다.**
    - 이 클라이언트 코드에서는 컴파일할 때 비검사 경고가 뜰 것
    - HashSet과 HashMap 등의 일반 컬렉션 구현체에도 똑같은 문제가 있음
    - Favorites가 타입 불변식을 어기는 일이 없도록 보장하려면 ?
    → **putFavorite 메소드에서 인수로 주어진 instance의 타입이 type으로 명시한 타입과 같은지 확인하면 됨 ( 동적 형변환 )**

        ```java
        // 동적 형변환으로 런타임 타입 안전성 확보
        public <T> void putFavorite(Class<T> type, T instance) {
            favorites.put(Objects.requireNonNull(type), type.cast(instance));
        }
        ```

    - java.util.Collections의 checkedSet, checkedList, checkedMap 메소드

        = 동적 형변환 방식을 적용한 컬렉션 래퍼들

        - 컬렉션(혹은 맵)과 함께 1개(혹은 2개)의 Class 객체를 받음
        - 모두 제네릭이라 Class 객체와 컬렉션 컴파일타임이 같음을 보장함
        - 내부 컬렉션들을 실체화함
        - 제네릭과 로 타입을 섞어 사용하는 애플리케이션에서 클라이언트 코드가 컬렉션에 잘못된 타입의 원소를 넣지 못하게 추적하는 데 도움을 줌
2. **실체화 불가 타입에는 사용할 수 없다.**
    - 즐겨찾는 String이나 String[]은 저장할 수 있어도 List<String>은 저장할 수 없음
        - List<String>용 Class 객체를 얻을 수 없기 때문
        - List<String>과 List<Integer>는 똑같이 List.class라는 Class객체를 공유함
    - 이 제약에 대해 완벽히 만족스러운 우회로는 없음
 
<br/>
 
**💡 슈퍼 타입 토큰(super type token)**

> 두번째 제약을 슈퍼 타입 토큰(super type token)으로 해결하려는 시도도 있다. 닐 개프터가 고안한 방식으로, 실제로 아주 유용하여 스프링에서는 ParameterizedTypeReference라는 클래스로 미리 구현해놓았다. <br/> <br/>
> Favorites에 슈퍼 타입 토큰을 적용하면 다음 코드처럼 제네릭 타입도 문제없이 저장할 수 있다.
>
>```java
>Favorites f = new Favorites();
>List<String> pets = Arrays.asList("개", "고양이", "앵무");
>f.putFavorite(new TypeRef<List<String>>(){}, pes);
>List<String> listofStrings = f.getFavorite(new TypeRef<List<String>>(){});
>```
>
>단, 슈퍼 타입 토큰도 완벽하지 않으니 주의해서 사용해야 한다.
 
<br/>
 
### **한정적 타입 토큰**

> 단순히 한정적 타입 매개변수나 한정적 와일드카드를 사용하여 표현 가능한 타입을 제한하는 타입 토큰

Favorites가 사용하는 타입 토큰은 비한정적이다. 즉, getFavorite와 putFavorite는 어떤 Class객체든 받아들인다.

이 메소드들이 **허용하는 타입을 제한하고 싶을 때엔 `한정적 타입 토큰`을 활용**하면 된다.
 
<br/>
 
**💡 애너테이션 API는 한정적 타입 토큰을 적극적으로 사용한다.**

ex. AnnotatedElement 인터페이스에 선언된 getAnnotation 메소드

- 대상 요소에 달려있는 애너테이션을 런타임에 읽어오는 기능을 함
- 리플렉션의 대상이 되는 타입들, 즉 클래스(java.lang.Class<T>), 메소드(java.lang.reflect.Method), 필드(java.lang.reflect.Field)같이 프로그램 요소를 표현하는 타입들에서 구현함

```java
public <T extends Annotation>
    T getAnnotation(Class<T> annotationType);
```

- annotationType 인수가 애너테이션 타입을 뜻하는 한정적 타입 토큰
- 토큰으로 명시한 타입의 애너테이션이 대상 요소에 달려있다면 그 애너테이션을 반환하고, 없다면 null을 반환함
→ 애너테이션된 요소는 그 키가 애너테이션 타입인, 타입 안전 이종컨테이너
 
<br/>
 
**💡 Class<T> 타입의 객체가 있고, 이를 한정적 타입 토큰을 받는 메소드에 넘기려면?**

- 객체를 Class<? extends Annotation>으로 형변환 할 수 있지만, 이 형변환은 비검사이므로 컴파일하면 경고가 뜰 것
- Class 클래스가 이런 형변환을 안전하게 수행해주는 `asSubclass` 메소드를 제공함
    - 호출된 인스턴스 자신의 Class 객체를 인수가 명시한 클래스로 형변환함
    - 형변환에 성공하면 인수로 받은 클래스 객체를 반환하고, 실패하면 ClassCastException을 던짐

ex. 

컴파일 시점에는 타입을 알 수 없는 애너테이션을 asSubclass 메소드를 사용해 런타임에 읽어내는 예

```java
// 오류나 경고 없이 컴파일 됨
static Annotation getAnnotation(AnnotatedElement element, String annotationTypeName) {
    Class<?> annotationType = null;
    try {
        annotationType = Class.forName(annotationTypeName);
    } catch (Exception ex) {
        throw new IllegalArgumentException(ex);
    }
    return element.getAnnotation(annotationType.asSubClass(Annotation.class));
}
```
 
<br/>
 
### 요약

> 컬렉션 API로 대표되는 일반적인 제네릭 형태에서는 한 컨테이너가 다룰 수 있는 타입 매개변수의 수가 고정되어 있다. 하지만 컨테이너 자체가 아닌 키를 타입 매개변수로 바꾸면 이런 제약이 없는 타입 안전 이종 컨테이너를 만들 수 있다. 타입 안전 이종 컨테이너는 Class를 키로 쓰며, 이런 식으로 쓰이는 Class 객체를 타입 토큰이라 한다. 또한, 직접 구현한 키 타입도 쓸 수 있다. 예컨대 데이터베이스의 행(컨테이너)을 표현한 DatabaseRow 타입에는 제네릭 타입인 Column<T>를 키로 사용할 수 있다.
 
<br/>
 