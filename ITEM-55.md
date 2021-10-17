# 아이템 55. 옵셔널 반환은 신중히 하라
 
<br/>
 
**💡 자바 8 이전엔 메소드가 특정 조건에서 값을 반환할 수 없을 때는 예외를 던지거나 null을 반환하였다.**

- 예외를 생성할 때 스택 추적 전체를 캡처하기때문에 비용이 많이 듦
- null을 반환할 수 있는 메소드를 호출할 때는 별도의 null 처리 코드를 추가해야 함

→ 자바 8부터는 **Optional<T>**이라는 선택지가 추가됐다.
 
<br/>
 
## Optional<T>

Optional<T>은 null이 아닌 T타입 참조를 하나 담거나 아무것도 담지 않을 수 있다. 

- 원소를 최대 1개 가질 수 있는 '불변' 컬렉션
- 보통은 T를 반환하는데 특정 조건에서 아무것도 반환하지 않아야 할 때 Optional<T>를 반환하도록 선언하면 됨
- 옵셔널을 반환하는 메소드는 예외를 던지는 메소드보다 유연하고 사용하기 쉽고, null을 반환하는 메소드보다 오류 가능성이 적음
 
<br/>
 
ex. 아이템30의 컬렉션에서 최댓값을 구하는 메소드를 Optional<E>를 반환하도록 수정한 코드

```java
public static <E extends Comparable<E>> Optional<E> max(Collection<E> c) {
    if(c.isEmpty())
        return Optional.empty();

    E result = null;
    for (E e : c)
        if(result == null || e.compareTo(result) > 0)
            result = Objects.requireNonNull(e);
    
    return Optional.of(result);
}
```

- 빈 옵셔널은 Optional.empty()로 생성
- 값이 든 옵셔널은 Optional.of(value)로 생성
    - null을 넣으면 NullPointerException이 발생하니 주의할 것
    - null값도 허용하는 옵셔널은 Optional.ofNullable(value)로 생성

**→ 옵셔널을 반환하는 메소드에서는 절대 null을 반환하지 말 자 !**
 
<br/>
 
**💡 스트림의 종단 연산 중 상당수가 옵셔널을 반환한다.**

앞의 max 메소드를 스트림 버전으로 작성한다면 Stream의 max연산이 옵셔널을 생성해줄 것이다.

```java
public static <E extends Comparable<E>> 
            Optional<E> max(Collection<E> c) {
    return c.stream().max(Comparator.naturalOrder());
}
```
 
<br/>
 
**💡 옵셔널은 검사 예외(checked exception)와 취지가 비슷하다.**

옵셔널을 사용하면 **반환값이 없을 수도 있음을 API 사용자에게 명확히 알려준다.** 따라서 클라이언트가 반드시 대처하는 코드를 작성할 수 있게 한다.

클라이언트는 값을 받지 못했을 때 다음과 같은 행동들을 선택해 대처해야 한다.
 
<br/>
 
1) 기본값 설정한다.

```java
String lastWordInLexicon = max(words).ofElse("단어 없음...");
```

- 기본값을 설정하는 비용이 커서 부담이 된다면 ?
    - Supplier<T>를 인수로 받는 orElseGet 메소드를 사용
        - Supplier<T>를 사용해 생성하므로 초기 설정 비용을 낮출 수 있음
 
<br/>
 
2) 예외팩토리를 통해 예외를 던진다.

```java
Toy myToy = max(toys).orElseThrow(TemperTantrumException::new);
```

- 예외가 실제로 발생하지 않은 한 예외 생성 비용이 들지 않음
 
<br/>
 
3) 항상 값이 채워져 있다고 확신한다면 바로 값을 꺼내 사용한다.

```java
Element lastNobleGas = max(Elements.NOBLE_GASES).get();
``` 

<br/>
 

4) 기본 메소드로 처리하기 어렵다면 filter, map, flatMap, isPresent 등 고급 메소드로 해결하자.
 
<br/>
 
**💡 isPresent**

- 옵셔널이 채워져 있으면 true를, 비어 있으면 false를 반환함
- 이 메소드로 원하는 모든 작업을 수행할 수 있지만 신중히 사용해야 함
    - 대부분 앞서 언급한 메소드들로 대체할 수 있음
    
 
<br/>
 
ex. 

부모 프로세스의 프로세스 ID를 출력하거나, 부모가 없다면 "N/A"를 출력하는 코드

```java
Optional<ProcessHandle> parentProcess = ph.parent();
System.out.println("부모 PID: " + (parentProcess.isPresent() ? 
    String.valueOf(parentProcess.get().pid()) : "N/A"));
```

이 코드는 Optional의 map을 사용하여 다음과 같이 다듬을 수 있다.

```java
System.out.println("부모 PID: " + 
    ph.parent().map(h -> String.valueOf(h.pid())).orElse("N/A");
```

스트림을 사용한다면?

옵셔널을 Stream<Optional<T>>로 받아, 그 중 채워진 옵셔널들을 값에서 뽑아 Stream<T>에 건네 담아 처리할 수 있다.

```java
streamOfOptionals
    .filter(Optional::isPresent)
    .map(Optional::get)
```

자바 9에서는 Optinal에 `stream()` 메소드가 추가되었다.

이 메소드는 Optional을 Stream으로 변환해주는 어댑터다. **옵셔널에 값이 있으면 그 값을 원소로 담은 스트림으로, 값이 없다면 빈 스트림으로 변환한다.**

```java
// Stream의 flatMap과 조합
streamOfOptionals.flatMap(Optional::stream)
```
 
<br/>
 
**💡 컬렉션, 스트림, 배열, 옵셔녈 같은 컨테이너 타입은 옵셔널로 감싸면 안된다.**

빈 Optional<List<T>>를 반환하기보다는 빈 List<T>를 반환하는 게 좋다. 빈 컨테이너를 그대로 반환하면 클라이언트에 옵셔널 처리 코드를 넣지 않아도 된다.
 
<br/>
 
**💡 어떤 경우에 메소드 반환 타입을 T대신 Optional<T>로 선언해야 할까?**

→ ***결과가 없을 수 있으며, 클라이언트가 이 상황을 특별하게 처리해야 한다면 Optional<T>를 반환한다.***

- but, 성능이 중요한 상황에서는 옵셔널이 맞지 않을 수 있음
    - Optional도 새로 할당하고 초기화해야하는 객체이고, 값을 꺼내려면 메소드를 호출해야 하기 때문
 
<br/>
 
**💡 OptionalInt, OptionalLong, OptionalDouble**

박싱된 기본타입을 담는 옵셔널은 기본 타입 자체보다 무거울 수 밖에 없다. 그래서 자바 API 설계자는 **int, long, double 전용 Optional 클래스**를 제공한다.

→ 이런 대체재가 있으니 박싱된 기본 타입을 담은 옵셔널을 반환하는 일은 없도록 하자.
 
<br/>
 
**💡 옵셔널을 컬렉션의 키, 값, 원소나 배열의 원소로 사용하는 게 적절한 상황은 거의 없다.**
 
<br/>
 
**💡 옵셔널을 인스턴스 필드에 저장해두는 것은 좋지 않지만 가끔은 적절한 상황도 있다.**

ex. 아이템 2의 NutritionFacts 클래스

- NutritionFacts 인스턴스의 필드 중 상당수는 필수가 아님
    - 그 필드들은 기본 타입이라 값이 없음을 나타낼 방법이 마땅치 않음
- 선택적 필드의 getter 메소드들이 옵셔널을 반환하게 해주면 더 좋음
    - 이럴 때는 필드 자체를 옵셔널로 선언하는 것도 좋은 방법임
 
<br/>
 
### 요약

> 값을 반환하지 못할 가능성이 있고, 호출할 때마다 반환값이 없을 가능성을 염두에 둬야 하는 메소드라면 옵셔널을 반환해야 할 상황일 수 있다. 하지만 옵셔널 반환에는 성능 저하가 뒤따르니, 성능에 민감한 메소드라면 null을 반환하거나 예외를 던지는 편이 나을 수 있다. 그리고 옵셔널 반환값 이외의 용도로 쓰는 경우는 매우 드물다.
>
 
<br/>
 