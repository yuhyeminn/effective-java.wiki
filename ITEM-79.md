# 아이템 79. 과도한 동기화는 피하라
 
<br/>
 
과도한 동기화는 성능을 떨어뜨리고, 교착상태에 빠뜨리고, 심지어 예측할 수 없는 동작을 낳기도 한다.

<br/>
 
**💡 응답 불가와 안전 실패를 피하려면 동기화 메소드나 동기화 블록 안에서는 제어를 절대로 클라이언트에 양도하면 안된다.**

동기화된 영역 안에서는 재정의할 수 있는 메소드는 호출하면 안되며, 클라이언트가 넘겨준 함수 객체를 호출해서도 안된다. 

<br/>
 
ex. 

어떤 집합을 감싼 래퍼클래스

- 클라이언트는 집합에 원소가 추가되면 알림을 받을 수 있음
- 관찰자 패턴

```java
public class ObservableSet<E> extends ForwardingSet<E> {
    public ObservableSet(Set<E> set) { super(set); }
    
    private final List<SetObserver<E>> observers = new ArrayList<>();
    
    public void addObserver(SetObserver<E> observer) {
        synchronized(observers) {
            observers.add(observer);
        }
    }
    
    public boolean notifyElementAdded(E element) {
        synchronized(observers) {
            for(SetObserver<E> observer : observers)
                observer.added(this, element);
        }
    }
    
    @Override public boolean add(E element) {
		boolean added = super.add(element);
        if(added)
            notifyElementAdded(element);
        return added;
    }
    
    @Override public boolean addAll(Collection<? extends E> c) {
        boolean result = false;
        for (E element : c)
            result |= add(element); // notifyElementAdded를 호출한다.
        return result;
    }
}
```

관찰자들은 addObserver와 removeObserver메소드를 호출해 구독을 신청하거나 해지한다. 두 경우 모두 다음 콜백 인터페이스의 인스턴스를 메소드에 건넨다.

```java
// 이 인터페이스는 구조적으로 BiConsumer<ObservableSet<E>, E>와 같음
@FunctionalInterface public interface SetObserver<E> {
    void added(ObservableSet<E> set, E element);
}
```

<br/>
 
**💡 집합에 추가된 정숫값을 출력하다가, 그 값이 23이일 때 자기 자신을 제거하는 관찰자를 추가한다면?**

```java
public static void main(String[] args) {
    ObservableSet<Integer> set = new ObservableSet<>(new HashSet<>());
    
    set.addObserver(new SetObserver<>() {
        public void added(ObservableSet<Integer> s, Integer e) {
            System.out.println(e);
            if (e == 23)
                s.removeObserver(this);
        }
    });
    
    for (int i=0; i<100; i++)
        set.add(i);
}
```

- 23까지 출력한 다음 ConcurrentModificationException을 던짐
    - 관찰자의 added 메소드 호출이 일어난 시점이 notifyElementAdded가 관찰자들의 리스트를 순회하는 도중이기 때문
- 리스트에서 원소를 제거하려는데, 이 리스트를 순회하는 도중이기 때문에 허용되지 않은 동작임

<br/>
 
**💡 removeObserver를 직접 호출하지 않고 실행자 서비스(ExecutorService)를 사용해 다른 스레드에게 부탁하는 구독해지 관찰자를 추가한다면?**

```java
// 쓸데없이 백그라운드 스레드를 사용하는 관찰자
set.addObserver(new SetObserver<>() {
    public void added(ObservableSet<Integer> s, Integer e) {
        System.out.println(e);
        if (e == 23) {
            ExecutorService exec =
                Executors.newSingleThreadExecutor();
            try{
                exec.submit(() -> s.removeObserver(this)).get();
            } catch (ExecutionException | InterruptedException ex) {
                throw new AssertionError(ex);
            } finally {
                exec.shutdown();
            }
        }
    }
});
```

- 예외는 발생하지 않지만 교착 상태에 빠짐
    - 백그라운드 스레드가 s.removeObserver를 호출하면 관찰자를 잠그려 시도하지만 메인 스레드가 이미 락을 쥐고 있기 때문에 락을 얻을 수 없음
    - 동시에 메인 스레드는 백그라운드 스레드가 관찰자를 제거하기만을 기다리고 있음
- 실제 시스템에서도 동기화된 영역안에서 외계인 메소드를 호출하여 교착상태에 빠지는 사례가 자주 있음

<br/>
 
**💡 앞의 두 예와 같은 상황이지만 불변식이 임시로 깨진 경우라면?**

- 자바의 락은 재진입을 허용하므로 교착상태에 빠지지는 않는다.
- 예외를 발생시킨 첫번째 예라면 외계인 메소드를 호출하는 스레드는 락획득에 성공함
    - 락이 제 구실을 하지 못함
- 재진입 가능 락은 객체 지향 멀티스레드 프로그램을 쉽게 구현할 수 있도록 해주지만, 응답 불가(교착상태)가 될 상황을 안전 실패로 변모시킬 수 있음

<br/>
 
 **🔨 외계인 메소드 호출을 동기화 영역 밖으로 빼면 문제를 해결할 수 있다.**

- notifyEelementAdded 메소드에서 관찰자 리스트를 복사해서 사용하면 락 없이도 안전하게 순회 가능함
    
    ```java
    private void notifyElementAdded(E element) {
        List<SetObserver<E>> snapshot = null;
        synchronized(observers) {
            snapshot = new ArrayList<>(observers);
        }
        for (SetObserver<E> observer : snapshot)
            observer.added(this, element);
    }
    ```
    

<br/>
 
**🔨 더 나은 방법 - 동시성 컬렉션 라이브러리의 `CopyWriteArraylist`를 사용하자**

내부를 변경하는 작업은 항상 복사본을 만들어 수행하는 클래스다. 내부의 배열은 절대 수정되지 않으니 순회할 때 락이 없어 매우 빠르다.

수정할 일이 드물고 순회만 빈번히 일어나는 관찰자 리스트 용도로는 최적이다.

```java
// 명시적으로 동기화 한 곳이 사라짐
private final List<SetObserver<E>> observers = new CopyWriteArrayList<>();

public void addObserver(SetObserver<E> observer) {
    observers.add(observer);
}

public boolean removeObserver(SetObserver<E> observer) {
    return observers.remove(observer);
}

private void notifyElementAdded(E element) {
    for (SetObserver<E> observer : observers)
        observer.added(this, element);
}
```

<br/>
 
**💡 동기화 영역 바깥에서 호출되는 외계인 메소드를 `열린 호출(open call)`이라 한다.**

외계인 메소드는 얼마나 오래 실행될지 알 수 없는데, 동기화 영역 안에서 호출된다면 그동안 다른 스레드는 보호된 자원을 사용하지 못하고 대기해야만 한다. 

따라서 열린 호출은 실패 방지 효과 외에도 동시성 효율을 크게 개선해준다.

<br/>
 
**💡 동기화 영역에서는 가능한 한 일을 적게 하자.**

<br/>
 
---

<br/>
 
**💡 가변 클래스를 작성하려거든 다음 두 선택지 중 하나를 따르자.**

1. 동기화를 전혀 하지 말고, 그 클래스를 동시에 사용해야 하는 클래스가 외부에서 알아서 동기화하게 하자.
2. 동기화를 내부에서 수행해 스레드 안전한 클래스로 만들자.
    - 클라이언트가 외부에서 객체 전체에 락을 거는 것보다 동시성을 월등히 개선할 수 있을 때만 두번째 방법을 선택해야 함

<br/>
 
**💡 동시성을 높여줄 수 있는 기법**

클래스를 내부에서 동기화하기로 했다면 다음과 같은 기법들을 동원해 동시성을 높여줄 수 있다.

- 락 분할(lock splitting)
- 락 스트라이핑(lock striping)
- 비차단 동시성 제어(nonblocking concurrency control)

<br/>
 
**💡 여러 스레드가 호출할 가능성이 있는 메소드가 정적 필드를 수정한다면 그 필드를 사용하기 전에 반드시 동기화해야 한다.**

but, 클라이언트가 여러 스레드로 복제돼 구동되는 상황이라면 다른 클라이언트에서 이 메소드를 호출하는 걸 막을 수 없으니 외부에서 동기화 할 방법이 없다.

<br/>
 
### 요약

> 교착 상태와 데이터 훼손을 피하려면 동기화 영역 안에서 외계인 메소드를 절대 호출하지 말자. <br/>
> 동기화 영역 안에서의 작업은 최소한으로 줄이자. <br/>
> 가변 클래스를 설계할 때는 스스로 동기화해야 할지 고민하자. <br/>
> 합당한 이유가 있을 때만 내부에서 동기화하고, 동기화했는지 여부를 문서에 명확히 밝히자.
>

<br/>
 