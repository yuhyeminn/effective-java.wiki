# 아이템 78. 공유 중인 가변 데이터는 동기화해 사용하라
 
<br/>
 
### 동기화

**💡 synchronized 키워드는 해당 메소드나 블록을 한번에 한 스레드씩 수행하도록 보장한다.**

<br/>
 
**💡 동기화의 주요 기능**

- 한 스레드가 변경중이라 상태가 일관되지 않을 때, 다른 스레드가 일관성이 깨진 상태를 보지 못하게 할 수 있음
- 동기화된 메소드나 블록에 들어간 스레드가 같은 lock의 보호하에 수행된 모든 이전 수정의 최종 결과를 보게 해줌

<br/>
 
**💡 동기화는 배타적 실행뿐 아니라 스레드 사이의 안정적인 통신에 꼭 필요하다.**

long과 double 이외의 변수를 읽고 쓰는 동작은 원자적이다. 여러 스레드가 같은 변수를 동기화 없이 수정하는 중이라도, 항상 어떤 스레드가 정상적으로 저장한 값을 온전히 읽어옴을 보장한다는 뜻이다.

Q. 성능을 높이려면 원자적 데이터를 읽고 쓸 때는 동기화하지 말아야할까?

- 자바 명세는 스레드가 필드를 읽을 때 항상 '수정이 완전히 반영된' 값을 얻는다고 보장함
- but, 한 스레드가 저장한 값이 다른 스레드에게 '보이는가'는 보장하지 않음
- A. 스레드의 안정적인 통신을 위해선 동기화가 꼭 필요함
    - 한 스레드가 만든 변화가 다른 스레드에게 언제 어떻게 보이는지를 규정한 자바의 메모리 모델 때문

<br/>
 
### **스레드를 멈추는 방법**

공유 중인 가변 데이터를 비록 원자적으로 읽고 쓸 수 있을지라도 동기화에 실패하면 처참한 결과로 이어질 수 있다. 다른 스레드를 멈추는 작업을 생각해보자.

<br/>
 
**💡 Thread.stop 메소드는 사용하지 말자**

안전하지 않아 오래전에 사용 자제 API로 지정되었다.

<br/>
 
**💡 첫 번째 스레드의 boolean 필드를 false로 초기화해놓고, 다른 스레드에서 이 스레드를 멈추고자할 때 true로 변경하면 된다.**

첫 번째 스레드가 자신의 boolean 필드를 폴링하면서 그 값이 true가 되면 멈춘다는 것을 이용한 방식이다.

<br/>
 
ex. 

잘못된 코드 - boolean 필드를 읽고 쓰는 작업은 원자적이라 이런 필드에 접근할 때 동기화를 제거하기도 함

```java
public class StopThread {
    private static boolean stopRequested;
    
    public static void main(String[] args) throws InterruptedExeption {
        Thread backgroundThread = new Thread(()=> {
            int i = 0;
            while (!stopRequested)
                i++;
        });
        backgroundThread.start();
        
        TimeUnit.SECONDS.sleep(1);
        stopRequested = true;
    }
}
```

→ stopRequested를 true로 설정하면 backgroundThread가 반복문을 빠져나올 것 처럼 보이지만, 실제로는 무한루프에 빠지게 된다.

**→ 동기화하지 않으면 메인 스레드가 수정한 값을 백그라운드 스레드가 언제 보게될지 보증할 수 없기 때문이다.**

<br/>
 
**🔨 stopRequested 필드를 동기화해 접근하여 문제 해결**

```java
public class StopThread {
    private static boolean stopRequested;
    
    private static synchronized void requestStop() {
        stopRequested = true;
    }
    
    private static synchronized boolean stopRequested() {
        return stopRequested;
    }
    
    public static void main(String[] args) throws InterruptedExeption {
        Thread backgroundThread = new Thread(()=> {
            int i = 0;
            while (!stopRequested())
                i++;
        });
        backgroundThread.start();
        
        TimeUnit.SECONDS.sleep(1);
        requestedStop();
    }
}
```

- 쓰기 메소드(requestStop)와 읽기 메소드(stopRequested) 모두를 동기화함
    - **쓰기와 읽기 모두가 동기화되지 않으면 동작을 보장하지 않음**

<br/>
 
### **volatitle 한정자**

**volatitle 한정자는 배타적 수행과는 상관없지만 항상 가장 최근에 기록된 값을 읽게 됨을 보장한다.**

반복문에서 매번 동기화하는 비용이 크진 않지만, 위의 코드에서 stopRequested 필드를 volatile으로 선언하면 동기화를 생략해도 된다.

```java
public class StopThread {
    private static volatitle boolean stopRequested;
    
    public static void main(String[] args) throws InterruptedExeption {
        Thread backgroundThread = new Thread(()=> {
            int i = 0;
            while (!stopRequested)
                i++;
        });
        backgroundThread.start();
        
        TimeUnit.SECONDS.sleep(1);
        requestedStop = true;
    }
}
```

<br/>
 
**💡 volatitle은 주의해서 사용해야 한다.**

```java
private static volatile int nextSerialNumber = 0;

public static int generateSerialNumber () {
    return nextSerialNumber++;
}
```

- 이 메소드는 매번 고유한 값을 반환할 의도로 만들어지며, 이 메소드의 상태는 nextSerialNumber라는 하나의 필드로 결정됨
    - 동기화 없이도 불변식을 보호할 수 있어보임
- but, 증가 연산자(++)로 인해 잘못된 결과를 계산해내 **안전 실패(safety failuere)**가 발생할 수 있음
    - ++ 연산자는 먼저 값을 읽고, 새로운 값을 저장하여 필드에 두번 접근함
    - 두 번째 스레드가 이 두 접근 사이를 비집고 들어와 값을 읽어간다면 첫 번째 스레드와 똑같은 값을 돌려받게 됨

→ generateSerialNumber 메소드에 synchronized 한정자를 붙이면 이 문제가 해결됨 (필드의 volatile 한정자는 지워야 함)

<br/>
 
### AtomicLong

> java.util.concurrent.atomic 패키지의 AtomicLong
> 

이 패키지에는 락 없이도(lock-free) 스레드 안전한 프로그래밍을 지원하는 클래스들이 담겨 있다.

volatile은 동기화의 두 효과 중 통신 쪽만 지원하지만 이 패키지는 원자성(배타적 실행)까지 지원한다. 성능 또한 동기화 버전보다 우수하다.

```java
private static final AtomicLong nextSerialNum = new AtomicLong();

public static long generateSerialNumber() {
    return nextSerialNum.getAndIncrement();
}
```

<br/>
 
### 결론 - 가변 데이터는 단일 스레드에서만 쓰도록 하자

위에서 언급했던 문제들을 피하는 가장 좋은 방법은 가변 데이터를 공유하지 않는 것이다.

이 정책을 받아들였다면 문서에도 남겨 유지보수 과정에서도 정책이 지켜지도록 하자.

<br/>
 
**💡 한 스레드가 데이터를 다 수정한 후 다른 스레드에 공유할 때는 해당 객체에서 공유하는 부분만 동기화해도 된다.**

그 객체를 다시 수정할 일이 생기기 전까지 다른 스레드들은 동기화 없이 자유롭게 값을 읽어갈 수 있다. 이런 객체를 **사실상 불변(effectively immutable)**이라고 하고, 다른 스레드에 이런 객체를 건네는 행위를 **안전 발행(safe publication)**이라 한다.

<br/>
 
### 요약

> 여러 스레드가 가변 데이터를 공유한다면 그 데이터를 읽고 쓰는 동작은 반드시 동기화해야 한다. 동기화하지 않으면 한 스레드가 수행한 변경을 다른 스레드가 보지 못할 수도 있다. 
공유되는 가변 데이터를 동기화하는 데 실패하면 응답 불가 상태에 빠지거나 안전 실패로 이어질 수 있다.
배타적 실행은 필요 없고 스레드끼리 통신만 필요하다면 vloatile 한정자만으로 동기화할 수 있다.
>

<br/>
 