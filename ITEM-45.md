# 아이템 45. 스트림은 주의해서 사용하라
 
<br/>
 
## 스트림 API

스트림 API는 다량의 데이터 처리 작업을 돕고자 자바 8에 추가되었다.

이 API가 제공하는 추상 개념 중 핵심은 다음의 두 가지다.

- 스트림(stream) : 데이터 원소의 유한 혹은 무한 시퀀스
- 스트림 파이프라인(stream pipeline) : 원소들로 수행하는 연산 단계를 표현

스트림 원소들은 컬렉션, 배열, 파일, 정규표현식 패턴 매처, 난수 생성기 또는 다른 스트림 등 어디로부터든 올 수 있으며 스트림 안의 데이터 원소들은 객체 참조나 기본 타입(int, long, double) 값이다.
 
<br/>
 
### 스트림 파이프라인(stream pipeline)

- 소스 스트림에서 시작해 `종단 연산(terminal operation)`으로 끝나며, 그 사이에 하나 이상의 `중간 연산(intermediate operation)`이 있을 수 있음
- 각 중간 연산은 스트림을 어떠한 방식으로 변환(transform) 함
    - 각 원소에 함수를 적용하거나 특정 조건을 만족하지 못하는 원소를 걸러 낼 수 있음
- 중간 연산들은 모두 한 스트림을 다른 스트림으로 변환함
    - 변환된 스트림의 원소 타입은 변환 전 스트림 원소 타입과 같을 수도 있고 다를 수도 있음
- 종단 연산은 마지막 중간 연산이 내놓은 스트림에 최후의 연산을 가함
    - 원소를 정렬해 컬렉션에 담거나, 특정 원소 하나를 선택하거나, 모든 원소를 출력
 
<br/>
 
**💡 스트림 파이프라인은 지연 평가(lazy evaluation)된다.**

평가는 종단 연산이 호출될 때 이뤄지며, 종단 연산에 쓰이지 않는 데이터 원소는 계산에 쓰이지 않는다. 이러한 지연 평가가 무한 스트림을 다룰 수 있게 해준다.

종단 연산이 없는 스트림 파이프라인은 아무 일도 하지 않는 명령어인 no-op과 같으니, 종단 연산을 잊지 말자.
 
<br/>
 
**💡 스트림 API는 메소드 연쇄를 지원하는 플루언트 API(fluent API)다.**

파이프라인 하나를 구성하는 모든 호출을 연결하여 단 하나의 표현식으로 완성할 수 있다. 파이프라인 여러 개를 연결해 표현식 하나로 만들 수도 있다.
 
<br/>
 
**💡 스트림 파이프라인은 순차적으로 수행된다.**

파이프라인을 병렬로 실행하려면 파이프라인을 구성하는 스트림 중 하나에서 parallel 메소드를 호출해주기만 하면 되나, 효과를 볼 수 있는 상황은 많지 않다.
 
<br/>
 
### **스트림을 언제 써야 할까?**

스트림을 제대로 사용하면 프로그램이 짧고 깔끔해지지만, 잘못 사용하면 읽기 어렵고 유지보수도 힘들어진다. 스트림을 언제 써야하는지를 규정하는 규칙은 없지만 참고할 만한 노하우는 있다.

ex. 사전 파일에서 단어들을 읽어 사용자가 지정한 문턱값보다 원소 수가 많은 아나그램(anagram) 그룹을 출력하는 프로그램

```java
public class Anagrams {
    public static void main(String[] args) throws IOException {
        File dictionary = new File(args[0]);
        int minGroupSize = Integer.parseInt(args[1]);
        
        Map<String, Set<String>> groups = new HashMap<>();
        try(Scanner s = new Scanner(dictionary)) {
            while(s.hasNext()) {
                String word = s.next();
                **groups.computeIfAbsent(alphabetize(word),
                   (unuesd) -> new TreeSet<>()).add(word);**
            }
        }
        
        for(Set<String> group : group.values())
            if(group.size() >= minGroupSize)
                System.out.println(group.size() + ": " + group);
    }
    private static String alphabetize(String s) {
        char[] a = s.toCharArray();
        Arrays.sort(a);
        return new String(a);
    }
}
```

- computeIfAbsent 메소드를 사용하면 각 키에 다수의 값을 매핑하는 맵을 쉽게 구현할 수 있음
    - 맵 안에 키가 있는지 찾은 다음, 있으면 단순히 그 키에 매핑된 값을 반환함
    - 키가 없으면 건네진 함수 객체를 키에 적용하여 값을 계산해낸 다음 그 키와 값을 매핑해놓고, 계산된 값을 반환함
 
<br/>
 
**1) 스트림을 과하게 사용한 경우**

- 사전 파일을 여는 부분만 제외하면 프로그램 전체가 단 하나의 표현식으로 처리됨

```java
public class Anagrmas {
    public static void main(String[] args) throws IOException {
        Path dictionary = Paths.get(args[0]);
        int minGroupSize = Integer.parseInt(args[1]);
        
        try(Stream<String> words = Files.lines(dictionary)) {
            words.collect(
                groupingBy(word -> word.chars().sorted()
                           .collect(StringBuilder::new, 
                              (sb, c) -> sb.append((char) c),
                              StringBuilder::append).toString()))
              .values().stream()
              .filter(group -> group.size() >= minGroupSize)
              .map(groupt -> group.size() + ": " + group)
              .forEach(System.out::println);
        }
    }
}
```

→ 코드는 짧지만 읽기는 어렵다. 이처럼 스트림을 과용하면 프로그램이 읽거나 유지보수하기 어려워진다.
 
<br/>
 
2**) 스트림을 적절히 사용한 경우**

```java
public class Anagrmas {
    public static void main(String[] args) throws IOException {
        Path dictionary = Paths.get(args[0]);
        int minGroupSize = Integer.parseInt(args[1]);
        
        try(Stream<String> words = Files.lines(dictionary)) {
            words.collect(groupingBy(word -> alphabetize(word)))
              .values().stream()
              .filter(group -> group.size() >= minGroupSize)
              .forEach(g -> System.out.println(g.size() + ": " + g));
        }
    }
}
```

- try-with-resources 블록에서 사전 파일을 열고, 파일의 모든 라인으로 구성된 스트림을 얻음
- 스트림 변수의 이름을 words로 지어 스트림 안의 각 원소가 단어(word)임을 명확히 함
- 이 스트림의 파이프라인에는 중간 연산은 없으며, 종단 연산에서는 모든 단어를 수집해 맵으로 모음
- 이 맵의 values()가 반환한 값으로부터 새로운 Stream<List<String>> 스트림을 열음
    - 이 스트림의 원소는 아나그램 리스트
- 그 리스트들 중 원소가 minGroupSize보다 적은 것은 필터링돼 무시됨
- 종단 연산인 forEach는 살아남은 리스트를 추력함
 
<br/>
 
**⚠ 람다에서는 타입 이름을 자주 생략하므로 매개변수 이름을 잘 지어야 스트림 파이프라인의 가독성이 유지된다.**
 
<br/>
 
**⚠ 파이프라인에서는 타입 정보가 명시되지 않거나 임시변수를 자주 사용하기 때문에, alphabetize와 같이 도우미 메소드를 적절히 활용하는 것이 중요하다.**
 
<br/>
 
**💡 자바는 char용 스트림을 지원하지 않는다.**

alphabetize 메소드도 스트림을 사용해 다르게 구현할 수도 있지만, 명확성이 떨어지고 잘못 구현할 가능성이 커진다. 자바가 기본 타입인 char용 스트림을 지원하지 않기 때문이다.

ex. char 값들을 스트림으로 처리하는 예제

```java
"Hello world!".chars().forEach(System.out::print);
```

chars()가 반환하는 스트림의 원소는 int값이기 때문에 Hello world!가 아닌 정수값을 출력한다.

```java
"Hello world!".chars().forEach(x -> System.out.print((char) x));
```

위와 같이 형변환을 명시적으로 해줘야 원하는 출력값을 얻어 낼 수 있다.

하지만 **char값들을 처리할 때는 스트림을 삼가는 편이 낫다.**
 
<br/>
 
**💡 함수 객체로는 할 수 없지만 코드블록으로는 할 수 있는 경우**

- 코드 블록에서는 범위 안의 지역변수를 읽고 수정할 수 있다. 하지만 람다에서는 final이거나 사실상 final인 변수만 읽을 수 있고, 지역변수를 수정하는 건 불가능하다.
- 코드 블록에서는 return 문을 사용해 메소드에서 빠져나가거나, break나 continue문으로 블록 바깥의 반복문을 종료하거나 반복을 한 번 건너뛸 수 있다. 또한 메소드 선언에 명시된 검사 예외를 던질 수 있다. 하지만 람다로는 이 중 어떤 것도 할 수 없다.
 
<br/>
 
**💡 스트림을 적용하기에 좋은 경우**

- 원소들의 시퀀스를 일관되게 변환한다.
- 원소들의 시퀀스를 필터링한다.
- 원소들의 시퀀스를 하나의 연산을 사용해 결합한다(더하기, 연결하기, 최솟값 구하기 등).
- 원소들의 시퀀스를 컬렉션에 모은다(공통된 속성 기준으로).
- 원소들의 시퀀스에서 특정 조건을 만족하는 원소를 찾는다.
 
<br/>
 
**💡 스트림으로 처리하기 어려운 경우**

- 한 데이터가 파이프라인의 여러 단계를 통과할 때, 이 데이터의 각 단계에서의 값들에 동시에 접근하기 어려운 경우
    - 스트림 파이프라인은 한 값을 다른 값에 매핑하고 나면 원래의 값은 잃는 구조이기 때문
    - 매핑 객체를 사용해 우회할 수도 있지만, 매핑 객체가 필요한 단계가 여러 곳이라면 코드 양도 많고 지저분해져 스트림을 쓰는 목적과 멀어짐

*→ 가능한 경우라면, **앞 단계의 값이 필요할 때 매핑을 거꾸로 수행**하는 방법이 낫다.*
 
<br/>
 
ex. 처음 20개의 메르센 소수를 출력하는 프로그램

- 메르센 수는 2^p - 1 형태의 수
    - p가 소수이면 해당 메르센 수도 소수일 수 있는데 이때의 수를 메르센 소수라 함

```java
// 무한 스트림을 반환하는 메소
static Stream<BigInteger> primes() {
   return Stream.iterate(TWO, BigInteger::nextProbablePrime);
}
```

- 메소드 이름 primes는 스트림의 원소가 소수임을 말해줌
    - 스트림을 반환하는 메소드 이름은 가독성을 위해 원소의 정체를 알려주는 복수 명사로 쓰기를 추천함
- Stream.iterate 정적 팩토리는 매개변수를 2개 받음
    - 스트림의 첫 번째 원소
    - 스트림에서 다음 원소를 생성해주는 함수

```java
public static void main(String[] args) {
    primes().map(p -> TWO.pow(p.intValueExact()).subtract(ONE))
        .filter(mersenne -> mersenne.isProbablePrime(50))
        .limit(20)
        .forEach(System.out::println);
}
```

- 소수들을 사용해 메르센 수를 계산하고, 결괏값이 소수인 경우만 남긴 다음, 결과 스트림의 원소 수를 20개로 제한해놓고 작업이 끝나면 결과를 출력함
 
<br/>
 
*🔍 이제 각 메르센 소수의 앞에 지수(p)를 출력하길 원한다고 해보자.*

이 값은 초기 스트림에만 나타나므로 결과를 출력하는 종단 연산에서는 접근 할수 없다.

하지만 다행히 **첫 번째 중간 연산에서 수행한 매핑을 거꾸로 수행해 메르센 수의 지수를 쉽게 계산해낼 수 있다.**

```java
.forEach(mp -> System.out.println(mp.bitLength() + ": " + mp));
```

지수는 단순히 숫자를 이진수로 표현한 다음 몇 비트인지를 세면 나오므로, 종단 연산을 위처럼 작성하면 원하는 결과를 얻을 수 있다.
 
<br/>
 
**💡 스트림과 반복 중 어느 쪽을 써야 할 지 바로 알기 어려운 작업도 많다.**

ex. 카드 덱을 초기화 하는 작업

이 작업은 두 집합의 원소들로 만들 수 있는 가능한 모든 조합을 계산하는 문제이며, 이것을 **두 집합의 데카르트 곱**이라고 부른다.

- 카드는 숫자(rank)와 무늬(suit)를 묶은 불변 값 클래스이고, 숫자와 무늬는 모두 열거 타입
- for-each 반복문을 중첩해 구현
    
    ```java
    private static List<Card> newDeck() {
        List<Card> result = new ArrayList<>();
        for (Suit suit : Suit.values()) 
            for (Rank rank : Rank.values())
                result.add(new Card(suit, rank));
        return result;
    }
    ```
    
- 스트림을 이용해 구현
    
    ```java
    private static List<Card> newDeck() {
        return Stream.of(Suit.values())
            .flatMap(suit -> 
                Stream.of(Rank.values())
                    .map(rank -> new Card(suit, rank)))
            .collect(toList());
    }
    ```
    

→ 결국은 개인 취향과 프로그래밍 환경의 문제. 스트림 방식이 나아 보이고 동료들도 스트림 코드를 이해할 수 있고 선호한다면 스트림 방식을 사용하자.
 
<br/>
 
### 요약

> 스트림을 사용해야 멋지게 처리할 수 있는 일이 있고, 반복 방식이 더 알맞은 일도 있다. 그리고 수많은 작업이 이 둘을 조합했을 때 가장 멋지게 해결된다. 어느 쪽을 선택하는 확고부동한 규칙은 없지만 참고할 만한 지침 정도는 있다. 어느 쪽이 나은지가 확연히 드러나는 경우가 많겠지만, 아니더라도 방법은 있다. 스트림과 반복 중 어느 쪽이 나은지 확신하기 어렵다면 둘 다 해보고 더 나은 쪽을 택하라.
>
 
<br/>
 