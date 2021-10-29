# 아이템 58. 전통적인 for문보다는 for-each문을 사용하라
 
<br/>
 
### for문

```java
// 컬렉션 순회
for(Iterator<Element> i = c.iterato(); i.hasNext();) {
    Element e = i.next();
    ...
}

// 배열 순회
for(int i = 0; i < a.length; i++) {
    ...
}
```

이 관용구들은 while문보다는 낫지만 가장 좋은 방법은 아니다.

- 반복자와 인덱스 변수는 코드를 지저분하게 할 뿐임
- 1회 반복에서 반복자는 세 번 등장하며, 인덱스는 네 번이나 등장함
    - 쓰이는 요소 종류가 늘어나면 오류가 생길 가능성이 높아짐

**→ 이 문제들은 for-each문을 사용하면 모두 해결된다.**
 
<br/>
 
### for-each문

for-each문의 정식 이름은 `향상된 for문(enhanced for statement)` 이다.

- 반복자와 인덱스 변수를 사용하지 않음
    - 코드가 깔끔해지고 오류가 날 일이 없음
- 하나의 관용구로 컬렉션과 배열을 모두 처리할 수 있음
    - 어떤 컨테이너를 다루는지 신경 쓰지 않아도 됨

```java
// elements 안의 각 원소 e에 대한 반복문
for (Element e : elements) {
    ...
}
```

- 반복 대상이 컬렉션이든 배열이든 속도는 그대로임
 
<br/>
 
**💡 컬렉션을 중첩해 순회하는 경우**

ex.  버그를 찾아보자

```java
enum Suit { CLUB, DIAMOND, HEART, SPADE }
enum Rank { ACE, DEUCE, THREE, FOUR, FIVE, SIX, SEVEN, EIGHT,
            NINE, TEN, JACK, QUEEN, KING}
...
static Collection<Suit> suits = Arrays.asList(Suit.values());
static Collection<Rank> ranks = Arrays.asList(Rank.values());

List<Card> deck = new ArrayList<>();
for (Iterator<Suit> i = suits.iterator(); i.hasNext();)
    for (Iterator<Rank> j = ranks.iterator(); j.hasNext();)
        deck.add(new Card(i.next(), j.next()));
```

- suits의 반복자에서 next 메소드가 너무 많이 호출됨
    - 숫자(suit)하나당 한번씩 호출돼야 하는데, 카드(rank) 하나 당 한번씩 호출됨
    - 숫자가 바닥나면 NoSuchElementException 을 던짐
    
 
<br/>
 
ex. 주사위를 두 번 굴렸을 때 나올 수 있는 모든 경우의 수

```java
enum Face { ONE, TWO, THREE, FOUR, FIVE, SIX }
...
Collection<Face> faces = EnumSet.allOf(Face.class);

for (Iterator<Face> i = faces.iterator(); i.hasNext(); )
    for (Iterator<Face> j = faces.iterator(); j.hasNext(); )
        System.out.println(i.next() + " " + j.next());
```

예외를 던지지는 않지만, 가능한 조합을 단 여섯 쌍만 출력하고 끝내버린다. 이 문제를 해결하려면 바깥 반복문에 바깥 원소를 저장하는 변수를 하나 추가해야 한다.

```java
for (Iterator<Suit> i = suits.iterator(); i.hasNext(); ) {
    Suit suit = i.next();
    for (Iterator<Rank> j = rank.iterator(); j.hasNext(); )
        deck.add(new Card(suit, j.next()));
}
```

🔨 **for-each문을 중첩하는 것**으로 더욱 간결하게 해결할 수 있다.

```java
for (Suit suit : suits)
    for (Rank rank : ranks)
        deck.add(new Card(suit, rank));
```
 
<br/>
 
**💡 for-each문을 사용할 수 없는 상황**

1. 파괴적인 필터링 (destructive filtering)
    - 컬렉션을 순회하면서 선택된 원소를 제거해야 한다면 반복자의 remove 메소드를 호출해야 함
    - 자바 8부터는 Collection의 removeIf 메소드를 사용해 컬렉션을 명시적으로 순회하는 일을 피할 수 있음
2. 변형 (transforming)
    - 리스트나 배열을 순회하면서 그 원소의 값 일부 혹은 전체를 교체해야 한다면 리스트의 반복자나 배열의 인덱스를 사용해야 함
3. 병렬 반복 (parallel iteration)
    - 여러 컬렉션을 병렬로 순회해야 한다면 각각의 반복자와 인덱스 변수를 사용해 엄격하고 명시적으로 제어해야 함
 
<br/>
 
**💡 for-each문은 컬렉션과 배열은 물론 Iterable 인터페이스를 구현한 객체라면 무엇이든 순회할 수 있다.**

Iterable을 처음부터 직접 구현하기는 까다롭지만, 원소들의 묶음을 표현하는 타입을 작성해야 한다면 Iterable을 구현하는 쪽으로 고민해보자.

```java
public interface Iterable<E> {
    // 이 객체의 원소들을 순회하는 반복자를 반환한다.
    Iterator<E> iterator();
}
```
 
<br/>
 
### 요약

> 전통적인 for문과 비교했을 때 for-each문은 명료하고, 유연하고, 버그를 예방해준다.
성능 저하도 없다. 가능한 모든 곳에서 for문이 아닌 for-each문을 사용하자.
>
 
<br/>
 