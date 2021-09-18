# 아이템 32. 제네릭과 가변인수를 함께 쓸 때는 신중하라
 
<br/>
 
### 가변인수(varargs) 메소드와 제네릭

가변인수는 메소드에 넘기는 인수의 개수를 클라이언트가 조절할 수 있게 해주지만 구현 방식에 허점이 있다.

가변인수 메소드를 호출하면 가변인수를 담기 위한 배열이 하나 만들어지는데, 내부로 감춰야 할 배열을 클라이언트에 노출하는 문제가 발생한다.

**→  varargs 매개변수에 제네릭이나 매개변수화 타입이 포함되면 알기 어려운 컴파일 경고가 발생한다.**
 
<br/>
 
**💡 실체화 불가 타입** 

실체화 불가 타입은 런타임에는 컴파일타임보다 타입 관련 정보를 적게 갖고 있으며, 거의 모든 제네릭과 매개변수화 타입은 실체화되지 않는다.

- 메소드를 선언할 때, 실체화 불가 타입으로 varargs 매개변수를 선언하면 컴파일러가 경고를 보냄
- 가변인수 메소드를 호출할 때도 varargs 매개변수가 실체화 불가 타입으로 추론되면, 그 호출에 대해서도 경고를 냄

```java
warning: [unchecked] Possible heap pollution from
    parameterized vararg type List<String>
```
 
<br/>
 
**💡 매개변수화 타입의 변수가 타입이 다른 객체를 참조하면 힙 오염이 발생한다.**

- 다른 타입 객체를 참조하는 상황에서는 컴파일러가 자동 생성한 형변환이 실패할 수 있기 때문
    - 제네릭 타입 시스템이 약속한 타입 안정성의 근간이 흔들림

```java
static void dangerous(List<String>... stringLists) {
    List<Integer> intList = List.of(42);
    Object[] objects = stringLists;
    objects[0] = intList;              // 힙 오염 발생
    String s = stringLists[0].get(0);  // ClassCastException
}
```

→ 이처럼 타입 안정성이 깨지니 **제네릭 varargs 배열 매개변수에 값을 저장하는 것은 안전하지 않다.**
 
<br/>
 
**💡 제네릭 배열을 생성하는 건 허용하지 않으면서 제네릭 varargs 매개변수를 받는 메소드를 선언할 수 있게 한 이유는 무엇일까?**

- 제네릭이나 매개변수화 타입의 varargs 매개변수를 받는 메소드가 실무에서 매우 유용하기 때문
- `Arrays.asList(T... a)`
`Collections.addAll(Collection<? super T> c, T... elements)
EnumSet.of(E first, E... rest)`
 
<br/>
 
**💡 @SafeVarags 애너테이션**

자바 7에서부터 `@SafeVarags` 애너테이션이 추가되어 제네릭 가변인수 메소드 작성자가 클라이언트 측에서 발생하는 경고를 숨길 수 있게 되었다.

- `@SafeVarags` 애너테이션은 메소드 작성자가 그 **메소드가 타입 안전함을 보장**하는 장치
- 재정의할 수 없는 메소드에만 달아야 함
    - 재정의한 메소드도 안전할 지는 보장할 수 없기 때문
- 자바 8 에서는 오직 정적 메소드와 final 인스턴스 메소드에만 붙일 수 있고, 자바 9부터는 private 인스턴스 메소드에도 허용됨
- 자바 7 이전에는 경고를 그냥 두거나, `@SuppressWarning("unchecked")` 애너테이션을 달아 경고를 숨김
    - 이는 지루한 작업이며 가독성을 떨어뜨리고 진짜 문제의 경고마저 숨기는 결과로 이어짐
 
<br/>
 
**💡 메소드가 안전한지는 어떻게 확신할 수 있을까?**

가변인수 메소드를 호출할 때  varargs 매개변수를 담는 제네릭 배열이 만들어진다. 

메소드가 **이 배열에 아무것도 저장하지 않고 그 배열의 참조가 밖으로 노출되지 않는다면** 타입안전하다. (=메소드가 배열의 매개변수들을 덮어쓰지 않고, 신뢰할 수 없는 코드가 배열에 접근할 수 없다면 타입 안전하다.)

**→ varargs 매개변수 배열이 호출자로부터 메소드로 순수하게 인수들을 전달하는 일만 한다면 그 메소드는 안전하다.**
 
<br/>
 
**💡 varargs 매개변수 배열에 아무것도 저장하지 않고도 타입 안전성을 깰 수도 있으니 주의해야 한다.**

ex. 가변인수로 넘어온 매개변수들을 배열에 담아 반환하는 제네릭 메소드

```java
// 자신의 제네릭 매개변수 배열의 참조를 노출함
static <T> T[] toArray(T... args) {
    return args;
}
```

- 이 메소드가 반환하는 배열의 타입은 이 메소드에 인수를 넘기는 컴파일타임에 결정됨
    - 그 시점에는 컴파일러에게 충분한 정보가 주어지지 않아 타입을 잘못 판단할 수 있음
    - 자신의 varargs 매개변수 배열을 그대로 반환하면, 이 메소드를 호출한 쪽의 콜스택으로까지 힙 오염을 전이할 수 있음
 
<br/>
 
ex. 구체적인 예 - T타입 인수 3개를 받아 그 중 2개를 무작위로 골라 담은 배열 반환하는 메소드

```java
static <T> T[] pickTwo(T a, T b, T c) {
    switch(ThreadLocalRandom.current().nextInt(3)) {
      case 0: return toArray(a, b);
      case 1: return toArray(a, c);
      case 2: return toArray(b, c);
    }
    throw new AssertionError(); // 도달할 수 없음
}
```

- 제네릭 가변인수를 받는 toArray 메소드를 호출한다는 점만 빼면 안전함
- 컴파일러는 toArray에 넘길 T 인스턴스 2개를 담을 varargs 매개변수 배열을 만드는 코드를 생성함
    - 이 코드가 만드는 배열의 타입은 Obejct[]
    - 이 배열이 그대로 pickTwo를 호출한 클라이언트까지 전달됨

```java
public static void main(String[] args) {
    String[] attributes = pickTwo("좋은", "빠른", "저렴한");
}
```

- 별다른 경고 없이 컴파일되지만, 실행하면 ClassCastException을 던짐
- pickTwo의 반환값을 attributes에 저장하기 위해 String[]로 형변환하는 코드를 컴파일러가 자동생성함
    - String[]은 Object[]의 하위 타입이 아니기 때문에 형변환에 실패함
 
<br/>
 
**→ 제네릭 varargs 매개변수 배열에 다른 메소드가 접근하도록 허용하면 안전하지 않다.**

- 예외
    1. @SafeVarargs로 제대로 애노테이트된 또 다른 varargs 메소드에 넘기는 경우
    2. 배열 내용의 일부 함수를 호출만 하는(varargs를 받지 않는) 일반 메소드에 넘기는 경우
 
<br/>
 
**💡 varargs 매개변수를 안전하게 사용하는 예**

ex. 임의 개수의 리스트를 인수로 받아, 받은 순서대로 그 안의 모든 원소를 하나의 리스트로 옮겨 담아 반환하는 flatten 메소드

```java
@SafeVarargs
static <T> List<T> flatten(List<? extends T>... lists) {
    List<T> result = new ArrayList<>();
    for(List<? extends T> list : lists) 
        result.addAll(list);
    return result;
}
```

- @SafeVarargs 애너테이션이 있으니 선언하는 쪽과 사용하는 쪽 모두에서 경고를 내지 않음
 
<br/>
 
**💡 제네릭이나 매개변수화 타입의 varargs 매개변수를 받는 모든 메소드에 @SafeVarargs를 붙여라.**
 
<br/>
 
💡 **다음 두 조건을 모두 만족하는 제네릭 varargs 메소드는 안전하다**.

둘 중 하나라도 어겼다면 수정할 것 !

1. varargs 매개변수 배열에 아무것도 저장하지 않는다.
2. 그 배열(혹은 복제본)을 신뢰할 수 없는 코드에 노출하지 않는다.
 
<br/>
 
💡 **@SafeVarargs 애너테이션이 유일한 정답은 아니다.**

아이템 28의 조언을 따라 varargs 매개변수를 List 매개변수로 바꿀 수 있다.

```java
static <T> List<T> flatten(List<List<? extends T>> lists) {
    List<T> result = new ArrayList<>().;
    for(List<? extends T> list : lists)
        result.addAll(list);
    return result;
}
```

정적 팩토리 메소드인 List.of에도 @SafeVarargs 애너테이션이 달려 있기 때문에 다음과 같이 메소드에 임의 개수의 인수를 넘길 수 있다. 

```java
audience = flatten(List.of(friends, romans, countrymen));
```

- 이 방식의 장점은 컴파일러가 이 메소드의 타입 안전성을 검증할 수 있다는 것
- 단, 클라이언트 코드가 살짝 지저분해지고 속도가 조금 느려질 수 있음
- 코드 32-2의 toArray처럼 varargs 메소드를 안전하게 작성하는 게 불가능한 상황에서도 이 방식을 쓸 수 있음

    ```java
    // toArray -> List.of
    static <T> List<T> pickTwo(T a, T b, T c) {
        switch(ThreadLocalRandom.current().nextInt(3)) {
          case 0: return List.of(a, b);
          case 1: return List.of(a, c);
          case 2: return List.of(b, c);
        }
        throw new AssertionError();
    }

    // main 코드는 다음과 같이 변함
    public static void main(String[] args) {
        List<String> attributes = pickTwo("좋은", "빠른", "저렴한");
    }

    // 결과 코드는 배열 없이 제네릭만 사용하므로 타입 안전함
    ```
 
<br/>
 
### 요약

> 가변인수와 제네릭은 궁합이 좋지 않다. 가변인수 기능은 배열을 노출하여 추상화가 완벽하지 못하고, 배열과 제네릭의 타입 규칙이 서로 다르기 때문이다. 제네릭 varargs 매개변수는 타입 안전하지는 않지만 허용된다. 메소드에 제네릭이나 매개변수화된 varargs 매개변수를 사용하고자 한다면, 먼저 그 메소드가 타입 안전한지 확인한 다음 @SafeVarargs 애너테이션을 달아 사용하는 데 불편함이 없게끔 하자.
 
<br/>
 