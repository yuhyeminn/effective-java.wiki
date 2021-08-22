# 아이템 30. 이왕이면 제네릭 메서드로 만들라
 
<br/>
 
### 제네릭 메소드

매개변수화 타입을 받는 정적 유틸리티 메소드는 보통 제네릭이다. 예컨대 Collections의 알고리즘 메소드(binarySearch, sort 등)은 모두 제네릭이다.
 
<br/>
 
**💡 제네릭 메소드 작성법**

제네릭 메소드 작성법은 제네릭 타입 작성법과 비슷하다. 

ex. 두 집합의 합집합을 반환하는, 문제가 있는 메소드

```java
public static Set union(Set s1, Set s2) {
    Set result = new HashSet(s1);
    result.addAll(s2);
    return result;
}
```

컴파일은 되지만 경고가 두개 발생한다.

```java
warning: [unchecked] unchecked call to
HashSet(Collection<? extends E>) as a memeber of raw type HashSet
        Set result = new HashSet(s1);
                     ^
warning: [unchecked] unchecked call to
addAll(Collection<? extends E>) as a member of raw type Set
        result.addAll(s2);
                     ^
```

경고를 없애려면 메소드를 타입 안전하게 만들어야 한다. <br/>

**→ 메소드 선언에서 세 집합의 원소 타입을 타입 매개변수로 명시하고, 메소드 안에서도 타입 매개변수만 사용하게 수정하면 된다.**

```java
// 제네릭 메소드
public static <E> Set<E> union(Set<E> s1, Set<E> s2) P
    Set<E> result = new HashSet<>(s1);
    result.addAll(s2);
    return result;
}
```

- 타입 매개변수 목록은 메소드의 제한자와 반환 타입 사이
    - 타입 매개변수 목록은 \<E>이고, 반환 타입은 set\<E>
- 이 메소드는 경고 없이 컴파일되며, 타입 안전하고, 쓰기도 쉬움
- 한정적 와일드카드 타입을 사용하면 더 유연하게 개선할 수 있음
 
<br/>
 
### **제네릭 싱글턴 팩토리 패턴**

- 불변 객체를 여러 타입으로 활용할 수 있게 만들어야 할 때 활용
- 제네릭은 런타임에 타입 정보가 소거되므로 하나의 객체를 어떤 타입으로든 매개변수화 할 수 있음
    - 요청한 타입 매개변수에 맞게 객체의 타입을 바꿔주는 정적 팩토리를 만들어야 함

        **→ 이 패턴이 제네릭 싱글턴 팩토리 패턴**

- `Collections.reverseOrder`, `Collections.emptySet` 와 같이 함수나 컬렉션용으로 사용
 
<br/>
 
**💡 항등함수(identify function)를 담은 클래스를 만들어보자.**

- 자바 라이브러리의 Function.identity를 사용하면 되지만, 직접 작성해보자
- 항등함수 객체는 상태가 없어 요청할때마다 새로 생성하는 것은 낭비

    **→ 제네릭 싱글턴 팩토리 패턴으로 만들자**

ex.

```java
private static UnaryOperator<Object> IDENTITY_FN = (t) -> t;

@SuppressWarnings("unchecked")
public static <T> UnaryOperator<T> identityFunction() {
    return (UnaryOperator<T>) IDENTITY_FN;
}
```
> `UnaryOperator<T>` : Type T의 인자 하나를 받고, 동일한 Type T 객체를 리턴하는 함수형 인터페이스
- IDENTIFY_FN을 UnaryOperator\<T>로 형변환하면 비검사 형변환 경고가 발생함
    - T가 어떤 타입이든 UnaryOperator\<Object>는 UnaryOperator\<T>가 아니기 때문
- **but, 항등함수는 입력 값을 수정 없이 그대로 반환하는 함수이므로, T가 어떤 타입이든 UnaryOperator\<T>를 사용해도 타입 안전함**

    → @SuppressWarnings 애너테이션을 사용해 비검사 형변환 경고를 숨기자
 
<br/>
 
ex. 위의 제네릭 싱글턴을 UnaryOperator\<String>과 UnaryOperator\<Number>로 사용

```java
public static void main(String[] args) {
    String[] strings = {"삼베", "대마", "나일론"};
    UnaryOperator<String> sameString = identityFunction();
    for(String s : strings) 
        System.out.println(sameString.apply(s));
    
    Number[] numbers = {1, 2.0, 3L};
    UnaryOperator<Number> sameNumber = identityFunction();
    for(Number n : numbers)
        System.out.println(sameNumber.apply(n));
}
```

→ 형변환을 사용하지 않아도 컴파일 오류나 경고가 발생하지 않음
 
<br/>
 
### 재귀적 타입 한정(recursive type bound)

- 자기 자신이 들어간 표현식을 사용하여 타입 매개변수의 허용 범위를 한정함
- 재귀적 타입 한정은주로 Comparable 인터페이스와 함께 쓰임

ex. Comparable 인터페이스

```java
public interface Comparable<T> {
    int compareTo(T o);
}
```

- 타입 매개변수 T는 Comparable\<T>를 구현한 타입이 비교할 수 있는 원소의 타입을 정의함
- 거의 모든 타입은 자신과 같은 타입의 원소와만 비교할 수 있음
 
<br/>
 
**💡 재귀적 타입 한정을 이용해 컬렉션에 담긴 모든 원소가 상호 비교될 수 있음을 표현하자**

Comparable을 구현한 원소의 컬렉션을 입력받는 메소드들은 주로 그 원소들을 정렬 혹은 검색하거나, 최솟값이나 최댓값을 구하는 식으로 사용된다.

→ 컬렉션에 담긴 모든 원소가 상호 비교될 수 있어야 한다.

```java
// 재귀적 타입 한정을 이용해 상호 비교할 수 있음을 표현
public static **<E extends Comparable<E>>** E max(Collection<E> c);
```

- **`<E extends Comparable<E>>` : 모든 타입 E는 자신과 비교할 수 있다**

```java
// 메소드 구현
public static <E extends Comparable<E>> E max(Collection<E> c) {
    if (c.isEmpty())
        throw new IllegalArgumentException("컬렉션이 비어 있습니다.");

    E result = null;
    for (E e : c)
        if (result == null || e.compareTo(result) > 0)
            result = Objects.requireNonNull(e);

    return result;
}
```

- 빈 컬렉션을 건내면 오류를 던지니 Obtional<E>를 반환하도록 고칠 것
 
<br/>
 
💡 이번 아이템에서 설명한 관용구, 와일드카드를 사용한 변형(아이템 31), [시뮬레이트한 셀프 타입 관용구(아이템 2)](https://github.com/yuhyeminn/effective-java/wiki/ITEM-02#%EA%B3%84%EC%B8%B5%EA%B5%AC%EC%A1%B0%EC%97%90%EC%84%9C%EC%9D%98-%EB%B9%8C%EB%8D%94-%ED%8C%A8%ED%84%B4)를 이해하면 실전에서 마주치는 재귀적 타입 한정을 무리 없이 다룰 수 있을 것이다.
 
<br/>
 
### 요약

> 제네릭 타입과 마찬가지로, 클라이언트에서 입력 매개변수와 반환값을 명시적으로 형변환해야 하는 메소드보다 제네릭 메소드가 더 안전하며 사용하기도 쉽다. 타입과 마찬가지로, 메소드도 형변환 없이 사용할 수 있는 편이 좋기 때문에 형변환을 해줘야 하는 기존 메소드는 제네릭하게 만들자.

 
<br/>
 