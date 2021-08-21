# 아이템 29. 이왕이면 제네릭 타입으로 만들라
 
<br/>
 
### 일반 클래스 → 제네릭 클래스

[아이템7에서 다룬 스택 클래스](https://github.com/yuhyeminn/effective-java/wiki/ITEM-07#%EB%A9%94%EB%AA%A8%EB%A6%AC-%EB%88%84%EC%88%98-%EC%98%88%EC%8B%9C)를 제네릭 타입으로 만들어보자.

- 이 클래스를 제네릭으로 바꾼다고 해도 클라이언트에는 영향이 없다
    - 오히려 현재 코드는 스택에서 꺼낸 객체를 형변환할 때 런타임 오류가 날 위험이 있음
 
<br/>
 
**💡 가장 먼저 클래스 선언에 타입 매개변수를 추가한다.**

예제코드에선 스택이 담을 원소의 타입 하나만 추가하면 된다. 타입 이름으로는 보통 E를 사용한다.

그 다음 코드에 쓰인 Object를 적절한 타입 매개변수로 바꾸고 컴파일 해보자.

```java
public class Stack<E> {
    private **E**[] elements;
    private int size = 0;
    private static final int DEFAULT_INITIAL_CAPACITY = 16;

    public Stack() {
        elements = new Object[DEFAULT_INITIAL_CAPACITY];
    }

    public void push(**E** e) {
        ensureCapacity();
        elements[size++] = e;
    }

    public **E** pop() {
        if (size == 0)
            throw new EmptyStackException();
        **E** result = elements[--size];
        elements[size] = null; // 다 쓴 참조 해제
        return result;
    }
    ... // 나머지 코드는 그대로
}
```

다음과 같은 오류가 하나 발생하여 컴파일되지 않는다.

```java
Stack.java:8: generic array creation
    elements = new E[DEFAULT_INITIAL_CAPACITY];
               ^
```

***→ E와 같은 실체화 불가 타입으로는 배열을 만들 수 없다.***

배열을 사용하는 코드를 제네릭으로 만들려 할 때는 이 문제가 항상 발생한다.
 
<br/>
 
**🔨 해결책 ( 제네릭 배열 생성 오류 )**

1. **Object 배열을 생성한 다음 제네릭 배열로 형변환 (**제네릭 배열 생성을 금지하는 제약을 우회함**)**
    1. 오류 대신 경고를 내보냄. but, 타입 안전하지 않음

        ```java
        warning: [unchecked] unchecked cast
        found: Object[], required: E[]
                elements = (E[]) new Object[DEFAULT_INITIAL_CAPACITY];
                               ^
        ```

    2. 직접 이 **비검사 형변환이 안전한지 확인**해야 함
        - 배열 elements는 private필드에 저장되고, 클라이언트로 반환되거나 다른 메소드에 전달되는 일이 전혀 없음
        - push 메소드를 통해 배열에 저장되는 원소 타입은 항상 E

        _→ 이 비검사 형변환은 확실히 안전함_

    3. 안전함을 증명했다면 **범위를 최소로 좁혀 @SuppressWarnings 애너테이션으로 해당 경고를 숨김**
        - 생성자가 비검사 배열 생성만 하기 때문에 생성자 전체에 애너테이션을 달음
        - 애너테이션을 달면 깔끔히 컴파일되고, 명시적으로 형변환하지 않아도 ClassCastException 걱정 없이 사용할 수 있음

        ```java
        @SuppressWarnings("unchecked")
        public Stack() {
            elements = new Object[DEFAULT_INITIAL_CAPACITY];
        }
        ```

2. **elements 필드의 타입을 E[]에서 Object[]로 변경**
    1. 첫번째와 다른 오류가 발생함

        ```java
        incompatible types
        found: Object, required: E
            E result = elements[--size];
                                ^
        ```

    2. 배열이 반환한 원소를 E로 형변환
        - 오류 대신 **unchecked cast 경고가 뜸**
    3. 비검사 형변환이 안전한지 직접 증명
        - pop 메소드 전체보다는, 아이템 27의 조언을 따라 **비검사 형변환을 수행하는 할당문에서만 경고를 숨길 것**

        ```java
        public E pop(){
            if (size == 0) 
                throw new EmptyStackException();

            // push에서 E타입만 허용하므로 이 형변환은 안전함
            @SuppressWarnings("unchecked") E result = (E) elements[--size];
            
            elements[size] = null  // 다 쓴 참조 해제
            return result;
        }
        ```
 
<br/>
 
💡 

- 첫번째 방법은 가독성이 좋음
    - **배열의 타입을 E[]로 선언하여 오직 E타입 인스턴스만 받음을 확실히 어필**함
    - 코드도 더 짧음
    - 보통의 제네릭 클래스라면 이 배열을 자주 사용할 것
- **첫번째 방법은 형변환을 배열 생성시 단 한번만 해주면 되지만, 두번째 방법은 배열에서 원소를 읽을 때마다 해줘야 함**
    - 현업에서는 첫번째 방법을 더 선호함
    - but, 배열의 런타임 타입이 컴파일타임 타입과 달라 **힙 오염(heap pollution)**을 일으킴
 
<br/>
 
**💡 제네릭으로 만든 Stack 클래스 사용 예제**

```java
public static void main(String[] args) {
    Stack<String> stack = new Stack<>();
    for (String arg : args) 
        stack.push(arg);
    while(!stack.isEmpty())
        System.out.println(stack.pop().toUpperCase());
}
```

- Stack에서 꺼낸 원소에서 String의 toUpperCase 메소드를 호출할 때 명시적 형변환을 수행하지 않으며, 컴파일러에 의해 자동 생성된 이 형변환이 항상 성공함을 보장함
 
<br/>
 
**💡 아이템 28 ( 배열보다는 리스트를 우선하라) 과 모순되지 않는가?**

- 사실 제네릭 타입 안에서 리스트를 사용하는 게 항상 가능하지도, 꼭 더 좋은 것은 아님
- 자바가 리스트를 기본 타입으로 제공하지 않으므로 ArrayList같은 제네릭 타입도 결국 배열을 사용해 구현해야 함
- HashMap 같은 제네릭 타입은 성능을 높일 목적으로 배열을 사용함
 
<br/>
 
**💡 타입 매개변수에 제약을 두는 제네릭 타입**

- Stack 처럼 **대다수의 제네릭 타입은 타입 매개변수에 제약을 두지 않음**
- ex. java.util.concurrent.DelayQueue

    ```java
    class DelayQueue<E extends Delayed> implements BlockingQueue<E>
    ```

    - Delayed의 하위 타입만 받는다는 뜻
    - DelayQueue 원소에서 형변환 없이 Delayed 클래스의 메소드를 호출할 수 있음

        → 이러한 타입 매개변수 E를 `한정적 타입 매개변수(bounded type parameter)`라고 함

    - DelayQueue<Delayed>로도 사용할 수 있음
 
<br/>
 
### 요약

> 클라이언트에서 직접 형변환해야 하는 타입보다 제네릭 타입이 더 안전하고 쓰기 편하다. 그러니 새로운 타입을 설계할 때는 형변환 없이도 사용할 수 있도록 하라. 그렇게 하려면 제네릭 타입으로 만들어야 할 경우가 많다. <br/>
> 기존 타입 중 제네릭이었어야 하는 게 있다면 제네릭 타입으로 변경하자. 기존 클라이언트에는 아무 영향을 주지 않으면서, 새로운 사용자를 훨씬 편하게 해주는 길이다.
 
<br/>
 