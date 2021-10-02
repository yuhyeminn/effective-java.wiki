# 아이템 44. 표준 함수형 인터페이스를 사용하라
 
<br/>
 
자바가 람다를 지원하면서부터 템플릿 메소드 패턴 사용이 같은 효과의 함수 객체를 받는 정적 팩토리나 생성자를 제공하는 방식으로 대체되었다.

함수 객체를 매개변수로 받는 생성자와 메소드를 더 많이 만들어야 하며, 이때 함수형 매개변수 타입을 올바르게 선택해야 한다.

ex. LinkedHashMap

- `removeEldestEntry` 메소드
    - put 메소드가 이 메소드를 호출하여 true가 반환되면 맵에서 가장 오래된 원소를 제거함
    - 이 메소드를 재정의하면 캐시로 사용할 수 있음

```java
// 가장 최근 원소 100개를 유지함
protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
    return size() > 100;
}
```
 
<br/>
 
**💡 람다로 사용하기 위해 함수형 인터페이스로 만든다면?**

- removeEldestEntry는 size()를 이용해 맵 안의 원소 수를 알아내는데, removeEldestEntry가 인스턴스 메소드라 가능한 방식임
- but, 생성자에 넘기는 함수 객체는 이 맵의 인스턴스 메소드가 아니기 때문에 맵 자기 자신도 함수 객체에 건네줘야 함
    - 팩토리나 생성자를 호출 할 때는 맵의 인스턴스가 존재하지 않음

```java
@FunctionalInterface
interface EldestEntryRemovalFunction<K, V>{
    boolean remove(Map<K, V> map, Map<K,V> eldest);
}
```

→ 잘 동작하지만, 자바 표준라이브러리에 이미 같은 모양의 인터페이스가 존재하기 때문에 굳이 직접 구현해서 사용할 이유가 없다.

→ 이 인터페이스 대신 BiPredicate<Map<K, V>, Map.Entry<K, V>>를 사용할 수 있다.
 
<br/>
 
## 표준 함수형 인터페이스

**java.util.function 패키지가 다양한 표준 함수형 인터페이스를 제공**하니 필요한 용도에 맞는 게 있다면, **직접 구현하지 말고 표준 함수형 인터페이스를 활용하자.**

- API가 다루는 개념의 수가 줄어들어 익히기 더 쉬워짐
- **표준 함수형 인터페이스들은 유용한 디폴트 메소드를 많이 제공하므로 다른 코드와의 상호 운용성도 크게 좋아질 것**
 
<br/>
 
### java.util.function 패키지

총 43개의 인터페이스가 담겨있으며, 기본 인터페이스 6개만 기억하면 나머지를 충분히 유추해 낼 수 있다,

| 인터페이스         | 함수 시그니처        | 예                  |
| :----------------- | :------------------- | :------------------ |
| UnaryOperator\<T>  | T apply (T t)        | String::toLowerCase |
| BinaryOperator\<T> | T apply (T t1, T t2) | BigInteger::add     |
| Predicate\<T>      | boolean test (T t)   | Collection::isEmpty |
| Function<T, R>     | R apply (T t)        | Arrays::asList      |
| Supplier\<T>       | T get()              | Instant::now        |
| Consumer\<T>       | void accept (T t)    | System.out::println |


1. **Operator** 인터페이스
    - 반환값과 인수의 타입이 같은 함수
    - UnaryOperator(인수 1개), BinaryOperator(인수 2개)로 나뉨
2. **Predicate** 인터페이스
    - 인수를 하나 받아 boolean을 반환하는 함수
3. **Function** 인터페이스
    - 인수와 반환 타입이 다른 함수
4. **Supplier** 인터페이스
    - 인수를 받지 않고 값을 반환하는 함수
5. **Consumer** 인터페이스
    - 인수를 하나 받고 반환값은 없는 함수
 
<br/>
 
**💡 기본 인터페이스는 int, long, double용으로 각 3개의 변형이 생겨난다.**

- 인터페이스의 이름 앞에 해당 기본 타입 이름을 붙여 지음
    - int를 받는 Predicate → IntPredicate <br/>
    long을 반환하는 BinaryOperator → LongBinaryOperator
- 이 변형들 중 Function의 변형만 매개변수화 됨
    - 정확히는 반환 타입만 매개변수화 됨
    - ex. LongFunction<int[]>은 long 인수를 받아 int[]를 반환
 
<br/>
 
**💡 Function 인터페이스에는 기본 타입을 반환하는 변형이 총 9개가 더 있다.**

- 입력과 결과 타입이 모두 기본 타입인 변형 (6개)
    - 접두어로 **SrcToResult**를 사용함
    - long을 받아 int를 반환 → *LongToIntFunction*
- 입력이 객체 참조이고 결과가 int, long, double인 변형 (3개)
    - 입력을 매개변수화하고 접두어로 **To*Result***를 사용함
    - int[] 인수를 받아 long을 반환 → *ToLongFunction<int[]>*
 
<br/>
 
**💡 기본 함수형 인터페이스 중 3개에는 인수를 2개씩 받는 변형이 있다.**

- BiPredicate<T, U>
- BiFunction<T, U, R>
    - 기본 타입 int, long, double을 반환하는 세 변형이 있음
- BiConsumer<T, U>
    - 객체 참조와 기본타입(int, long, double) 하나를 받는 세 변형이 있음
 
<br/>
 
**💡  42개의 인터페이스와 boolean을 반환하도록 한 Supplier의 변형인 BooleanSupplier 인터페이스를 더해 표준 함수형 인터페이스는 총 43개다.**
 
<br/>
 
**⚠ 기본 함수형 인터페이스에 박싱된 기본 타입을 넣어 사용하지는 말자.**
 
<br/>
 
**💡 표준 함수형 인터페이스를 사용하지 않고 코드를 직접 작성해야 할 때는 언제인가?**

ex. Comparator\<T>  인터페이스

- 구조적으로는 ToIntBiFunction<T, U> 와 동일하지만 독자적인 인터페이스로 존재해야 함
- 특성
    - 자주 쓰이며 이름 자체가 용도를 명확히 설명해줌
    - 반드시 따라야 하는 규약이 있음
    - 유용한 디폴트 메소드를 제공할 수 있음

**→ 이 특성 중 하나 이상을 만족한다면 전용 함수형 인터페이스를 구현해야 하는 건 아닌지 고민해야 한다.**
 
<br/>
 
### @FunctionalInterface

이 애너테이션을 사용하는 이유는 프로그래머의 의도를 명시하는 것으로 크게 세가지 목적이 있다.

1. 이 인터페이스가 람다용으로 설계된 것임을 알려줌
2. 해당 인터페이스가 추상 메소드를 오직 하나만 가지고 있어야 컴파일 되게 해줌
3. 유지보수 과정에서 실수로 메소드를 추가하지 못하게 막아줌

**→ 직접 만든 함수형 인터페이스에는 항상 `@FunctionalInterface` 애너테이션을 사용하라.**
 
<br/>
 
### 주의점

**⚠ 서로 다른 함수형 인터페이스를 같은 위치의 인수로 받는 메소드들을 다중 정의해선 안된다.**

클라이언트에게 모호함만 안겨주며 미 모호함으로 문제가 일어나기도 한다.

ex. ExecutorService의 submit 메소드

- Callable\<T>를 받는 것과 Runnable을 받는 것을 다중정의함
- 그 결과로 올바른 메소드를 알려주기 위해 형변환을 해야 할 때가 생김
 
<br/>
 
### 요약

> 입력값과 반환값에 함수형 인터페이스 타입을 활용하라. 
보통은 java.util.function 패키지의 표준 함수형 인터페이스를 사용하는 것이 가장 좋은 선택이다. 
단, 흔치는 않지만 직접 새로운 함수형 인터페이스를 만들어 쓰는 편이 나을 수도 있음을 잊지 말자.
>
 
<br/>
 