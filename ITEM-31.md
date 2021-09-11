# 아이템 31. 한정적 와일드카드를 사용해 API 유연성을 높이라
 
<br/>
 
**💡 매개변수화 타입은 불공변**

서로 다른 타입 Type1과 Type2가 있을 때 List<Type1>과 List<Type2>의 하위 타입도 상위 타입도 아니다.
 
<br/>
 
ex. 아이템 29의 Stack 클래스

```java
public class Stack<E> {
    public Stack();
    public void push(E e);
    public E pop();
    public boolean isEmpty();
}
```
 
<br/>
 
➕ 일련의 원소를 스택에 넣는 메소드를 추가해보자.

```java
public void pushAll(Iterable<E> src) {
    for (E e : src)
        push(e);
}
```

이 메소드는 컴파일되지만 완벽하진 않다. Iterable src의 원소 타입이 스택의 원소 타입과 일치하면 잘 작동한다. 

Stack<Number>로 선언한 후 pushAll(intVal)을 호출한다면 어떨까?

```java
error: incompatible types: Iterable<Integer>
cannot be converted to Iterable<Number>
        numberStack.pushAll(integers);
                            ^
```

Integer가 Number의 하위타입이기 때문에 논리적으로는 잘 동작할 것 같지만, 매개변수화 타입은 불공변이라 오류가 발생한다.
 
<br/>
 
🔨 와일드카드 타입을 사용한 pushAll 메소드

pushAll의 입력 매개변수 타입은 `E의 하위 타입의 Iterable`이어야 한다.

- `Iterable<? extends E>`

```java
// 생산자(producer) 매개변수에 와일드카드 타입 적용
public void pushAll(Iterable<? extends E> src) {
    for (E e : src)
        push(e);
}
```

Stack은 물론 이를 사용하는 클라이언트 코드도 말끔히 컴파일 된다.
 
<br/>
 
➕ popAll 메소드도 추가해보자.

```java
public void popAll(Collection<E> dst) {
    while (!isEmpty())
        dst.add(pop());
}
```

Stack<Number>의 원소를 Object용 컬렉션으로 옮기려 한다면 pushAll을 사용했을때와 비슷한 오류가 발생한다.
 
<br/>
 
🔨 와일드 카드 타입 사용한 popAll 메소드

- popAll의 입력 매개변수 타입은 `E의 상위 타입의 Collection`이어야 함
    - `Collection<? super E>`

```java
// 소비자(consumer) 매개변수에 와일드카드 타입 적용
public void popAll(Collection<? super E> dst) {
    while(!isEmpty())
        dst.add(pop());
}
```
 
<br/>
 
***→ 유연성을 극대화하려면 원소의 생산자나 소비자용 입력 매개변수에 와일드카드 타입을 사용하라.*** but, 입력 매개변수가 생산자와 소비자 역할을 동시에 한다면 타입을 정확히 지정해줘야 하기 때문에 와일드 카드 타입을 쓰지 말아야 한다.
 
<br/>
 
### **펙스(PECS, producer-extends, consumer-super) 공식**

**매개변수화 타입T가 생산자라면 <? extends T>를 사용하고, 소비자라면 <? super T>를 사용한다.**

- PECS 공식은 와일드카드 타입을 사용하는 기본 원칙
    - 나프탈린과 와들러는 이를 겟풋원칙으로 부름
 
<br/>
 
🔨 아이템 28의 Chooser 생성자

**→ choices 컬렉션은 T의 생산자**

```java
public Chooser(Collection<T> choices)
public Chooser(Collection<? extends T> choices)
```

- Chooser<Number>의 생성자에 List<Integer>를 넘긴다면?
    - 수정 전 생성자로는 컴파일조차 되지 않지만, 수정 후 생성자에는 문제가 사라짐
 
<br/>
 
🔨 코드 30-2의 union 메소드

**→ s1과 s2 모두 E의 생산자**

```java
public static <E> Set<E> union(Set<E> s1, Set<E> s2)
public static <E> Set<E> union(Set<? extends E> s1, Set<? extends E> s2)
```

> ⚠ 반환 타입에는 한정적 와일드카드 타입을 사용하면 안된다. 클라이언트 코드에서도 와일드카드 타입을 써야하기 때문이다.

```java
// 클라이언트 코드
Set<Integer> integers = Set.of(1, 3, 5);
Set<Double> doubles = Set.of(2.0, 4.0, 6.0);
Set<Number> numbers = union(integers, doubles);
```

- 자바 7까지는 타입 추론 능력이 충분히 강력하지 못해서 문맥에 맞는 반환 타입을 명시해야 했음 **→ 명시적 타입 인수 사용**
 
<br/>
 
**💡 명시적 타입 인수(explicit type argument)**

컴파일러가 올바른 타입을 추론하지 못한다면 `명시적 타입 인수(explicit type argument)`를 사용해서 타입을 알려주면 된다.

```java
Set<Number> numbers = Union.<Number>union(integers, doubles);
```

위의 코드처럼 명시적 타입 인수를 추가하면 자바 7 이하에서도 깨끗이 컴파일 된다.
 
<br/>
 
🔨 코드 30-7의 max 메소드

```java
// 임의로 Collection에서 List로 변경함
public static <E extends Comparable<E>> E max(List<E> list)
// 와일드 카드 타입 사용
public static <E extends Comparable<? super E>> E max(
        List<? extends E> list)
```

- 입력 매개변수 E
    - E 인스턴스를 생산하므로 **List<? extends E>**로 수정
- 타입 매개변수 E
    - Comparable<E>는 E 인스턴스를 소비하므로 **Comparable<? super E>**로 수정
    - **Comparable은 항상 소비자**이므로 Comparable<? super E>를 사용할 것
    (Comparator 또한 마찬가지)
- 다음 리스트는 수정 전 max 메소드로 처리할 수 없음

    ```java
    // ScheduledFuture는 Delayed의 하위 인터페이스
    List<ScheduledFuture<?>> scheduledFutures = ...;

    // 구조
    public interface Comparable<E>
    public interface Delayed extends Comparable<Delayed>
    public interface ScheduledFuture<V> extends Delayed, Future<V>
    ```

    ScheduledFuture가 Comparable<ScheduledFuture>를 구현하지 않아서 Delayed 인스턴스와도 비교할 수 있기 때문에 메소드가 이 리스트를 거부함
 
<br/>
 
→ Comparable(Comparator)을 직접 구현하지 않고, 다른 타입을 확장한 타입을 지원하기 위해 와일드카드가 필요하다.
 
<br/>
 
### 타입 매개변수 vs 와일드카드

타입 매개변수와 와일드카드에는 공통되는 부분이 있어서 메소드를 정의할 때 둘 중 어느 것을 사용해도 괜찮을 때가 많다.
 
<br/>
 
ex. 

리스트에서 두 인덱스의 아이템을 교환하는 정적 메소드 swap

```java
// 비한정적 타입 매개변수 사용
public static <E> void swap(List<E> list, int i, int j);
// 비한정적 와일드카드 사용
public static void swap(List<?> list, int i, int j); 
```

- public API라면 간단한 두번째 방법이 나음
    - 어떤 리스트든 명시한 인덱스의 원소들을 교환해주고, 신경써야 할 타입 매개변수도 없기 때문
- **메소드 선언에 타입 매개변수가 한 번만 나오면 와일드 카드로 대체할 것**
    - 비한정적 타입 매개변수라면 비한정적 와일드카드로 변경하고, 
    한정적 타입 매개변수라면 한정적 와일드카드로 변경
 
<br/>
 
💡 두 번째 swap 선언의 문제점

```java
// error : 컴파일 되지 않음
public static void swap(List<?> list, int i, int j) {
    list.set(i, list.set(j, list.get(i)));
}
```

리스트의 타입이 List<?>인데, List<?>에는 null외에는 어떤 값도 넣을 수 없기 때문에 위의 코드는 컴파일되지 않는다.
 
<br/>
 
🔨  해결 → **도우미 메소드 활용**

**와일드카드 타입의 실제 타입을 알려주는 메소드**를 **private 도우미 메소드**로 작성하여 활용하는 방법으로 해결

```java
public static void swap(List<?> list, int i, int j) {
    swapHelper(list, i, j);
}

private static <E> void swapHelper(List<E> list, int i, int j) {
    list.set(i, list.set(j, list.get(i)));
}
```

- swapHelper는 리스트가 List<E>임을 알고 있음
    - 이 리스트에서 꺼낸 값의 타입은 항상 E이고, E의 값이라면 이 리스트에 넣어도 안전함을 알고 있음
 
<br/>
 
### 요약

> 와일드카드 타입을 적용하면 API가 훨씬 유연해진다. 널리 쓰일 라이브러리를 작성한다면 반드시 와일드카드 타입을 적절히 사용해야 한다. 
PECS 공식을 기억하자. 생산자(producer)는 extends를 소비자(consumer)는 super를 사용한다. Comparable과 Comparator는 모두 소비자라는 사실도 잊지 말자.

 
<br/>
 