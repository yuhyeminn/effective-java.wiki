# 아이템 21. 인터페이스는 구현하는 쪽을 생각해 설계하라
 
<br/>
 
### 디폴트 메소드(default method)

디폴트 메소드를 선언하면, 그 인터페이스를 구현한 후 디폴트 메소드를 재정의하지 않은 모든 클래스에서 디폴트 구현이 쓰이게 된다.

- but, 모든 기존 구현체들과 매끄럽게 연동되진 않음
- 자바 8의 핵심 컬렉션 인터페이스들에 다수의 디폴트 메소드가 추가됨
    - 람다를 사용하기 위함
    - 자바 라이브러리의 디폴트 메소드는 코드 품질이 높고 범용적이라 대부분 상황에서 잘 작동함
- 생각할 수 있는 모든 상황에서 불변식을 해치지 않는 디폴트 메소드를 작성하기란 어려움
 
<br/>
 
#### 💡 ex. Collection 인터페이스에 추가된 removeIf 메소드

- 주어진 boolean 함수(predicate;프레디키트)가 true를 반환하면 모든 원소를 제거함
- 디폴트 구현은 반복자를 이용해 순회하면서 각 원소를 인수로 넣어 프레디키트를 호출하고, 프레디키트가 true를 반환하면 반복자의 remove 메소드를 호출해 그 원소를 제거함

```java
default boolean removeIf(Predicate<? supber E> filter) {
    Objects.requireNull(filter);
    boolean result = false;
    for (Iterator<E> it = iterator(); it.hasNext();){
        if(filter.test(it.next())) {
            it.remove();
            result = true;
        }
    }
    return result;
}
```

- 범용적이지만, 모든 Collection 구현체와 잘 어우러지는 것은 아님

    → `org.apache.commons.collections4.collection.SynchronizedCollection`

    - 모든 메소드에서 주어진 락 객체로 동기화한 후, 내부 컬렉션 객체에 기능을 위임하는 래퍼 클래스
        - java.util의 Collections.synchronizedCollection 정적 팩토리 메소드가 반환하는 클래스와 비슷함
    - 이 클래스는 removeIf 메소드를 재정의하고 있지 않음
        - 만약 재정의 한다면, 모든 메소드 호출을 알아서 동기화 해주지 못함
        - removeIf의 구현은 동기화에 관해 아무것도 모르므로 락 객체를 사용할 수 없음
    - SynchronizedCollection 인스턴스를 여러 스레드가 공유하는 환경에서, 한 스레드가 removeIf를 호출하면 `ConcurrentModificationException` 이 발생하거나 다른 오류를 낼 수 있음
 
<br/>
 
#### 💡 자바 플랫폼 라이브러리의 예방 조치

- 구현한 인터페이스의 디폴트 메소드를 재정의하고, 다른 메소드에서는 디폴트 메소드를 호출하기 전에 필요한 작업을 수행하도록 함
    - `Collctions.synchronizedCollection` 이 반환하는 package-private 클래스들은 removeIf를 재정의함
 
<br/>
 
#### 💡 디폴트 메소드는 컴파일에 성공하더라도 기존 구현체에 런타임 오류를 일으킬 수 있다.
 
<br/>
 
#### 💡 기존 인터페이스에 디폴트 메소드로 새 메소드를 추가하는 일은 꼭 필요한 경우가 아니라면 피해야 한다.

- 반면, 새로운 인터페이스를 만드는 경우라면 표준적인 메소드 구현을 제공하는 데 아주 유용한 수단임
    - 인터페이스를 더 쉽게 구현해 활용할 수 있게끔 해줌
 
<br/>
 
#### 💡 디폴트 메소드는 인터페이스로부터 메소드를 제거하거나 기존 메소드의 시그니처를 수정하는 용도가 아님을 명심해야 한다.
 
<br/>
 
### 요약

> 디폴트 메소드라는 도구가 생겼더라도 인터페이스를 설계할 때는 여전히 세심한 주의를 기울여야 한다.  디폴트 메소드로 기존 인터페이스에 새로운 메소드를 추가하면 커다란 위험도 딸려 올 수 있기 때문이다.
또한 새로운 인터페이스라면 릴리스 전에 반드시 테스트를 거쳐야 한다. 인터페이스를 릴리스한 후라도 결함을 수정하는 게 가능한 경우도 있겠지만, 절대 그 가능성에 기대서는 안된다.

 
<br/>
 