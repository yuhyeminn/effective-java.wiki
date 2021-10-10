# 아이템 47. 반환 타입으로는 스트림보다 컬렉션이 낫다
 
<br/>
 
**💡 스트림을 for-each로 반복할 수 없는 이유는 Stream이 Iterable을 확장(extends)하지 않아서다.**

Stream 인터페이스는 Iterable 인터페이스가 정의한 추상 메소드를 전부 포함할 뿐만 아니라, Iterable 인터페이스가 정의한 방식대로 동작한다. 그럼에도 for-each로 스트림을 반복할 수 없는 이유는 Stream이 Iterable을 확장(extends)하지 않아서다.

<br/>
 
ex. 

Stream의 iterator 메소드에 메소드 참조를 건네서 for-each 반복을 구현해보자.

```java
for(ProcessHandle ph : (Iterable<ProcessHandle) 
                        ProcessHandle.allProcesses()::iterator) {
    // 프로세스 처리 코드
}
```

- 메소드 참조를 매개변수화된 Iterable로 형변환하지 않으면 컴파일 오류가 발생함
- 작동은 하지만 난잡하고 직관성이 떨어짐

<br/>
 
🔨 **어댑터 메소드 사용** 

Stream<E>를 Iterable<E>로 중개해주는 어댑터

```java
// 자바의 타입 추론이 문맥을 잘 파악하여 따로 형변환하지 않아도 됨
public static <E> Iterable<E> iterableOf(Stream<E> stream) {
    return stream::iterator;
}
```

**어댑터를 사용하면 어떤 스트림도 for-each문으로 반복할 수 있다.**

```java
for (ProcessHandle p : iterableOf(ProcessHadle.allProcesses())) {
    // 프로세스 처리 코드
}
```

<br/>
 
➕ Iterable<E>를 Stream<E>로 중개해주는 어댑터

```java
public static <E> Stream<E> streamOf(Iterable<E> iterable) {
    return StreamSupport.stream(iterable.spliterator(), false);
}
```

<br/>
 
**→ 객체 시퀀스를 반환하는 메소드를 작성하는데, 이 메소드가 스트림 파이프라인에서만 쓰인다면 스트림을 반환하고, 반대로 반환된 객체들이 반복문에서만 쓰인다면 Iterable을 반환하자.**

<br/>
 
**💡 원소 시퀀스를 반환하는 공개 API의 반환 타입에는 Collection이나 그 하위 타입을 쓰는 게 일반적으로 최선이다.**

Collection 인터페이스는 Iterable의 하위 타입이고 stream 메소드도 제공하니 **반복과 스트림을 동시에 지원**하기 때문이다.

- Array도 Arrays.asList와 Stream.of 메소드로 반복과 스트림을 지원할 수 있음
- 반환하는 시퀀스의 크기가 작다면 ArrayList나 HashSet 같은 표준 컬렉션 구현체를 반환하는 게 최선일 수 있음
- but, 컬렉션을 반환한다는 이유로 크기가 큰 시퀀스를 메모리에 올려서는 안됨

<br/>
 
💡 **반환할 시퀀스가 크지만 표현을 간결하게 할 수 있다면 전용 컬렉션 구현을 고려해보자.**

ex. 주어진 집합의 멱집합을 반환하는 상황

- 원소 개수가 n개면 멱집합의 원소 개수는 2^n개가 되므로 표준 컬렉션 구현체에 저장하려는 생각은 위험함
- AbstractList를 이용하면 전용 컬렉션을 손쉽게 구현할 수 있음
- 멱집합을 구성하는 각 원소의 인덱스를 비트 벡터로 사용
    - 인덱스의 n번째 비트 값이 멱집합의 해당 원소가 원래 집합의 n번째 원소를 포함하는지의 여부를 알려줌
    - 0부터 2^n - 1 까지의 이진수와 원소 n개인 집합의 멱집합과 자연스럽게 매핑됨

```java
public class PowerSet {
    public static final <E> Collection<Set<E>> of(Set<E> s) {
        List<E> src = new ArrayList<>(s);
        if (src.size() > 30) {
            throw new IllegalArgumentException();
        }
        return new AbstractList<Set<E>>() {
            @Override public int size() {
                // 멱집합의 크기 = 2^n
                return 1 << src.size();
            }
            
            @Override public boolean contains(Object o){
                return o instanceof Set && src.containsAll((Set)o);
            }
            
            @Override public Set<E> get(int index) {
                Set<E> result = new HashSet<>();
                for(int i=0;index != 0; i++, index >>= 1)
                    if((index & 1) == 1)
                        result.add(get(i));
                return result;
            }
        }
    }
}
```

- 입력 집합 원소 수가 30을 넘으면 PowerSet.of가 예외를 던짐
    - Collection의 size 메소드가 int값을 반환하므로, PowerSet.of가 반환되는 시퀀스의 최대 길이는 Integer.MAX_VALUE 혹은 2^31 - 1로 제한됨
    - 이는 Collection을 반환 타입으로 쓸 때의 단점을 보여주는 예
- AbstractCollection을 활용해 Collection 구현체를 작성할 때는 Iterable용 메소드 외에 contains와 size만 구현하면 됨

<br/>
 
**💡 입력 리스트의 모든 부분 리스트를 스트림으로 구현해보자.**

첫 번째 원소를 포함하는 부분리스트를 그 리스트의 프리픽스(prefix), 같은 식으로 마지막 원소를 포함하는 부분리스트를 그 리스트의 서픽스(suffix)라 한다면?

**→ 어떤 리스트의 부분 리스트는 단순히 그 리스트의 '프리픽스의 서픽스'에 빈 리스트 하나만 추가하면 된다.**

```java
public class SubLists {
    public static <E> Stream<List<E>> of(List<E> list) {
        return Stream.concat(Stream.of(Collections.emptyList()),
                            prefixes(list).flatMap(SubLists::suffixes));
    }
    
    private static <E> Stream<List<E>> prefixes(List<E> list){
        return IntStream.rangeClosed(1, list.size())
            .mapToObj(end->list.subList(0, end));
    }
    
    private static <E> Stream<List<E>> suffixes(List<E> list){
        return IntStream.range(0, list.size())
            .mapToObj(start -> list.subList(start, list.size()));
    }
}
```

- Stream.concat 메소드는 반환되는 스트림에 빈 리스트를 추가함
- flatMap 메소드는 모든 프리픽스의 모든 서픽스로 구성된 하나의 스트림을 만듦
- 프리픽스들과 서픽스들은 IntStream.range와 IntStream.rangeClosed가 반환하는 연속된 정숫값들을 매핑해 만듦
    - 정수 인덱스를 사용한 표준 for 반복문의 스트림 버전
    - for 반복문을 중첩해 만든 것과 취지가 비슷함
    
    ```java
    for(int start = 0; start < src.size();start++;)
        for(int end = start + 1; end <= src.size(); end++)
            System.out.println(src.subList(start, end));
    ```
    
    ```java
    // 위 코드를 스트림으로 변환
    // 입력 리스트의 모든 부분리스트를 스트림으로 변환
    public static <E> Stream<List<E>> of(List<E> list) {
        return IntStream.range(0, list.size())
            .mapToObj(start -> IntStream.rangeClosed(start + 1, list.size())
                .mapToObj(end -> list.subList(start, end)))
            .flatMap(x -> x);
    }
    ```
    

<br/>
 
### 요약

> **원소 시퀀스를 반환하는 메소드를 작성할 때**는, 이를 스트림으로 처리하기를 원하는 사용자와 반복으로 처리하길 >원하는 사용자가 모두 있을 수 있음을 떠올리고, 양쪽을 다 만족시키려 노력하자. <br/>
>**컬렉션을 반환할 수 있다면 그렇게 하라.**<br/>
>반환 전부터 이미 원소들을 컬렉션에 담아 관리하고 있거나 컬렉션을 하나 더 만들어도 될 정도로 **원소 개수가 적다면 ArrayList 같은 표준 컬렉션에 담아 반환**하라.<br/> 
>그렇지 않으면 앞서의 멱집합 예처럼 **전용 컬렉션을 구현할지 고민하라.**<br/>
>**컬렉션을 반환하는 게 불가능하면 스트림과 Iterable 중 더 자연스러운 것을 반환하라.**
>

<br/>
 