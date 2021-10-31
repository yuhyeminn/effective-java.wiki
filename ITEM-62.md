# 아이템 62. 다른 타입이 적절하다면 문자열 사용을 피하라
 
<br/>
 
### 문자열(String)을 쓰지 말아야 하는 경우
 
<br/>
 
**💡 문자열은 다른 값 타입을 대신하기에 적합하지 않다.**

- 입력받은 데이터가 진짜 문자열일 때만 사용하는 것이 좋음
    - 받은 데이터가 수치형이라면 int, float, BigInteger 등 적당한 수치 타입으로 변환해야 함
    - "true/false" 질문의 답이라면 적절한 열거 타입이나 boolean으로 변환해야 함
- 기본 타입이든 참조 타입이든 적절한 값 타입이 있다면 그것을 사용하고, 없다면 새로 작성할 것
 
<br/>
 
**💡 문자열은 열거 타입을 대신하기에 적합하지 않다.**
 
<br/>
 
**💡 문자열은 혼합 타입을 대신하기에 적합하지 않다.**

여러 요소가 혼합된 데이터를 하나의 문자열로 표현하는 것은 좋지 않다.

```java
String compoundKey = className + "#" + i.next();
```

- "#"이 두 요소 중 하나에서 쓰였다면 혼란스러운 결과를 초래함
- 문자열을 파싱해야 해서 느리고, 귀찮고, 오류 가능성도 커짐
- 적절한 equals, toString, compareTo 메소드를 제공할 수 없음
- 이 경우 차라리 전용 클래스를 만드는 게 나음 (private 정적 멤버 클래스)
 
<br/>
 
**💡 문자열은 권한을 표현하기에 적합하지 않다.**

ex. 스레드 지역변수 기능 설계 - 권한을 문자열로 표현한 경우 

- 자바 2 이전에는 각 스레드가 자신만의 변수를 갖게해주려면 직접 기능을 설계해야 했음
- 클라이언트가 제공한 문자열 키로 스레드별 지역 변수를 식별함

```java
public class ThreadLocal {
    private ThreadLocal() {} // 객체 생성 불가

    // 현 스레드의 값을 키로 구분해 저장함
    public static void set(String key, Object value);

    // 현 스레드의 값을 반환함
    public static Object get(String key);
}
```

**→ 이 방식은 스레드 구분용 문자열 키가 전역 이름공간에서 공유된다는 것이 문제가 된다.**

- 각 클라이언트가 고유한 키를 제공해야 하는데 같은 키를 쓴다면 같은 변수를 공유하게 됨
- 보안도 취약함
    - 악의적인 클라이언트가 다른 클라이언트의 값을 가져올 수도 있음
 
<br/>
 
🔨 문자열 대신 **위조할 수 없는 키**를 사용하면 해결됨

이 키를 **권한(capacity)**이라고도 함

```java
public class ThreadLocal {
    private ThreadLocal() {}

    public static class Key { // (권한)
        Key() { }
    }

    // 위조 불가한 고유 키를 생성함
    public static Key getKey() {
        return new Key();
    }

    public static void set(String key, Object value);
    public static Object get(String key);
}
```

문자열 기반 API의 문제를 모두 해결해주지만 좀 더 개선해보자.

- set과 get은 정적 메소드일 이유가 없으니 Key 클래스의 인스턴스 메소드로 바꿀 것
- Key는 더이상 스레드 지역변수를 구분하기 위한 키가 아니라 그 자체로 스레드 지역변수가 됨
- ThreadLocal은 별달리 하는 일이 없어지므로 Key의 이름을 ThreadLocal로 변경

```java
public final class ThreadLocal {
    public ThreadLocal();
    public void set(Object value);
    public Object get();
}
```

get으로 얻은 Obejct를 실제 타입으로 형변환해 써야 하기 때문에 타입 안전하지 않다.

→ ThreadLocal을 **매개변수화 타입으로 선언**하면 해결된다.

```java
// 매개변수화로 타입 안정성 확보
public final class ThreadLocal<T> {
    public ThreadLocal();
    public void set(T value);
    public T get();
}
```
 
<br/>
 
### 요약

> 더 적합한 데이터 타입이 있거나 새로 작성할 수 있다면 문자열을 사용하지 말자. 문자열은 잘못 사용하면 번거롭고, 덜 유연하고, 느리고, 오류 가능성도 크다. 문자열을 잘못 사용하는 흔한 예로는 기본 타입, 열거 타입, 혼합 타입이 있다.
>
 
<br/>
 