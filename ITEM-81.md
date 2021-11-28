# 아이템 81. wait와 notify보다는 동시성 유틸리티를 애용하라
 
<br/>
 
wait와 notify는 올바르게 사용하기 아주 까다로우니 고수준 동시성 유틸리티를 사용하자.

<br/>
 
## java.util.concurrent

java.util.concurrent의 고수준 유틸리티는 세 범주로 나눌 수 있다. 바로 실행자 프레임워크, 동시성 컬렉션(concurrent collection), 동기화 장치(synchronizer)다.

<br/>
 
### 동시성 컬렉션

List, Queue, Map과 같은 표준 컬렉션 인터페이스에 동시성을 가미해 구현한 고성능 컬렉션이다. 높은 동시성에 도달하기 위해 동기화를 각자의 내부에서 수행한다.

→ 동시성 컬렉션에서 동시성을 무력화하는 건 불가능하며, 외부에서 락을 추가로 사용하면 오히려 속도가 느려진다.

<br/>
 
**💡 동시성 컬렉션에서는 여러 메소드를 원자적으로 묶어 호출하는 것이 불가능하다.**

그래서 여러 기본 동작을 하나의 원자적 동작으로 묶는 `상태 의존적 수정` 메소드들이 추가되었다. 이 메소드들은 자바 8에서 일반 컬렉션 인터페이스에도 디폴트 메소드로 추가되었다.

<br/>
 
ex. 

Map의 putIfAbsent(key, value)

- 주어진 키에 매핑된 값이 아직 없을 때만 새 값을 집어넣음
- 기존값이 있었다면 그 값을 반환하고, 없었다면 null을 반환함
- 이 메소드 덕에 스레드 안전한 정규화 맵을 쉽게 구현할 수 있음

```java
// ConcurrentMap으로 구현한 동시성 정규화 맵
private static final ConcurrentMap<String, String> map = new ConcurrentHashMap<>();

public static String intern(String s) {
    String previousValue = map.putIfAbsent(s, s);
    return previousValue == null ? s : previousValue;
}
```

ConcurrentHashMap은 get같은 검색 기능에 최적화되어있어 get을 먼저 호출하여 필요할 때만 putIfAbsent를 호출하면 더 빠르다.

```java
public static String intern(String s) {
    String result = map.get(s);
    if (result == null) {
        result = map.putIfAbsent(s, s);
        if ( result == null)
            result = s;
    }
    return result;
}
```

- ConcurrentHashMap은 동시성이 뛰어나며 속도도 매우 빠름
- **동기화한 컬렉션(`Collections.synchronizedMap`) 보다 동시성 컬렉션(`ConcurrentHashMap`)을 사용하는게 훨씬 좋음**

<br/>
 
**💡 컬렉션 인터페이스 중 일부는 작업이 성공적으로 완료될 때까지 기다리도록 확장되었다.**

ex. **Queue를 확장한 BlockingQueue**

- take는 큐의 첫 원소를 꺼내는데, 이 때 큐가 비었다면 새로운 원소가 추가될 때까지 기다림
- 이런 특성때문에 작업큐로 쓰기에 적합함
    - 작업큐는 하나 이상의 생산자 스레드가 작업을 큐에 추가하고, 하나 이상의 소비자 스레드가 큐에 있는 작업을 꺼내 처리하는 형태임
    - ThreadPoolExecutor를 포함한 대부분의 실행자 서비스 구현체에서 BlockingQueue를 사용함
    

<br/>
 
### 동기화 장치

동기화 장치는 스레드가 다른 스레드를 기다릴 수 있게 하여, 서로 작업을 조율할 수 있게 해준다.

가장 자주 쓰이는 동기화 장치는 `CountDownLatch` 와 `Semaphore` 이며, 가장 강력한 동기화 장치는 `Phaser` 다.

<br/>
 
**💡 CountDownLatch**

- 일회성 장벽으로, 하나 이상의 스레드가 또다른 하나 이상의 스레드 작업이 끝날 때까지 기다리게 함
- CountDownLatch의 유일한 생성자는 int값을 받으며, 이 값이 래치의 countDown 메소드를 몇 번 호출해야 대기중인 스레드를 깨우는지 결정함

ex.

예를 들어 어떤 동작들을 동시에 시작해 모두 완료하기까지의 시간을 재는 간단한 프레임워크를 구축해본다고하자.

- 메소드 하나로 구성되며, 이 메소드는 동작들을 실행할 실행자와 동작을 몇 개나 동시에 수행할 수 있는지를 뜻하는 동시성 수준(concurrency)을 매개변수로 받음
- 타이머 스레드가 시계를 시작하기 전에 모든 작업자 스레드는 동작을 수행할 준비를 마침
- 마지막 작업자 스레드가 준비를 마치면 타이머 스레드가 시작 방아쇠를 당겨 작업자 스레드들이 일을 시작하게 함
- 마지막 작업자 스레드가 동작을 마치자마자 타이머 스레드는 시계를 멈춤

위의 기능들을 wait과 notify만으로 구현하려면 아주 난해하고 지저분한 코드가 탄생하지만, CountDownLatch를 쓰면 직관적으로 구현할 수 있다.

```java
public static long time (Executor executor, int concurrency, Runnable action) throws InterruptedException {
    CountDownLatch ready = new CountDownLatch(concurrency);
    CountDownLatch start = new CountDownLatch(1);
    CountDownLatch done = new CountDownLatch(concurrency);
    
    for(int i=0; i < concurrency; i++) {
        executor.execute(() -> {
            // 타이머에게 준비를 마쳤음을 알린다.
            ready.countDown();
            try{
                //모든 작업자 스레드가 준비될 때까지 기다린다.
                start.wait();
                action.run();
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            } finally {
                // 타이머에게 작업을 마쳤음을 알린다.
                done.countDown();
            }
        });
    }
    
    ready.await(); // 모든 작업자가 준비될 때까지 기다린다.
    long startNanos = System.nanoTime();
    start.countDown(); // 작업자들을 깨운다.
    done.await(); // 모든 작업자가 일을 끝마치기를 기다린다.
    return System.nanoTime() - startNanos;
}
```

- time메소드에 넘겨진 실행자는 concurrency 매개변수로 지정한 동시성 수준만큼의 스레드를 생성할 수 있어야 함
    - 그렇지 못하면 이 메소드는 끝나지 않아 스레드 기아 교착상태(thread starvation deadlock)에 빠짐
- InterruptedException을 캐치한 작업자 스레드는 인터럽트를 되살리고 run 메소드에서 빠져나옴
    - 이렇게 해야 실행자가 인터럽트를 적절히 처리할 수 있음
- 시간 간격을 잴 때는 항상 System.currentTimeMillis가 아닌 System.nanoTime을 사용하자

<br/>
 
**💡 wait를 사용하는 표준 방식 (레거시 코드를 다뤄야 할 때 사용)** 

wait 메소드는 스레드가 어떤 조건이 충족되기를 기다리게 할 때 사용한다. 락 객체의 wait 메소드는 반드시 그 객체를 잠근 동기화 영역 안에서 호출해야 한다.

```java
synchronized (obj) {
    while (<조건이 충족되지 않았다>)
        obj.wait(); // 락을 놓고, 깨어나면 다시 잡음
    
    ... // 조건이 충족됐을 때의 동작을 수행
}
```

- wait 메소드를 사용할 때는 반드시 대기 반복문(wait loop) 관용구를 사용하라
    - 반복문 밖에서는 절대로 호출하지 말 것!
- 대기 전에 조건을 검사하여 조건이 이미 충족되었다면 wait를 건너뛰게 한 것은 응답 불가 상태를 예방하는 조치
    - 조건이 이미 충족되었는데 스레드가 notify 메소드를 먼저 호출한 후 대기 상태로 빠지면, 그 스레드를 다시 깨울 수 있다고 보장할 수 없음
- 대기 후에 조건을 검사하여 조건이 충족되지 않았다면 다시 대기하게 하는 것은 안전 실패를 막는 조치
    - 조건이 충족되지 않았는데 스레드가 동작을 이어가면 락이 보호하는 불변식을 깨뜨릴 위험이 있음

<br/>
 
**💡 조건이 만족되지 않아도 스레드가 깨어날 수 있는 상황**

- 스레드가 notify를 호출한 다음 대기 중이던 스레드가 깨어나는 사이에 다른 스레드가 락을 얻어 그 락이 보호하는 상태를 변경
- 조건이 만족되지 않았음에도 다른 스레드가 실수로 혹은 악의적으로 notify를 호출함.
    - 공개된 객체를 락으로 사용해 대기하는 클래스는 이런 위험에 노출됨
    - 외부에 노출된 객체의 동기화된 메소드 안에서 호출하는 wait는 모두 이문제에 영향을 받음
- 깨우는 스레드는 지나치게 관대해서, 대기 중인 스레드 중 일부만 조건이 충족되어도 notifyAll을 호출해 모든 스레드를 깨울 수 있음
- 대기 중인 스레드가 notify 없이도 깨어나는 경우가 드물게 있음 → 허위 각성(spurious wakeup)

<br/>
 
### notify vs notifyAll

**💡 일반적으로 notify 보다 notifyAll을 사용하는게 합리적이고 안전할 것이다.**

깨어나야 하는 모든 스레드가 깨어남을 보장하니 항상 정확한 결과를 얻을 것이다. 깨어난 스레드는 기다리던 조건이 충족되었는지 확인하여, 충족되지 않았다면 다시 대기할 것이다.

<br/>
 
**💡 모든 스레드가 같은 조건을 기다리고, 조건이 한 번 충족될 때마다 단 하나의 스레드만 혜택을 받을 수 있다면 notifyAll 대신 notify를 사용해 최적화 할 수 있다.**

<br/>
 
**💡 notify 대신 notifyAll을 사용해야 하는 이유**

외부로 공개된 객체에 대해 실수로 혹은 악의적으로 notify를 호출하는 상황에 대비하기 위해 wait를 반복문 안에서 호출했듯, notify 대신 notifyAll을 사용하면 관련 없는 스레드가 실수로 혹은 악의적으로 wait를 호출하는 공격으로부터 보호할 수 있다.

<br/>
 
### 요약

> wait와 notify를 직접 사용하는 것을 동시성 '어셈블리 언어'로 프로그래밍하는 것에 비유할 수 있다.
반면, java.util.concurrent는 고수준 언어에 비유할 수있다. 코드를 새로 작성한다면 wait와 notify를 쓸 이유가 거의 없다.
이들을 사용하는 레거시 코드를 유지보수해야 한다면, wait는 항상 표준 관용구에 따라 while문 안에서 호출하도록 하자. 일반적으로 notify보다는 notifyAll을 사용해야한다.
>

<br/>
 