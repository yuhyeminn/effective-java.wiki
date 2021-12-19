# 아이템 87. 커스텀 직렬화 형태를 고려해보라
 
<br/>
 
💡 **기본 직렬화 형태는 유연성, 성능, 정확성 측면에서 신중히 고민한 후 합당할 때만 사용해야 한다.** 

클래스가 Serializable을 구현하고 기본 직렬화 형태를 사용한다면 다음 릴리스 때 버리려 한 구현에 영원히 발이 묶일 수가 있다. (ex. BingInteger)
 
<br/>
 
💡 **이상적인 직렬화 형태라면 물리적인 모습과 독립된 논리적인 모습만을 표현해야 한다.**

기본 직렬화 형태는 그 객체를 루트로 하는 객체 그래프의 물리적 모습을 나름 효율적으로 인코딩하지만, 객체가 포함한 데이터들과 그 객체에서부터 시작해 접근할 수 있는 모든 객체를 담아내며, 심지어는 이 객체들이 연결된 위상까지 기술한다.
 
<br/>
 
💡 **객체의 물리적 표현과 논리적 내용이 같다면 기본 직렬화 형태라도 무방하다.**

ex. 기본 직렬화 형태에 적합한 클래스

```java
public class Name implements Serializable {
    /**
     * 성. null이 아니어야 함.
     * @serial
     */
    private final String lastName;
    
    /**
     * 이름. null이 아니어야 함.
     * @serial
     */
    private final String firstName;
    
    /**
     * 중간 이름. 중간 이름이 없다면 null.
     * @serial
     */
    private final String middleName;
    
    ...
}
```

- 성명은 논리적으로 이름, 성, 중간이름으로 구성되어있어 이 필드들은 논리적 구성요소를 정확히 반영함
- private 필드임에도 문서화 주석이 달려있음
    - 직렬화 형태에 포함되는 공개 API에 속하기 때문
    - private 필드의 설명을 API에서 포함하라고 자바독에 알려주는 역할은 `@serial` 태그가 함
- **기본 직렬화 형태가 적합하다고 결정했더라도 불변식 보장과 보안을 위해 readObject 메소드를 제공해야 할 때가 많음**
    - 위의 Name 클래스의 경우에는 readObject 메소드가 lastName과 firstName 필드가 null이 아님을 보장해야 함
 
<br/>
 
💡 **기본 직렬화 형태에 적합하지 않은 클래스**

ex. 문자열 리스트를 표현하는 클래스

```java
public final class StringList implements Serializable {
    private int size = 0;
    private Entry head = null;
    
    private static class Entry implements Serializable {
        String data;
        Entry next;
        Entry previous;
    }

    ...
}
```

- 논리적으로 이 클래스는 일련의 문자열을 표현함
- 물리적으로는 문자열들을 이중 연결 리스트로 연결함

→ 기본 직렬화 형태를 사용하면 각 노드의 양방향 연결 정보를 포함해 모든 Entry를 기록하게 된다.

→ ***객체의 물리적 표현과 논리적 표현의 차이가 클 때 기본 직렬화 형태를 사용하면 크게 네 가지 면에서 문제가 생긴다.***

1. **공개 API가 현재의 내부 표현 방식에 영구히 묶인다.**
    - 위의 private 인 Entry가 공개 API가 되어버리기 때문에, 다음 릴리스에서 내부 표현 방식을 바꾸더라도 StringList 클래스는 (연결 리스트를 더는 사용하지 않더라도) 연결 리스트로 표현된 입력도 처리할 수 있어야 함
2. **너무 많은 공간을 차지할 수 있다.**
    - 위의 예에선 엔트리와 연결 정보까지 기록하였는데, 이는 내부 구현에 해당하여 직렬화 형태에 포함할 가치가 없음
    - 따라서 직렬화 형태가 너무 커져서 디스크에 저장하거나 네트워크로 전송하는 속도가 느려짐
3. **시간이 너무 많이 걸릴 수 있다.**
    - 직렬화 로직은 객체 그래프의 위상에 관한 정보가 없으니 그래프를 직접 순회해볼 수 밖에 없음
4. **스택 오버플로를 일으킬 수 있다.**
    - 기본 직렬화 과정은 객체 그래프를 재귀 순회하는데, 이 작업은 중간 크기의 객체 그래프에서도 스택 오버플로를 일으킬 수 있음
    
 
<br/>
 
🔨 **StringList를 위한 합리적인 직렬화 형태 - 커스텀 직렬화 형태**

단순히 리스트가 포함한 문자열의 개수를 적은 다음, 그 뒤로 문자열들을 나열하는 수준이면 될 것이다. 물리적인 상세 표현은 배제하고 논리적인 구성만 담는 것이다.

- writeObject와 readObject가 직렬화 형태를 처리함
- transient 한정자
    - 해당 인스턴스 필드가 기본 직렬화 형태에 포함되지 않는다는 표시

```java
public final class StringList implements Serializable {
    private transient int size = 0;
    private transient Entry head = null;
    
    // 직렬화되지 않음
    private static class Entry {
        String data;
        Entry next;
        Entry previous;
    }
    
    // 지정한 문자열을 이 리스트에 추가함
    public final void add(String s) {...}
    
    /**
     * 이 {@code StringList} 인스턴스를 직렬화한다.
     *
     * @serialData 이 리스트의 크기(포함된 문자열의 개수)를 기록한 후
     * ({@code int}), 이어서 모든 원소를(각각은 {@code String})
     * 순서대로 기록한다.
     */
    private void writeObject(ObjectOutputStream s) throws IOException{
        s.defaultWriteObject();
        s.writeInt(size);
        
        // 모든 원소를 올바른 순서로 기록함
        for (Entry e = head; e != null; e = e.next)
            s.writeObject(e.data);
    }
    
    private void readObject(ObjectInputStream s) 
        throws IOException, ClassNotFoundException {
        s.defaultReadObject();
        int numElements = s.readInt();
        
        // 모든 원소를 읽어 이 리스트에 삽입
        for(int i = 0; i < numElements; i++)
            add((String) s.readObject());
    }
    
    ...
}
```

- 필드가 모두 transient여도 writeObject와 readObject는 defaultWriteObject와 defaultReadObject를 호출함
    - 직렬화 명세는 무조건 이 작업을 하라고 요구함
    - 향후 릴리스에서 transient가 아닌 인스턴스 필드가 추가되더라도 상호 호환되기 때문
- 원래 버전의 절반 정도의 공간을 차지하며, 두 배 정도 빠르게 수행됨
- 스택 오버플로가 전혀 발생하지 않음
- 원래 버전이 유연성과 성능이 떨어졌지만, 역직렬화 시 원래 객체를 분변식까지 포함해 제대로 복원한다는 점에서 정확하다고 할 수 있음
    - but, 불변식이 세부 구현에 따라 달라지는 객체에서는 이 정확성마저 깨질 수 있음
    - 예를들어 해시테이블의 해시코드 계산 방식은 구현 혹은 계산할 때마다 달라질 수 있는데, 기본 직렬화를 사용하면 심각한 버그로 이어질 수 있음(불변식 훼손)
 
<br/>
 
💡 **기본 직렬화를 수용하든 하지 않든 defaultWriteObject 메소드를 호출하면 transient로 선언하지 않은 모든 인스턴스 필드가 직렬화된다.**

- transient로 선언해도 되는 인스턴스 필드에는 모두 transient 한정자를 붙여야 함
    - 캐시된 해시 값처럼 다른 필드에서 유도되는 필드
    - JVM을 실행할 때마다 값이 달라지는 필드 (long 필드)
- 해당 객체의 논리적 상태와 무관한 필드라고 확신할 때만 transient 한정자를 생략해야 함
    - 커스텀 직렬화 형태를 사용한다면 대부분의 인스턴스 필드를 transient로 선언해야 함
 
<br/>
 
💡 **기본 직렬화를 사용한다면 transient 필드들은 역직렬화될 때 기본값으로 초기화된다.**

기본값을 그대로 사용해선 안된다면 readObject 메소드에서 defaultReadObject를 호출한 다음, 원하는 값으로 복원하자.
 
<br/>
 
💡 **기본 직렬화 사용 여부와 상관없이 객체의 전체 상태를 읽는 메소드에 적용해야 하는 동기화 메커니즘을 직렬화에도 적용해야 한다.**

예컨대 모든 메소드를 synchronized로 선언하여 스레드 안전하게 만든 객체에 기본 직렬화를 사용하려면 writeObject도 synchronized로 선언해야 한다.

```java
private synchronized void writeObject(ObjectOutputStream s) 
        throws IOException {
    s.defaultWriteObject();
}
```

- writeObject 메소드 안에서 동기화하고 싶다면 클래스의 다른 부분에서 사용하는 락 순서를 똑같이 따라야 함
    - 그렇지 않으면 자원 순서 교착 상태(resource-ordering deadlock)에 빠질 수 있음

💡 **어떤 직렬화 형태를 택하든 직렬화 가능 클래스 모두에 serialVersionUID를 명시적으로 부여하자.**

- serialVersionUID가 일으키는 잠재적인 호환성 문제가 사라짐
- 성능도 조금 빨라짐
    - serialVersionUID를 명시하지 않으면 런타임에 이 값을 생성하느라 복잡한 연산을 수행하기 때문

```java
private static final long serialVersionUID = <무작위로 고른 long 값>;
```

- 클래스 일련번호를 생성해주는 serialver 유틸리티를 사용해도 됨
- serialVersionUID가 꼭 고유할 필요는 없음
- ‘serialVersionUID가 없는 기존 클래스’를 ‘구버전으로 직렬화된 인스턴스’와 호환성을 유지한 채 수정하고 싶다면?
    - 구버전에서 사용한 자동 생성된 값을 그대로 사용해야
    - 구버전 클래스를 serialver 유틸리티에 입력으로 주어 실행하면 얻을 수 있음
- 기본 버전 클래스와의 호환성을 끊고 싶다면?
    - 단순히 serialVersionUID의 값을 바꿔주면 됨
    

→ 구버전으로 직렬화된 인스턴스들과의 호환성을 끊으려는 경우를 제외하고는 serialVersionUID를 절대 수정하지 말자.
 
<br/>
 
### 요약

> 클래스를 직렬화하기로 했다면 어떤 직렬화 형태를 사용할지 심사숙고해야 한다. 
자바의 기본 직렬화 형태는 객체를 직렬화한 결과가 해당 객체의 논리적 표현에 부합할 때만 사용하고, 그렇지 않으면 객체를 적절히 설명하는 커스텀 직렬화 형태를 고안하라.
직렬화 형태도 공개 메소드를 설계할 때에 준하는 시간을 들여 설계해야 한다. 한번 공개된 메소드는 향후 릴리스에서 제거할 수 없듯이, 직렬화 형태에 포함된 필드도 마음대로 제거할 수 없다. 직렬화 호환성을 유지하기 위해 영원히 지원해야 하는 것이다. 잘못된 직렬화 형태를 선택하면 해당 클래스의 복잡한 성능에 영구히 부정적인 영향을 남긴다.
>
 
<br/>
 