# 아이템 8. finalizer와 cleaner 사용을 피하라
 
<br/>
 
## finalizer와 cleaner

자바에서 제공하는 두 가지 객체 소멸자

#### `finalizer` : 예측할 수 없고, 상황에 따라 위험할 수 있어 일반적으로 불필요함

#### `cleaner` : finalizer보다 덜 위험하지만 여전히 예측할 수 없고, 느리고, 일반적으로 불필요함

- 자바9에선 finalizer를 사용 자제 API(deprecated API)로 지정하고 cleaner를 대안으로 소개함
- cleaner는 finalizer와 달리 public API에 나타나지 않음
 
<br/>
 
## 쓰지 말아야 하는 이유

### 1. 실행 시점을 보장하지 않는다

> finalizer와 cleaner가 실행되기까지 얼마나 걸릴지 알 수 없다.
즉, 제때 실행되어야 하는 작업은 절대 할 수 없다.

- ex. 파일 닫기를 finalizer나 cleaner에게 맡길 경우 → 중대한 오류 발생
    - 시스템이 동시에 열 수 있는 파일 개수에 한계가 있기 때문
    - 시스템이 finalizer나 cleaner 실행을 게을리해서 파일을 계속 열어둔다면, 새로운 파일을 열지 못해 프로그램이 실패 할 수 있음
- 얼마나 **신속히 수행할지는 GC의 알고리즘에 좌우** 되며, GC 구현마다 천차만별임
 
<br/>
 
### 2. 수행 여부를 보장하지 않는다

> 상태를 영구적으로 수정하는 작업에서는 절대 finalizer나 cleaner에 의존해서는 안된다.

- 접근할 수 없는 일부 객체에 딸린 종료 작업을 전혀 수행하지 못한 채 프로그램이 중단될 수 있음
- ex. 데이터베이스(공유자원)의 영구 lock 해제
    - 분산 시스템 전체가 서서히 멈추게 될 것
- `System.gc()` `System.runFinalization`  - 실행될 가능성을 높여줄 수 있지만 보장X
- `System.runFinalizresOnExit` `Runtime.runFinalizersOnExit` - 보장해주지만 심각한 결함 있음
 
<br/>
 
### 3. finalizer 동작 중 발생한 예외는 무시된다

- 처리할 작업이 남았더라도 그 순간 종료되기 때문에 해당 객체는 마무리가 덜 된 상태로 남을 수 있음
- 다른 스레드가 훼손된 객체를 사용하려 하면 어떻게 동작할지 예측할 수 없음
    - 보통은 스레드를 중단시키고 스택 추적 내역을 출력하지만, **finalizer는 경고조차 출력하지 않음**
    - cleaner는 그나마 자신의 스레드를 통제하기 때문에 이러한 문제가 발생하지 않음
 
<br/>
 
### 4. 심각한 성능 문제를 동반한다

- **가비지 컬렉터의 효율을 떨어뜨림**
    - 생성하고 파괴하는 과정이 `AutoCloseable` 보다 `finalizer` 가 50배나 느림
    - cleaner도 클래스의 모든 인스턴스를 수거하는 형태로 사용하면 성능은 finalizer와 비슷함
 
<br/>
 
### 5. 심각한 보안 문제를 일으킬 수 있다

> finalizer를 사용한 클래스는 finalizer 공격에 노출되어 심각한 보안 문제를 일으킬 수 있다.

- 생성자나 직렬화 과정에서 예외가 발생하면, 생성되다 만 객체에 하위 클래스의 finalizer가 수행될 수 있다
    - **이 finalizer는 정적 필드에 자신의 참조를 할당하여, GC가 수집하지 못하게 막을 수 있음**
    - 객체 생성을 막으려면 생성자에서 예외를 던지는 것만으로도 충분하지만, finalizer가 있다면 불가능
        - final클래스는 하위 클래스를 만들 수 없으니 안전함
        - final이 아닌 클래스를 **finalizer 공격으로부터 방어하려면, 아무 일도 하지 않는 finalize 메소드를 만들고 final로 선언할 것**
 
<br/>
 
## finalizer나 cleaner를 대신하는 방법

그저 **`AutoCloseable`을 구현** 해주고, 클라이언트에서 인스턴스를  다 쓰고나면 **`close 메소드`를 호출** 하면 된다. 일반적으로 예외가 발생해도 제대로 종료되도록 **`try-with-resources` 를 사용** 해야 한다.

구체적으로, 각 인스턴스는 자신이 닫혔는지를 추적하는 것이 좋다. 즉, close 메소드에서 이 객체는 더 이상 유효하지 않음을 필드에 기록하고, 다른 메소드는 이 필드를 검사해서 객체가 닫힌 후에 불렸다면 `IllegalStateException`을 던지는 것이다.

```java

```
 
<br/>
 
## finalizer와 cleaner의 쓰임새

1. 자원의 소유자가 close 메소드를 호출하지 않는 것에 대비한 안전망 역할
    - cleaner나 finalizer가 즉시 호출되리라는 보장은 없지만, 클라이언트가 하지 않은 자원 회수를 늦게라도 해주는 것이 나음
    - 자바 라이브러리의 일부 클래스는 안전망 역할의 finalizer를 제공함
        - `FileInputStream` `FileOutputStream` `ThreadPoolExecutor`
2. 네이티브 피어(native peer)와 연결된 객체의 경우
    - `네이티브 피어(native peer)` 란?
        - 일반 자바 객체가 네이티브 메소드를 통해 기능을 위임한 네이티브 객체
        - **자바 객체가 아니라 GC는 그 존재를 알지 못함**
    - GC가 자바 피어를 회수할 때, 네이티브 피어까지 회수하지 못하기 때문에 cleaner나 finalizer를 적절히 사용함
        - 단, 성능 저하를 감당할 수 없거나 네이티브 피어가 사용하는 자원을 즉시 회수해야 한다면 `close 메소드` 를 사용해야 함
 
<br/>
 
### Cleaner 사용 예제

Room 자원을 수거하기 전에, 반드시 청소(clean) 해야 한다고 가정

```java
// cleaner를 안전망으로 활용하는 AutoCloseable 클래스
public class Room implements AutoCloseable {
    // Cleaner는 JAVA9부터 지원되는 소멸자
    private static final Cleaner cleaner = Cleaner.create();

    // 청소가 필요한 자원. 절대 Room을 참조해선 안됨
    private static class State implements Runnable {
        int numJunkPiles; // Room 안의 쓰레기 수

        State(int numJunkPiles) {
            this.numJunkPiles = numJunkPiles;
        }

        // close 메소드나 cleaner가 호출
        @Override
        public void run(){
            System.out.println("방 청소");
            numJunkPiles = 0;
        }
    }

    // 방의 상태. Cleanalbe과 공유함
    private final State state;

    // Cleanable 객체. 수거 대상이 되면 방을 청소함
    private final Cleaner.Cleanable cleanable;

    public Room(int numJunkPiles){
        state = new State(numJunkPiles);
        cleanable = cleaner.register(this, state);
    }

    @Override
    public void close(){
        cleanble.close();
    }
}
```

- run 메소드가 호출되는 상황
    - Room의 close 메소드를 호출할 때
    - GC가 Room을 회수할 때 까지 클라이언트가 close를 호출하지 않는다면 cleaner가 run메소드를 호출해줄 것
- State 인스턴스는 절대 Room 인스턴스를 참조해서는 안됨
    - 순환참조가 생겨 GC가 Room 인스턴스를 회수 할 수 없음
    - 정적이 아닌 중첩클래스는 자동으로 바깥 객체 참조하기 때문에 정적 중첩 클래스로 구현
- 클라이언트 코드

    ```java
    // cleaner 안전망을 갖춘 자원을 제대로 활용하는 클라이언트
    public class Adult {
        public static void main(String[] args){
            // Room 생성을 try-with-resources 블록으로 감싸면 자동 청소는 전혀 필요하지 않음
            try (Room myRoom = new Room(7)){
                System.out.println("안녕~");
            }
        }
    }
    ```

    ```java
    // cleaner 안전망을 갖춘 자원을 제대로 활용하지 못하는 클라이언트
    public class Teenager {
        public static void main(String[] args) {
            new Room(99);
            System.out.println("Peace out");

            // 다음 코드를 추가하면 "방 청소" 출력할 수 있음
            System.gc();

        }
    }
    ```
 
<br/>
 
### 요약

cleaner(자바 8까지는 finalizer)는 안전망 역할이나 중요하지 않은 네이티브 자원 회수용으로만 사용하자. 물론 이런 경우라도 불확실성과 성능 저하에 주의해야 한다.