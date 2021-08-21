# 아이템 7. 다 쓴 객체 참조를 해제하라
 
<br/>
 
## GC의 메모리 누수

JVM이 다 쓴 객체를 회수해 간다고 해서 메모리 관리에 더 이상 신경 쓰지 않아도 된다고 오해하지 말것 !

#### 메모리 누수 예시

```java
// 간단히 구현한 스택
public class Stack {
    private Object[] elements;
    private int size = 0;
    private static final int DEFAULT_INITIAL_CAPACITY = 16;

    public Stack() {
        elements = new Object[DEFAULT_INITIAL_CAPACITY];
    }

    public void push(Object e) {
        ensureCapacity();
        elements[size++] = e;
    }
		
    // 메모리 누수 발생
    public Object pop() {
        if (size == 0)
            throw new EmptyStackException();
        return elements[--size];
    }

    /**
     * 원소를 위한 공간을 적어도 하나 이상 확보한다.
     * 배열 크기를 늘려야 할 때마다 대략 두 배씩 늘린다.
     */
    private void ensureCapacity() {
        if (elements.length == size)
            elements = Arrays.copyOf(elements, 2 * size + 1);
    }
}
```

- 스택이 커졌다가 줄어들었을 때, 스택에서 꺼내진 객체들을 더이상 사용하지 않아도 GC가 회수하지 않음
    - 스택이 그 객체들의 **다 쓴 참조(obsolete reference)** 를 여전히 가지고 있기 때문
- GC 활동과 메모리 사용량이 늘어나면서 결국 성능이 저하됨
    - 심한 경우 `디스크 페이징` 이나 `OutOfMemoryError`를 일으킴
- GC 언어에서는 메모리 누수를 찾기가 까다로움
    - 객체 참조 하나를 살려두면 가비지 컬렉터는 해당 객체와 그 객체가 참조하는 모든 객체를 회수하지 못함
 
<br/>
 
### 해결방법 : 객체 참조 null 처리(참조 해제)

해당 참조를 다 썼을 때 null 처리(참조 해제)하면 해결 가능

```java
// 참조 해제 처리한 pop 메소드
public Object pop() {
    if (size == 0)
          throw new EmptyStackException();
    Object result = elements[--size];
    elements[size] = null; // 다 쓴 참조 해제
    return result;
}
```

- null 처리한 참조를 사용하려 하면 `NullPointException`을 던지며 종료되기에 오류를 조기에 발견할 수 있다는 장점이 있음
- But, 객체 참조를 null 처리하는 일은 예외적인 경우여야 함
    - 객체를 쓰자마자 다 일일히 null 처리하려고 하다보면 프로그램을 필요 이상으로 지저분하게 만듦
- 다 쓴 참조를 해제하는 가장 좋은 방법은 ?
    - **참조를 담은 변수를 유효 범위(scope) 밖으로 밀어내는 것**

        → 변수의 범위를 최소가 되게 정의 [아이템 57]
 
<br/>
 
## 메모리 누수 취약 케이스

### Stack 클래스

- 스택이 자기 메모리를 직접 관리하기 때문에 메모리 누수에 취약함
    - 활성 영역과 비활성 영역으로 나뉘어 원소들을 관리함
    - But, GC 관점에서는 모두 똑같은 유효객체

#### 해결 방안

- **비활성 영역이 되는 순간 null 처리**해서 해당 객체를 더는 쓰지 않을 것임을 GC에 알려야 함

⚠ **자기 메모리를 직접 관리하는 클래스라면 프로그래머는 항시 메모리 누수에 주의 할 것 !**
 
<br/>
 
### 캐시

- 객체 참조를 캐시에 넣고 다 쓴 뒤로도 한참을 그냥 놔두는 경우가 있음

#### 해결방안

- 캐시 외부에서 key를 참조하는 동안만 엔트리가 살아있는 캐시가 필요한 경우 `WeakHashMap` 을 사용해 캐시를 만들 것
    - 다 쓴 엔트리는 즉시 자동으로 제거됨
- 보통 캐시 엔트리의 유효기간을 정확히 정의하기 어렵기 때문에, 시간이 지남에 따라 엔트리의 가치를 떨어뜨리는 방식을 사용함

    → 쓰지 않는 엔트리를 청소해줘야 함

    - `ScheduledThreadPoolExecutor` 같은 백그라운드 스레드 활용
    - 캐시에 새 엔트리를 추가할 때 부수 작업으로 수행
        - ex. `LinkedHashMap` - `removeEldestEntry` 메소드 써서 처리함
- 더 복잡한 캐시를 만들고 싶다면 `java.lang.ref` 패키지 직접 활용
 
<br/>
 
### 리스너(listener) 혹은 콜백(callback)

- 클라이언트가 콜백을 등록만 하고 명확히 해지하지 않으면 계속 쌓임

#### 해결방안

- 콜백을 `약한 참조(weak reference)` 로 저장하면 GC가 즉시 수거함
    - ex. `WeakHashMap` 에 key로 저장
 
<br/>
 