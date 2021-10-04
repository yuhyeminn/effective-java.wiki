# 아이템 46. 스트림에서는 부작용 없는 함수를 사용하라
 
<br/>
 
**💡 스트림 패러다임의 핵심은 계산을 일련의 변환(transformation)으로 재구성하는 부분이다.**

- 각 변환 단계는 가능한 한 이전 단계의 결과를 받아 처리하는 순수 함수여야 함
    - 순수 함수
        - 오직 입력만이 결과에 영향을 주는 함수
        - 다른 가변상태를 참조하지 않고, 함수 스스로도 다른 상태를 변경하지 않음
- 중간 단계든 종단 단계든 스트림 연산에 건네는 함수 객체는 모두 부작용(side effect)이 없어야 함
 
<br/>
 
ex. 텍스트 파일에서 단어별 수를 세어 빈도표를 만드는 프로그램

**❌ 스트림 패러다임을 이해하지 못한 채 API만 사용한 코드**

```java
Map<String, Long> freq = new HashMap<>();
try (Stream<String> words = new Scanner(file).tokens()) {
    words.forEach(word -> {
        freq.merge(word.toLowerCase(), 1L, Long::sum);
    });
}
```

- 스트림 코드를 가장한 반복적 코드 - 스트림 코드라 할 수 없음 !
- 반복적 코드보다 길고, 읽기 어렵고, 유지보수에도 좋지 않음
- 모든 연산이 종단 연산인 forEach에서 일어남
    - 이 때 외부 상태(빈도표)를 수정하는 람다를 실행하면 문제가 생김
- **forEach 연산은 종단 연산 중 기능이 가장 적고 가장 '덜'스트림다움**
    - 병렬화할 수도 없음
    - 스트림 계산 결과를 보고할 때만 사용하고, 계산하는 데엔 쓰지 말 것 !
    
 
<br/>
 
**🔨 스트림을 제대로 활용해 수정한 코드**

```java
Map<String, Long> freq;
try (Stream<String> words = new Scanner(file).tokens()) {
   freq = words.collect(groupingBy(String::toLowerCase, counting()));
}
```

- 이 코드는 수집기(collector)를 사용함
    - 수집기가 생성하는 객체는 일반적으로 컬렉션임
    - **수집기를 사용하면 스트림의 원소를 손쉽게 컬렉션으로 모을 수 있음**
    - `toList()` , `toSet()` , `toCollection(collectionFactory)`
    차례로 리스트, 집합, 프로그래머가 지정한 컬렉션 타입을 반환함
 
<br/>
 
**💡 빈도표에서 가장 흔한 단어 10개를 뽑아내는 스트림 파이프라인을 작성해보자.**

```java
List<String> topTen = freq.keySet().stream()
    .sorted(comparing(freq::get).reversed())
    .limit(10)
    .collect(toList());
```

> toList는 Collectors의 메소드이며, Collectors의 멤버를 정적 임포트하여 쓰면 스트림 파이프라인 가독성이 좋아진다.
> 
- comparing(freq::get).reversed()
    - freq::get은 입력받은 단어를 빈도표에서 찾아 그 빈도를 반환함
    - 가장 흔한 단어가 위로 오도록 비교자를 역순으로 정렬함
 
<br/>
 
## Collectors가 제공하는 메소드

### toMap

**💡 `toMap(keMapper, valueMapper)`**

가장 간단한 맵 수집기로, 스트림 원소를 키에 매핑하는 함수와 값에 매핑하는 함수를 인수로 받는다.

```java
private static final Map<String, Operation> stringToEnum =
    Stream.of(values()).collect(
        toMap(Object::toString, e -> e));
```

- 이 toMap 형태는 스트림의 각 원소가 고유한 키에 매핑되어 있을 때 적합함
- 스트림 원소 다수가 같은 키를 사용한다면 IllegalStateException을 던질 것
- 더 복잡한 toMap이나 groupingBy는 이런 충돌을 다루는 다양한 전략을 제공함
    
    ex. toMap에 키 매퍼와 값 매퍼는 물론 병합(merge)함수까지 제공할 수 있음
    
    - 병합 함수의 형태는 BinaryOperator<U> → U는 맵의 값 타입
    - 같은 키를 공유하는 값들은 이 병합함수를 사용해 기존 값에 합쳐짐
 
<br/>
 
**💡 인수 3개를 받는 toMap은 어떤 키와 그 키에 연관된 원소들 중 하나를 골라 연관 짓는 맵을 만들 때 유용하다.**

```java
// 다양한 음악가의 앨범들을 담은 스트림을 가지고, 음악가와 베스트앨범을 연관지음
Map<Artist, Album> toHits = albums.collect(
    toMap(Album::artist, a->a, maxBy(comparing(Album::sales))));
```

- 비교자로 BinaryOperator에서 정적 임포트한 maxBy라는 정적 팩토리 메소드를 사용함
    - maxBy는 Comparator<T>를 입력받아 BinaryOperator<T>를 반환함
    - 위의 경우 comparing이 maxBy에 넘겨줄 비교자를 반환하는데, 자신의 키 추출 함수로는 Album::sales를 받음
- "앨범 스트림을 맵으로 바꾸는데, 이 맵은 각 음악가와 그 음악가의 베스트 앨범을 짝지은 것이다."
- **충돌이 나면 마지막 값을 취하는(last-write-wins) 수집기를 만들때도 유용하다.**
    
    ```java
    toMap(keyMapper, valueMapper, (oldVal, newVal) -> newVal)
    ```
    
    - 매핑 함수가 키 하나에 연결해준 값들이 모두 같을 때, 혹은 값이 다르더라도 모두 허용되는 값일 때 이렇게 동작하는 수집기가 필요함
    
 
<br/>
 
**💡 세번째이자 마지막 toMap은 네 번째 인수로 맵 팩토리를 받는다.**
 
<br/>
 
**💡 세 가지 toMap에는 변종이 있는데, 그 중 `toConcurrentMap`은 병렬 실행된 후 결과로 ConcurrentHashMap 인스턴스를 생성한다.**
 
<br/>
 
---
 
<br/>
 
### groupingBy

이 메소드는 **입력으로 분류 함수(classfier)를 받고 출력으로는 원소들을 카테고리별로 모아 놓은 맵을 담은 수집기를 반환**한다.

- 분류 함수는 입력받은 원소가 속하는 카테고리를 반환함
    - 이 카테고리가 해당 원소의 맵 키로 쓰임
- 다중정의된 groupingBy 중 가장 간단한 형태는 분류 함수 하나를 인수로 받아 맵을 반환함
    - 반환된 맵에 담긴 각각의 값은 해당 카테고리에 속하는 원소들을 담은 리스트
    - ex. 아이템45의 아나그램 프로그램에서 사용한 수집기
    
    ```java
    words.collect(groupingBy(word -> alphabetize(word)))
    ```
    
 
<br/>
 
**💡 groupingBy가 반환하는 수집기가 리스트 외의 값을 갖는 맵을 생성하게 하려면, 분류 함수와 함께 다운스트림(downstream) 수집기도 명시해야 한다.**

- 다운스트림 수집기는 해당 카테고리의 모든 원소를 담은 스트림으로부터 값을 생성하는 일을 함
- 이 매개변수를 사용하는 가장 간단한 방법은 **toSet()**을 넘기는 것
    - 그러면 groupingBy는 원소들의 리스트가 아닌 집합(Set)을 값으로 갖는 맵을 만들어냄
- **toCollection(collectionFactory)**를 넘기는 방법도 있음
    - 컬렉션을 값으로 갖는 맵을 생성함
    - 원하는 컬렉션 타입을 선택할 수 있어 유연성이 높아짐
- **counting()**을 넘기는 방법도 있음
    - 각 카테고리를 해당 카테고리에 속하는 원소의 개수와 매핑한 맵을 얻음
 
<br/>
 
**💡 groupingBy의 세 번째 버전은 다운 스트림 수집기에 더해 맵 팩터리도 지정할 수 있게 해준다.**

- 이 groupingBy를 사용하면 맵과 그 안에 담긴 컬렉션의 타입을 모두 지정할 수 있음
- 이 메소드는 점층적 인수 목록 패턴(telescoping argument list pattern)에 어긋남
    - mapFactory 매개변수가 downStream 매개변수보다 앞에 놓임
    
 
<br/>
 
**💡 각 groupingBy에 대응하는 groupingByConcurrent 메소드도 있으며, 대응하는 메소드의 동시 수행 버전으로 ConcurrentHashMap 인스턴스를 만들어준다.**
 
<br/>
 
---
 
<br/>
 
**💡 partitioningBy**

- **분류 함수 자리에 predicate를 받고 키가 Boolean인 맵을 반환함**
- predicate에 더해 다운스트림 수집기까지 입력받는 버전도 다중정의되어 있음
 
<br/>
 
**💡 다음 메소드들이 반환하는 수집기는 다운스트림 수집기 전용이다.**

- **counting**
    - Stream의 count 메소드를 직접 사용하여 같은 기능을 수행할 수 있으니 `collect(counting())` 형태로 사용할 일은 전혀 없음
- **summing, averaging, summarizing**
    - int, long, double 스트림용으로 하나씩 존재함
- **다중정의된 reducing 메소드들, filtering, mapping, flatMapping, collectingAndThen**
    - 설계 관점에서 보면, 이 수집기들은 스트림 기능의 일부를 복제하여 다운스트림 수집기를 작은 스트림처럼 동작하게 한 것임
 
<br/>
 
**💡 maxBy와 minBy**

- Collectors의 메소드지만 '수집'과는 관련이 없음
- **스트림에서 값이 가장 작은 혹은 큰 원소를 찾아 반환함**
- java.util.function.BinaryOperator의 minBy와 maxBy 메소드가 반환하는 이진 연산자의 수집기 버전임
 
<br/>
 
**💡 joining**

- **CharSequence 인스턴스의 스트림에만 적용할 수 있음**
- 매개변수가 없는 joining
    - 단순히 원소들을 연결(concatenate)하는 수집기를 반환함
- 인수가 1개인 joining
    - CharSequence 타입의 구분문자(delimiter)를 매개변수로 받음
    - 연결 부위에 이 구분문자를 삽입함
    - ex. 구분문자로 쉼표를 입력하면 CSV 형태의 문자열을 만들어줌
- 인수가 3개인 joining
    - 구분문자에 더해 접두문자(prefix)와 접미문자(suffix)도 받음
    - 접두, 구분, 접미문자를 각각 `[` `,` `]` 로 지정하여 얻은 수집기는 마치 컬렉션을 출력한 듯한 문자열을 생성함
 
<br/>
 
### 요약

> 스트림 파이프라인 프로그래밍의 핵심은 부작용 없는 함수 객체에 있다.
스트림뿐 아니라 스트림 관련 객체에 건네지는 모든 함수 객체가 부작용이 없어야 한다. 종단 연산 중 forEach는 스트림이 수행한 계산 결과를 보고할 때만 이용해야 한다. 계산 자체에는 이용하지 말자. 스트림을 올바로 사용하려면 수집기를 잘 알아둬야 한다. **가장 중요한 수집기 팩토리는 toList, toSet, groupingBy, joining이다.**
>
 
<br/>
 