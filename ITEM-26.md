# 아이템 26. 로 타입은 사용하지 말라
 
<br/>
 

> 💡 용어 정리 <br/>
> 제네릭 클래스(인터페이스) : 클래스(인터페이스) 선언에 타입 매개변수가 쓰임 <br/>
> 제네릭 타입 : 제네릭 클래스와 제네릭 인터페이스를 통틀어 말함
 
<br/>
 
## 제네릭 타입과 로타입

각각의 제네릭 타입은 일련의 매개변수화 타입(parameterized type)을 정의한다.

- 먼저 클래스(인터페이스) 이름이 나오고, 이어서 꺽쇠괄호 안에 실제 타입 매개변수를 나열함
- `List<String>` : 원소 타입이 String인 리스트를 뜻하는 매개변수화 타입
    - String이 정규타입 매개변수 E에 해당하는 실제 타입 매개변수 ( List<E> )
- 제네릭 타입을 하나 정의하면 `로 타입(raw type)`도 함께 정의됨
 
<br/>
 
**💡 로 타입(raw type)이란?**

- 제네릭 타입에서 타입 매개변수를 사용하지 않는 타입
    - List<E>의 로타입은 List
- 타입 선언에서 제네릭 타입 정보가 전부 지워진 것처럼 동작함
- 제네릭이 도래하기 전 코드와 호환되도록 하기 위한 궁여지책
 
<br/>
 
**💡 제네릭 지원하기 전의 컬렉션 선언**

```java
//Stamp 인스턴스만 취급
private final Collection stamps = ...;
```

- 실수로 Stemp대신 다른 타입을 넣어도 아무 오류없이 컴파일되고 실행됨

    ```java
    stamps.add(new Coin(...)); // unchecked call 경고를 내뱉음
    ```

- 컬렉션에서 이 동전을 다시 꺼내기 전에는 오류를 알아채지 못함

    ```java
    for(Iterator i = stamps.iterator(); i.hasNext();) {
        Stamp stamp = (Stamp) i.next(); // ClassCastException을 던짐
        stamp.cancel();
    }
    ```
 
<br/>
 
**💡 제네릭을 활용한다면 ?**

```java
private final Collection<Stamp> stamps = ...;
```

- stamps에 엉뚱한 타입의 인스턴스를 넣으려 하면 컴파일 오류가 발생함
- 컴파일러는 컬렉션에서 원소를 꺼내는 모든 곳에서 형변환을 진행하여 절대 실패하지 않음을 보장함
 
<br/>
 
**💡 로타입을 쓰면 제네릭이 안겨주는 안전성과 표현력을 모두 잃게 된다.**

- 로타입을 만든 이유 - **호환성**
    - 자바가 제네릭을 받아들이기까지 약 10년이 걸림
    - 기존 코드를 모두 수용하면서 제네릭을 사용한 새로운 코드와도 맞물려 돌아가게 해야했음
    - 이러한 마이그레이션 호환성을 위해 로타입을 지원하고 제네릭 구현에는 소거(erasure) 방식을 사용함
 
<br/>
 
**💡 로타입은 사용해선 안되지만, 임의 객체를 허용하는 매개변수화 타입은 괜찮다.**

- List는 안되지만 List\<Object>는 사용 가능하다는 의미
- List와 List\<Object>의 차이
    - List는 제네릭 타입에서 완전히 발을 뺐지만, **List\<Object>는 모든 타입을 허용한다는 의사를 컴파일러에 명확히 전달함**
    - 매개변수로 List를 받는 메소드에 List<String>을 넘길 수 있지만, List\<Object>를 받는 메소드에는 넘길 수 없음
        - **제네릭의 하위 타입 규칙** 때문(String은 Object의 하위 타입이 아님)

**→ List\<Object> 같은 매개변수화 타입을 사용할 때와 달리 List 같은 로타입을 사용하면 타입 안전성을 잃게 된다.**
 
<br/>
 
**💡 예제1 - List와 List\<Object>** 

```java
// 로 타입(List) 사용 예제
public static void main(String[] args) {
    List<String> strings = new ArrayList<>();
    unsafeAdd(strings, Integer.valueOf(42));
    String s = string.get(0); // 컴파일러가 자동으로 형변환 코드를 넣어줌
}

private static void unsafeAdd(List list, Object o) {
    list.add(o);
}
```

- 컴파일은 되지만 로 타입 때문에 경고가 발생함

    ```java
    warning: [unchecked] unchecked call to add(E) as a member of the raw type List
    ```

- `strings.get(0)` 의 결과를 형변환하려할 때 ClassCastException을 던짐 (Integer → String)
- *List를 매개변수화 타입인 List<Object>로 변경한 후 컴파일 할 경우*
    - 오류 메시지가 출력되며 컴파일조차 되지 않음

        ```java
        	error: incompatible types: List<String> cannot be converted to List<Object>
        ```
 
<br/>
 
**💡 예제2 - Set**

```java
static int numElementsInCommon(Set s1, Set s2) {
    int result = 0;
    for (Object o1 : s1)
        if(s2.contains(o1))
            result++;
    return result;
}
```

- 동작하지만 로 타입을 사용해 안전하지 않음
- 비한정적 와일드 카드 타입(unbounded wildcard type)을 대신 사용하는 게 좋음
    - 제네릭 타입을 쓰지만 실제 타입 매개변수에 신경쓰고 싶지 않다면 `물음표(?)` 사용
    - 어떤 타입이라도 담을 수 있는 가장 범용적인 매개변수화 타입

    ```java
    static int numElementsInCommon(Set<?> s1, Set<?> s2) {...}
    ```

- Set과 Set<?>의 차이
    - 와일드 카드 타입은 안전하고, 로 타입은 안전하지 않음
    - 로 타입은 아무 원소나 넣을 수 있으니 불변식을 훼손하기 쉬움
    - Collection<?>에는 null 이외의 어떤 원소도 넣을 수 없음
 
<br/>
 
💡 로 타입을 써야 하는 예외 사항

- class 리터럴에는 로 타입을 써야 한다.
    - 자바 명세는 class 리터럴에 매개변수화 타입을 사용하지 못하게 함
    - ex. `List.class`, `String[].class`, `int.class` (O) `List<String>` , `class List<?>.class` (X)
- instanceof 연산자는 비한정적 와일드카드 타입 이외의 매개변수화 타입에는 적용할 수 없다.
    - 로 타입이든 비한정적 와일드카드 타입이든 똑같이 동작함

    ```java
    if (o instanceof Set) {        // 로 타입
        Set<?> s = (Set<?>) o;     // 와일드카드 타입
        ...
    }
    ```

    ⚠ o는 로타입이 아닌 Set<?>으로 형변환 해야 함 ← `검사 형변환(checked cast)`
 
<br/>
 
### 요약

> 로 타입을 사용하면 런타임에 예외가 일어날 수 있으니 사용하면 안된다.<br/>
>로 타입은 제네릭이 도입되기 이전 코드와의 호환성을 위해 제공될 뿐이다.
>
>Set\<Object> : 어떤 타입의 객체도 저장할 수 있는 매개변수화 타입 <br/>
>Set<?> : 모종의 타입 객체만 저장할 수 있는 와일드카드 타입 <br/>
>Set : 로타입으로서 제네릭 타입 시스템에 속하지 않음
>
>제네릭 타입은 안전하지만, 로타입은 안전하지 않다.
 
<br/>
 