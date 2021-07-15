# [3] private 생성자나 열거 타입으로 싱글턴임을 보증하라

<br/>
 
## 싱글턴(Singleton)

- 인스턴스를 오직 하나만 생성할 수 있는 클래스
- 클래스를 싱글턴으로 만들면 이를 사용하는 클라이언트를 테스트하기 어려워질 수 있다
    - 타입을 인터페이스로 정의하고, 그 인터페이스를 구현해서 만든 싱글턴이 아니라면 싱글턴 인스턴스를 가짜(mock) 구현으로 대체할 수 없기 때문
- ex. 함수와 같은 무상태(stateless) 객체, 설계상 유일해야 하는 시스템 컴포넌트

<br/>
 
## 싱글턴 만드는 방식

공통적인 특징은 private constructor로 외부에서 클래스의 인스턴스를 생성할 수 없게 하고, 인스턴스 참조는 static member로 정의하여 어느 영역에서든 접근 가능하도록 한다는 점이다.

### 1) public static final 필드 방식

```java
public class Elvis {
    public static final Elvis INSTANCE = new Elvis();
    private Elvis() { } 
	
    public void leaveTheBuilding() {
        System.out.println("Whoa baby, I'm outta here!");
    }
}
```

- Elvis 클래스가 초기화 될 때 만들어진 인스턴스가 전체 시스템에서 하나뿐임이 보장된다
    - private 생성자 외에 public이나 protect 생성자가 없기 때문
- **But, 예외적으로 리플렉션 API인 `AccessibleObject.setAccessible`을 사용해 private 생성자를 호출 할 수 있다
    - 두번 째 객체가 생성되려 할 때 예외를 던지도록 생성자를 수정함으로써 방어 가능

    ```java
    ...
    private Elvis() { 
        if(Elvis != null) {
    	    throw new Exception();
        }	
    } 
    ...
    ```

- **장점**
    - 해당 클래스가 싱글턴임이 API에 명백히 드러난다
    - 간결하다

<br/>
 
### 2) 정적 팩터리 방식의 싱글턴

```java
public class Elvis {
    private static final Elvis INSTANCE = new Elvis();
    private Elvis() { }
    public static Elvis getInstance() {return INSTANCE; }
	
    public void leaveTheBuilding() { ... }
}
```

- `Elvis.getInstance()` 는 항상 같은 객체의 참조를 반환하므로 인스턴스가 하나뿐임을 보장한다
- 리플렉션을 통한 예외는 public static final 필드 방식과 똑같이 적용된다
- **장점**
    - API를 바꾸지 않고도 싱글턴이 아니게 변경할 수 있다
        - 유일한 인스턴스를 반환하던 메서드 `getInstance()`가 호출하는 스레드별로 다른 인스턴스를 넘겨주도록 할 수 있다
    - 정적 팩터리를 제네릭 싱글턴 팩터리로 만들 수 있다
    - 정적 팩터리의 메서드 참조를 공급자(supplier)로 사용할 수 있음
        - `Elvis::getInstance` 를 `Supplier<Elvis>` 로 사용

<br/>
 
### 3) 열거 타입 방식의 싱글턴 - 바람직한 방법

```java
public enum Elvis{
    INSTANCE;

    public void leavetheBuilding() {...}
}
```

- public 필드 방식과 비슷하지만 더 간결하고, 추가 노력 없이 직렬화 할 수 있다
- 아주 복잡한 직렬화 상황이나 리플렉션 공격에서도 제2의 인스턴스가 생기는 일을 막아준다
- 대부분 상황에서 **싱글턴을 만드는 가장 좋은 방법**이다
- 단, Enum 외의 클래스를 상속해야 한다면 이 방법은 사용할 수 없다

<br/>
 
## 싱글턴 클래스의 직렬화

싱글턴 클래스를 직렬화하려면 단순히 Serializable을 구현한다고 선언하는 것만으로는 부족하다. 모든 인스턴스 필드를 일시적(transient)이라고 선언하고, `readResolve` 메서드를 제공해야 한다. 그렇지 않으면 직렬화된 인스턴스를 역직렬화할 때마다 새로운 인스턴스가 생성된다.

```java
// 싱글턴임을 보장해주는 readResolve 메서드
private Object readResolve(){
    // '진짜' Elvis를 반환하고, 가짜 Elvis는 가비지 컬렉터에 맡긴다.
    return INSTANCE;
}
```

<br/>
 