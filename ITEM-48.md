# 아이템 48. 스트림 병렬화는 주의해서 적용하라
 
<br/>
 
**💡 자바의 동시성 프로그래밍 지원**

- 첫 릴리스(1996) - 스레드, 동기화, wait/notify 지원
- 자바5 - java.util.concurrent 라이브러리, 실행자(Executor) 프레임워크 지원
- 자바7 - 고성능 병렬 분해(parallel decom-position)프레임워크인 포크-조인(fork-join) 패키지 추가
- 자바 8 - parallel 메소드만 한 번 호출하면 파이프라인을 병렬 실행할 수 있는 스트림 지원

*→ 자바로 동시성 프로그램을 작성하기가 점점 쉬워지고 있지만, 이를 올바르고 빠르게 작성하는 일은 여전히 어려운 작업이다.*

<br/>
 
**💡 동시성 프로그래밍을 할 때는 안정성(safety)과 응답 가능(liveness)상태를 유지해야 한다.**

이는 병렬 스트림 파이프라인 프로그래밍에서도 다를 바 없다.

<br/>
 
ex. 아이템 45의 메르센 소수 생성 프로그램

```java
public static void main(String[] args) {
    primes().map(p -> TWO.pow(p.intValueExact()).subtract(ONE))
        .filter(mersenne -> mersenne.isProbablePrime(50))
        .limit(20)
        .forEach(System.out::println);
}
```

- 속도를 높이기 위해 스트림 파이프라인의 parallel()을 호출한다면?
    - 아무것도 출력되지 않으며 CPU는 90%나 차지하는 상태가 무한히 계속됨 **(응답 불가 : liveness failure)**
    - 스트림 라이브러리가 이 파이프라인을 병렬화하는 방법을 찾아내지 못했기 때문
- **데이터 소스가 Stream.iterate거나 중간 연산으로 limit를 쓰면 파이프라인 병렬화로는 성능 개선을 기대할 수 없음**
- 파이프라인 병렬화는 limit을 다룰 때 CPU 코어가 남는다면 원소를 몇개 더 처리한 후 제한된 개수 이후의 결과를 버려도 아무런 해가 없다고 가정함
    - but, 이 코드는 원소 하나를 계산하는 비용이 그 이전까지의 원소 전부를 계산한 비용을 합친것만큼 듦
    - 그래서 이 파이프라인은 자동 병렬화 알고리즘이 제 기능을 못하게 마비시킴

<br/>
 
**💡 언제 스트림 파이프라인 병렬화를 하면 좋을까?**

스트림의 소스가 ArrayList, HashMap, HashSet, ConcurrentHashMap의 인스턴스이거나 배열, int 범위, long 범위일 때 병렬화의 효과가 가장 좋다.

- 이 자료구조들은 **모두 데이터를 원하는 크기로 정확하고 손쉽게 나눌 수 있어서 일을 다수의 스레드에 분배하기에 좋음**
    - 나누는 작업은 Spliterator가 담당함
    - Spliterator 객체는 Stream이나 Iterable의 spliterator 메소드로 얻어올 수 있음
- 원소들을 순차적으로 실행할 때 **참조 지역성(locality of reference)이 뛰어남**
    - **이웃한 원소의 참조들이 메모리에 연속해서 저장되어 있음**
    - 참조들이 가리키는 실제 객체가 메모리에서 떨어져있다면 참조 지역성이 나빠짐
    - 기본 타입의 배열이 참조 지역성이 가장 뛰어난 자료구조

<br/>
 
**💡 스트림 파이프라인의 종단 연산의 동작방식은 병렬 수행 효율에 영향을 준다.**

- 종단 연산의 작업량이 전체 작업에서 많은 비중을 차지하면서 순차적인 연산이라면 파이프라인 병렬 수행의 효과는 제한됨
- **종단 연산 중 병렬화에 가장 적합한 것은 축소(reduction)**
    - 축소 : 파이프라인에서 만들어진 모든 원소를 하나로 합치는 작업
    - Stream의 reduce 메소드 중 하나, 혹은 mix, max, count, sum 같이 완성된 형태로 제공되는 메소드 중 하나를 선택해 수행함
- anyMatch, allMatch, noneMatch처럼 조건에 맞으면 바로 반환되는 메소드도 병렬화에 적합함
- **가변 축소(mutable reduction)를 수행하는 Stream의 collection 메소드는 병렬화에 적합하지 않음**
    - 컬렉션을 합치는 부담이 큼

<br/>
 
💡 직접 구현한 Stream, Iterable, Collection이 병렬화하려면 spliterator 메소드를 재정의하고, 결과 스트림의 병롤화 성능을 강도 높게 테스트하라.

<br/>
 
**💡 스트림을 잘못 병렬화하면 성능이 나빠질 뿐만 아니라 결과가 잘못되거나 예상 못한 동작이 발생할 수 있다.**

- 결과가 잘못되거나 오동작 하는 것은 **안전 실패(safety failure)**라 함
- 안전 실패는 병렬화한 파이프라인이 사용하는 mappers, filters, 혹은 프로그래머가 제공한 다른 **함수 객체가 명세대로 동작하지 않을 때** 벌어질 수 있음
- Stream 명세는 이 때 사용되는 함수 객체에 관한 엄중한 규약을 정의함
    
    ex) Stream의 reduce 연산에 건네지는 accumulator(누적기), combiner(결합기) 함수
    
    - 반드시 **결합법칙을 만족하고(associative), 간섭받지 않고(non-interfering), 상태를 갖지 않아야(stateless) 함**

<br/>
 
**💡 출력 순서를 순차 버전처럼 정렬하고 싶다면 종단 연산 forEach를 forEachOrdered로 바꿔주면 된다.**

<br/>
 
**💡 파이프라인이 수행하는 진짜 작업이 병렬화에 드는 추가 비용을 상쇄하지 못한다면 성능 향상은 미미할 수 있다.**

스트림 안의 원소 수와 원소당 수행되는 코드 줄 수를 곱해보자. 이 값이 최소 수십만은 되어야 성능 향상을 맛볼 수 있다.

<br/>
 
**💡 스트림 병렬화는 오직 성능 최적화 수단임이기에 반드시 성능을 테스트하여 병렬화를 사용할 가치가 있는지 확인해야 한다.**

보통은 병렬 스트림 파이프라인도 공통의 포크-조인풀에서 수행되므로, 잘못된 파이프라인 하나가 시스템의 다른 부분의 성능에까지 악영향을 줄 수 있음을 유념하자.

<br/>
 
**💡 스트림 파이프라인 병렬화가 효과를 제대로 발휘하는 예제**

ex.  𝝿(n), 즉 n보다 작거나 같은 소수의 개수를 계산하는 함수

```java
static long pi(long n) {
    return LongStream.ragneClosed(2, n)
        .mapToObj(BigInteger::valueOf)
        .filter(i -> i.isProbablePrime(50))
        .count();
}
```

→ 𝝿(10^n)을 계산하는 데 약 31초가 걸림

```java
static long pi(long n) {
    return LongStream.ragneClosed(2, n)
        .parallel()
        .mapToObj(BigInteger::valueOf)
        .filter(i -> i.isProbablePrime(50))
        .count();
}
```

→ parallel() 호출을 하나 추가한 것인데, 시간이 9.2초로 단축됨 (3.37배)

→ but, n이 크다면 이 방식으로 계산하는 것은 좋지 않음 

→ 레머의 공식(Lehmer's Formula)이라는 훨씬 효율적인 알고리즘이 있음

<br/>
 
**💡 무작위 수들로 이뤄진 스트림을 병렬화하려거든 ThreadLocalRandom보다는 SplittableRandom 인스턴스를 이용하자.**

- SplittableRandom을 병렬화하면 성능이 선형으로 증가함
- ThreadLocalRandom은 단일 스레드에 쓰고자 만들어졌기 때문에 스트림용 데이터 소스로도 사용할 순 있지만 SplittableRandom만큼 빠르지 않음
- Random은 모든 연산을 동기화하기 때문에 병렬화하면 최악의 성능을 보임

<br/>
 
### 요약

> 계산도 올바로 수행하고 성능도 빨라질 거라는 확신 없이는 스트림 파이프라인 병렬화는 시도조차 하지 말라. 
스트림을 잘못 병렬화하면 프로그램을 오동작하게 하거나 성능을 급격히 떨어뜨린다. 병렬화하는 편이 낫다고 믿더라도, 수정 후의 코드가 여전히 정확한지 확인하고 운영 환경과 유사한 조건에서 수행해보며 성능지표를 유심히 관찰하라. 
그래서 계산도 정확하고 성능도 좋아졌음이 확실해졌을 때, 오직 그럴 때만 병렬화 버전 코드를 운영 코드에 반영하라.
>

<br/>
 