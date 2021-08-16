# 아이템 20. 추상 클래스보다는 인터페이스를 우선하라
 
<br/>
 
## 다중 구현 메커니즘

자바가 제공하는 다중 구현 메커니즘은 `인터페이스`와 `추상 클래스`, 이렇게 두가지다.

자바 8부터는 인터페이스도 default method를 제공할 수 있게 되어, 이제는 두 메커니즘 모두 인스턴스 메소드를 구현 형태로 제공할 수 있다.
 
<br/>
 
### 인터페이스와 추상클래스의 차이점

가장 큰 차이는 추상 클래스가 정의한 타입을 구현하는 클래스는 반드시 추상 클래스의 하위 클래스가 되어야 한다는 점이다.

- 자바는 단일 상속만 지원 → 추상 클래스는 새로운 타입을 정의하는데 제약을 가짐
- 반면 **인터페이스가 선언한 메소드를 모두 정의하고 일반 규약을 잘 지킨 클래스라면, 어떤 클래스를 상속했든 같은 타입으로 취급됨**
 
<br/>
 
### 왜 인터페이스를 우선해야할까?

**💡 인터페이스는 기존 클래스에도 쉽게 새로운 인터페이스를 구현해 넣을 수 있다. (확장 용이)**

- 인터페이스가 요구하는 메소드를 추가하고, 클래스 선언에 `implements`만 추가하면 됨
- but, 기존 클래스 위에 새로운 추상 클래스를 끼워넣기는 어려움
    - 두 클래스가 같은 추상 클래스를 확장하길 원한다면, 해당 추상클래스가 두 클래스의 공통 조상이어야 함
 
<br/>
 
**💡 인터페이스는 믹스인(mixin) 정의에 안성맞춤이다.**

- mixin 이란?
    - 클래스가 구현할 수 있는 타입
    - mixin을 구현한 클래스에 원래의 '주된 타입' 외에도 특정 선택적 행위를 제공한다고 선언하는 효과를 줌 (주된 기능에 선택적 기능을 mixed in)
- ex. `Comparable` - 자신을 구현한 클래스의 인스턴스들끼리는 순서를 정할 수 있다고 선언하는 믹스인 인터페이스
- 추상클래스로는 믹스인을 정의할 수 없음
    - 기존 클래스에 덧씌울 수 없기 때문
 
<br/>
 
**💡 인터페이스로는 계층구조가 없는 타입 프레임워크를 만들 수 있다.**

타입을 계층적으로 정의하면 수많은 개념을 구조적으로 잘 표현할 수 있지만, 현실에는 계층을 엄격히 구분하기 어려운 개념도 있다.

ex. `Singer`와 `Songwriter`를 모두 구현해도 문제되지 않으며, 둘 다 확장하고 새로운 메소드까지 추가한 인터페이스까지 만들 수 있음

```java
public interface Singer {
    AudioClip sing(Song s);
}

public interface Songwriter {
    Song compose(int chartPosition);
}
```

```java
public interface SingerSongwriter extends Singer, Songwriter {
    AudioClip strum();
    void actSensitive();
}
```

→ 이와 같은 구조를 클래스로 만드려면 ?

- 가능한 조합 전부를 각가의 클래스로 정의한 고도비만 계층 구조가 만들어질 것
- 조합 폭발(combinatorial explosion) 현상 발생
    - 속성이 n개라면 지원해야 할 조합 수가 2^n개가 됨
- 공통 기능을 정의해놓은 타입이 없으니, 매개변수 타입만 다른 메소드들을 수없이 많이 가진 거대한 클래스를 낳을 수 있음
 
<br/>
 
💡 래퍼클래스 관용구와 함께 사용하면 인터페이스는 기능을 향상 시키는 안전하고 강력한 수단이 된다.

- 타입을 추상 클래스로 정의해두면 그 타입에 기능을 추가하는 방법은 상속 뿐임
- 상속해서 만든 클래스는 래퍼 클래스보다 활용도가 떨어지고 깨지기는 더 쉬움
 
<br/>
 
💡 인터페이스 메소드 중 구현 방법이 명백한 것이 있다면, 그 구현을 디폴트 메소드로 제공해 프로그래머들의 일감을 덜어줄 수 있다.

- ex. Collection 인터페이스에 추가된 디폴트 메소드 `removeIf`
- 디폴트 메소드를 제공할 때는 상속하려는 사람을 위한 설명을 `@implSpec` 자바독 태그를 붙여 문서화해야 함
- 디폴트 메소드에도 제약은 있음
    - equals와 hashCode를 디폴트 메소드로 제공해선 안됨
    - 인터페이스는 인스턴스 필드를 가질 수 없고, public이 아닌 정적 멤버도 가질 수 없음
 
<br/>
 
### 인터페이스와 추상 골격 구현(skeletal implementation) 클래스

인터페이스와 추상 골격 구현 클래스를 함께 제공하는 식으로, 인터페이스와 추상 클래스의 장점을 모두 취하는 방법도 있다.

- 인터페이스로는 타입을 정의하고, 디폴트 메소드 몇개도 함께 제공
- 골격 구현 클래스는 나머지 메소드들까지 구현함
- 인터페이스 이름이 Interface라면, 골격 구현 클래스의 이름은 AbstractInterface 로 지음
    - ex. Collection 프레임워크의 AbstractCollections, AbstractSet 등..

→ 단순히 골격 구현을 확장하는 것만으로 이 인터페이스를 구현하는 데 필요한 일이 대부분 완료됨

→ 이것이 바로 **템플릿 메소드 패턴**
 
<br/>
 
💡 ex. List 구현체를 반환하는 정적 팩토리 메소드로, AbstractList 골격 구현으로 활용됨

```java
public class IntArrays {
    static List<Integer> intArrayAsList(int[] a) {
        Objects.requireNonNull(a);

        // 다이아몬드 연산자를 이렇게 사용하는 건 자바 9부터 가능함
        // 더 낮은 버전을 사용한다면 <Integer>로 수정하자.
        return new AbstractList<>() {
            @Override public Integer get(int i) {
                return a[i];  // 오토박싱(아이템 6)
            }

            @Override public Integer set(int i, Integer val) {
                int oldVal = a[i];
                a[i] = val;     // 오토언박싱
                return oldVal;  // 오토박싱
            }

            @Override public int size() {
                return a.length;
            }
        };
    }
}
```

- int 배열을 받아 Integer 인스턴스의 리스트 형태로 보여주는 어댑터(Adapter)이기도 함
- int 값과 Integer 인스턴스 사이의 변환 때문에 성능은 그리 좋지 않음
 
<br/>
 
💡 골격 구현 클래스의 아름다움

- 추상 클래스처럼 구현을 도와주는 동시에, 추상 클래스로 타입을 정의할 때 따라오는 심각한 제약에서 자유로움
    - 구조상 골격 구현을 확장하지 못한다면 인터페이스를 직접 구현해야 함
- 골격 구현 클래스를 우회적으로 이용할 수 있음
    - 인터페이스를 구현한 클래스에서 해당 골격 구현을 확장한 private 내부 클래스를 정의하고, 각 메소드 호출을 내부 클래스의 인스턴스에 전달함

    **→ 시뮬레이트한 다중 상속(simulated multiple inheritance)**
 
<br/>
 
💡 골격 구현 작성법

1. 인터페이스를 잘 살펴 다른 메소드들의 구현에 사용되는 기반 메소드들을 선정한다.
    - 이 메소드들은 골격 구현에서 추상 메소드가 될 것
2. 기반 메소드들을 사용해 직접 구현할 수 있는 메소드를 모두 디폴트 메소드로 제공한다.
    - 인터페이스의 메소드가 전부 기반 메소드와 디폴트 메소드가 된다면 골격 구현 클래스를 별도로 만들 이유는 없음
3. 기반 메소드나 디폴트 메소드로 만들지 못한 메소드가 남아있다면, 이 인터페이스를 구현하는 골격 구현 클래스를 하나 만들어 남은 메소드들을 작성해 넣는다.
    - public이 아닌 필드와 메소드를 추가해도 됨
 
<br/>
 
ex. Map.Entry 인터페이스

- getKey와 getValue 는 확실한 기반 메소드. 선택적으로 setValue 포함
- Object 메소드들은 모두 골격 구현 클래스에 구현함

```java
public abstract class AbstractMapEntry<K,V>
        implements Map.Entry<K,V> {
    // 변경 가능한 엔트리는 이 메서드를 반드시 재정의해야 함
    @Override public V setValue(V value) {
        throw new UnsupportedOperationException();
    }
    
    // Map.Entry.equals의 일반 규약을 구현함
    @Override public boolean equals(Object o) {
        if (o == this)
            return true;
        if (!(o instanceof Map.Entry))
            return false;
        Map.Entry<?,?> e = (Map.Entry) o;
        return Objects.equals(e.getKey(),   getKey())
                && Objects.equals(e.getValue(), getValue());
    }

    // Map.Entry.hashCode의 일반 규약을 구현함
    @Override public int hashCode() {
        return Objects.hashCode(getKey())
                ^ Objects.hashCode(getValue());
    }

    @Override public String toString() {
        return getKey() + "=" + getValue();
    }
}
```

⚠ Map.Entry 인터페이스나 그 하위 인터페이스로는 이 골격 구현을 제공할 수 없다. 디폴트 메소드는 equals, hashCode, toString 같은 Object 메소드를 재정의 할 수 없기 때문
 
<br/>
 
💡 골격 구현은 기본적으로 상속해서 사용하는 걸 가정하므로, 아이템 19에서 이야기한 설계 및 문서화 지침을 모두 따라야 한다.
 
<br/>
 
💡 **단순 구현(simple implementation)**은 골격 구현의 작은 변종으로, `AbstractMap.SimpleEntry`가 좋은 예이다.

- 단순 구현도 골격 구현과 같이 상속을 위해 인터페이스를 구현한 것이지만, 추상 클래스가 아니란 점이 다름
 
<br/>
 
### 요약

> 일반적으로 다중 구현용 타입으로는 인터페이스가 가장 적합하다.
복잡한 인터페이스라면 구현하는 수고를 덜어주는 골격 구현을 함께 제공하는 방법을 꼭 고려해보자. 골격 구현은 '가능한 한' 인터페이스의 디폴트 메소드로 제공하여 그 인터페이스를 구현한 모든 곳에서 활용하도록 하는 것이 좋다. '가능한 한' 이라고 한 이유는, 인터페이스에 걸려있는 구현상의 제약 때문에 골격 구현을 추상 클래스로 제공하는 경우가 더 흔하기 때문이다.
 
<br/>
 