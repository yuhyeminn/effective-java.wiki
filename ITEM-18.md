# 아이템 18. 상속보다는 컴포지션을 사용하라
 
<br/>
 
### 상속

상속은 코드를 재사용하는 강력한 수단이지만, 항상 최선은 아니다.

- 안전한 상속의 경우
    - 상위 클래스와 하위 클래스가 같은 프로그래머가 통제하는 패키지 안에 있을 경우
    - 확장할 목적으로 설계되었고 문서화도 잘 된 클래스
- 위험한 상속의 경우
    - 다른 패키지의 구체 클래스를 상속하는 경우
 
<br/>
 
**💡 메소드 호출과 달리 상속은 캡슐화를 깨뜨린다.**

- **상위 클래스가 어떻게 구현되느냐에 따라 하위 클래스의 동작에 이상이 생길 수 있음**
    - 설계자가 확장을 충분히 고려하고 문서화도 제대로 해둬야 함

ex. HashSet이 생성된 이후 원소가 몇개 더해졌는지 알 수 있게 변형한 클래스

```java
public class InstrumentedHashSet<E> extends HashSet<E> {
    // 추가된 원소의 수
    private int addCount = 0;
    
    public InstrumentedHashSet(){ }
    
    public InstrumentedHashSet(int initCap, float loadFactor){
        super(initCap, loadFactor);
    }
    
    @Override public boolean add(E e) {
        addCount++;
        return super.add(e);
    }
    
    @Override public boolean addAll(Collection<? extends E> c){
        addCount += c.size();
        return super.addAll(c);
    }
    
    public int getAddCount(){
        return addCount;
    }
}
```

addAll 메소드로 원소 3개 추가 후 getAddCount 호출

```java
InstrumentedHashSet<String> s = new InstrumentedHashSet<>();
s.addAll(List.of("틱", "탁탁", "펑"));

System.out.println(s.getAddCount());    // 6
```

**→ HashSet의 addAll 메소드가 add 메소드를 사용해 구현되어있기 때문에 기대값인 3이 아닌 6이 반환됨**

- 이런 내부 구현 방식은 HashSet문서에는 쓰여 있지 않음
    - 자신의 다른 부분을 사용하는 '자기사용(self-use)' 여부는 해당 클래스의 내부 구현 방식에 해당함
- 해결 1) **하위클래스에서 addAll 메소드를 재정의 하지 않도록 함**
    - addAll 메소드가 add메소드를 사용해 구현했음을 가정한 해법이라 한계를 지님
- 해결 2) **addAll 메소드를 다른 식으로 재정의**
    - 주어진 컬렉션을 순회하며 원소 하나당 add 메소드 한 번만 호출
    - **상위 클래스의 메소드 동작을 다시 구현하는 이 방식은 어렵고, 시간도 더 들고, 자칫 오류를 내거나 성능을 떨어뜨릴 수 있음**
    - 상위 클래스가 private 필드를 써야하는 상황이라면 이 방식으로는 구현 불가
- 다음 릴리즈에서 상위 클래스에 새로운 메소드를 추가한다면 하위 클래스는 더욱 더 깨지기 쉬움
- 그렇다면 클래스를 확장하더라도 메소드를 재정의 하는 대신 새로운 메소드를 추가하면 괜찮을까?
    - 이 방식이 훨씬 안전한 것은 맞지만 위험이 전혀 없진 않음
    - 만약 다음 릴리즈에서 상위 클래스에 새 메소드가 추가됐는데, 하위 클래스에 추가했던 메소드와 시그니처가 같고 반환타입이 다르다면 컴파일조차 되지 않게 됨

**→ 기존 클래스를 확장하는 대신, 새로운 클래스를 만들고 private 필드로 기존 클래스의 인스턴스를 참조하게 하자 (컴포지션을 사용하자)**
 
<br/>
 
---
 
<br/>
 
### 컴포지션

- **기존 클래스를 확장하는 대신 새로운 클래스를 만들고 private 필드로 기존 클래스의 인스턴스를 참조하는 것**
    - 기존 클래스가 새로운 클래스의 구성요소로 쓰이는 설계
- **새 클래스의 인스턴스 메소드들은 기존 클래스의 대응하는 메소드를 호출해 그 결과를 반환함** 
→ 이러한 방식을 `전달(forwading)`이라고 하며, 새 클래스의 메소드들을 `전달 메소드(forwading method)`라 함
- **새로운 클래스는 기존 클래스의 내부 구현 방식의 영향에서 벗어나며, 기존 클래스에 새로운 메소드가 추가되더라도 전혀 영향받지 않음**
 
<br/>
 
**💡 InstrumentedHashSet을 컴포지션과 전달 방식으로 구현**

```java
// 래퍼클래스
public class InstrumentedSet<E> extends ForwardingSet<E> {
    private int addCount = 0;
    
    public InstrumentedSet(Set<E> s){
        super(s);
    }
    
    @Override public boolean add(E e){
        addCount++;
        return super.add(e);
    }
    
    @Override public boolean addAll(Collection<? extends E> c){
        addCount += c.size();
        return super.addAll(c);
    }
    
    public int getAddCount(){
        return addCount();
    }
}
```

```java
// 재사용할 수 있는 전달 클래스
public class ForwardingSet<E> implements Set<E> {
    private final Set<E> s;
    public ForwardingSet(Set<E> s) {this.s = s;}
    
    public void clear() {s.clear();}
    public boolean contains(Object o) {return s.contains(o)}
    ...
}
```

- InstrumentedSet은 HashSet의 모든 기능을 정의한 Set인터페이스를 활용해 설계되어 견고하고 유연함
    - Set 인터페이스를 구현했고, Set의 인스턴스를 인수로 받는 생성자를 하나 제공함
    - 임의의 Set에 계측 기능을 덧씌워 새로운 Set으로 만듦
- 상속 방식
    - 구체 클래스를 각각 따로 확장해야 하며, 지원하고 싶은 상위 클래스의 생성자 각각에 대응하는 생성자를 별도로 정의해줘야 함
- 이렇게 한번만 구현해두면 어떠한 Set 구현체라도 계측할 수 있으며, 기존 생성자들과도 함께 사용할 수 있음

    ```java
    Set<Instant> times = new InstrumentedSet<>(new TreeSet<>(cmp));
    Set<E> s = new InstrumentedSet<>(new HashSet<>(INIT_CAPACITY));
    ```
 
<br/>
 
### 래퍼 클래스

> 다른 Set인스턴스를 감싸고(wrap) 있다는 뜻에서 InstrumentedSet 같은 클래스를 `래퍼 클래스`라 하며, **다른 Set에 계측 기능을 덧씌운다는 뜻에서 `데코레이터 패턴(Decorator pattern)`이라고 한다.** 컴포지션과 전달의 조합은 넓은 의미로 `**위임(delegation)**` 이라고 부른다. 단, 엄밀히 따지면 **래퍼 객체가 내부 객체에 자기 자신의 참조로 넘기는 경우만 위임에 해당**한다.
 
<br/>
 
💡 래퍼 클래스는 단점이 거의 없지만, **콜백(callback) 프레임워크와는 어울리지 않는다.**

- 콜백 프레임워크에서는 자기 자신의 참조를 다른 객체에 넘겨서 다음 호출 때 사용하도록 함
- **내부 객체는 자신을 감싸고 있는 래퍼의 존재를 모르니 대신 자신의 참조를 넘기고, 콜백 때는 래퍼가 아닌 내부 객체를 호출하게 됨 → `SELF 문제`**
 
<br/>
 
---
 
<br/>
 
**💡 상속은 반드시 하위 클래스가 상위 클래스의 '진짜' 하위 타입인 상황에서만 쓰여야 한다.**

- 클래스 B가 클래스 A와 **is-a 관계**일 때만 클래스 A를 상속해야 함
- 위반 사례
    - Stack과 Vector
    - Properties와 HashTable
 
<br/>
 
**💡 컴포지션을 써야 할 상황에서 상속을 사용하는 건 내부 구현을 불필요하게 노출하는 것이다.**

- 그 결과로 API가 내부 구현으로 묶이고 그 클래스의 성능도 영원히 제한됨
- 클라이언트가 노출된 내부에 직접 접근할 수 있음
    - ex. Properties p
        - p.getProperty(key)와 p.get(key)의 결과가 다를 수 있음
        - 전자는 Properties의 메소드, 후자는 HashTable의 메소드
- 클라이언트에서 상위 클래스를 직접 수정하여 하위 클래스의 불변식을 해칠 수 있음
 
<br/>
 
**⚠ 상속을 사용하기 전에 자문해보자. 확장하려는 클래스의 API에 아무런 결함이 없는가? 결함이 있다면, 이 결함이 클래스의 API까지 전파돼도 괜찮은가?**

- 컴포지션으로는 이런 결함을 숨기는 새로운 API를 설계할 수 있지만, 상속은 상위 클래스의 API를 결함까지 그대로 승게함
 
<br/>
 
### 요약

> 상속은 강력하지만 캡슐화를 해친다는 문제가 있다. 상속은 상위 클래스와 하위 클래스가 순수한 is-a 관계일 때만 써야 한다. is-a 관계일 때도 안심할 수만은 없는 게, 하위 클래스의 패키지가 상위 클래스와 다르고, 상위 클래스가 확장을 고려해 설계되지 않았다면 여전히 문제가 될 수 있다. 상속의 취약점을 피하려면 상속 대신 컴포지션과 전달을 사용하자. 특히 래퍼 클래스로 구현할 적당한 인터페이스가 있다면 더욱 그렇다. 래퍼 클래스는 하위 클래스보다 견고하고 강력하다.

 
<br/>
 