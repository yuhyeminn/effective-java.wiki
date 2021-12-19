# 아이템 88. readObject 메서드는 방어적으로 작성하라
 
<br/>
 

💡 [아이템50의 Period클래스](https://github.com/yuhyeminn/effective-java/wiki/ITEM-50) 를 직렬화하기로 결정했다고 해보자.

Period 객체의 물리적 표현이 논리적 표현과 부합하므로 기본 직렬화 형태를 사용해도 나쁘지 않다.

→ but, 단순히 Serializable을 구현하는 것으로 끝낸다면 이 클래스의 주요한 불변식을 더는 보장하지 못하게 된다.

- readObject 메소드가 실질적으로 또 다른 public 생성자이기 때문에 주의를 기울여야 함
    - 보통의 생성자처럼 readObject 메소드에서도 인수가 유효한지 검사해야 함
    - 필요하다면 매개변수를 방어적으로 복사해야 함
- readObject는 매개변수로 바이트 스트림을 받는 생성자라고 할 수 있음
    - 보통의 경우 바이트 스트림은 정상적으로 생성된 인스턴스를 직렬화해 만들어짐
    - but, 불변식을 깨뜨릴 의도로 임의 생성한 바이트 스트림을 건네면 정상적인 생성자로는 만들어낼 수 없는 객체를 생성해낼 수도 있음
- 단순히 implements Serializable만 추가해줬다면?
    - 종료시각이 시작시각보다 앞선 허용되지 않는 Period 인스턴스를 생성할 수 있음
 
<br/>
 
🔨 **Period의 readObject 메소드가 defaultReadObject를 호출한 다음, 역직렬화된 객체가 유효한 지 검사해야 한다.**

이 유효성 검사에 실패하면 InvalidObjectException을 던지게 하여 잘못된 역직렬화가 일어나는 것을 막을 수 있다.

```java
private void readObject(ObjectInputStream s) 
    throws IOException, ClassNotFoundException {
    s.defaultReadObject();
    
    // 불변식을 만족하는지 검사함
    if (start.compareTo(end) > 0)
        throw new InvalidObjectException(start + "가 " + end + "보다 늦다");
}
```

- 허용되지 않는 Period 인스턴스를 생성하는 일을 막을 수 있음

***→ 아직도 미묘한 문제 하나가 숨어있다 !***

정상 Period 인스턴스에서 시작된 바이트 스트림 끝에 private Date 필드로의 참조를 추가하면 가변 Period 인스턴스를 만들어 낼 수 있다.

- 공격자는 ObjectInputStream에서 Period 인스턴스를 읽은 후, 이 ‘악의적인 객체 참조’를 읽어 Period 객체의 내부 정보를 얻을 수 있게 됨

```java
// 가변 공격의 예
public class MutablePeriod {
    // Period 인스턴스
    public final Period period;
    
    // 시작 시각 필드 - 외부에서 접근할 수 없어야 함
    public final Date start;
    
    // 종료 시각 필드 - 외부에서 접근할 수 없어야 함
    public final Date end;
    
    public MutablePeriod() {
        try {
            ByteArrayOutputStream bod = new ByteArrayOutputStream();
            ObjectOutputStream out = new ObjectOutputStream(bos);
            
            // 유효한 Period 인스턴스를 직렬화 함
            out.writeObject(new Period(new Date(), new Date()));
            
            // 악의적인 '이전 객체 참조', 즉 내부 Date 필드로의 참조를 추가함
            byte[] ref = { 0x71, 0, 0x7e, 0, 5};  // 참조 #5
            bos.write(ref);  // 참조 #4
            ref[4] = 4;
            bos.write(ref);  // 종료(end) 필드
            
            // Period 역직렬화 후 Date 참조를 훔침
            ObjectInputStream in = new ObjectInputStream(
                new ByteArrayInputStream(bos.toByteArray()));
            period = (Period) in.readObject();
            start = (Date) in.readObject();
            end = (Date) in.readObject();
        } catch(IOException | ClassNotFoundException e) {
            throw new AssertionError(e);
        }
    }
}
```

다음 코드를 실행하면 이 공격이 실제로 이뤄지는 모습을 확인할 수 있다.

```java
public static void main(String[] args){
    MutablePeriod mp = new MutablePeriod();
    Period p = mp.period;
    Date pEnd = mp.end;
    
    // 시간을 되돌리자!
    pEnd.setYear(78);
    System.out.println(p);
    
    // 60년대로 회귀!
    pEnd.setYear(69);
    System.out.println(p);
}
```

- Period 인스턴스는 불변식을 유지한 채 생성됐지만, 의도적으로 내부의 값을 수정할 수 있음
    - 이 인스턴스를 획득한 공격자는 이 인스턴스가 불변이라고 가정하는 클래스에 넘겨 엄청난 보안 문제를 일으킬 수 있음

**→ 이 문제의 근원은 Period의 readObject 메소드가 방어적 복사를 충분히 하지 않은 데 있다.**
 
<br/>
 
🔨 **객체를 역직렬화 할 때는 클라이언트가 소유하면 안되는 객체 참조를 갖는 필드를 모두 반드시 방어적으로 복사해야 한다**.

readObject 에서는 불변 클래스 안의 모든 private 가변 요소를 방어적으로 복사해야 한다.

```java
private void readObject(ObjectInputStream s) 
        throws IOException, ClassNotFoundException {
    s.defaultReadObject();
    
    // 가변 요소들을 방어적으로 복사
    start = new Date(start.getTime());
    end = new Date(end.getTime());
    
    // 불변식을 만족하는지 검사
    if (start.compareTo(end) > 0)
        throw new InvalidObjectException(start + "가 " + end + "보다 늦다.");
}
```

- 방어적 복사를 유효성 검사보다 앞서 수행하며, Date의 clone 메소드는 사용하지 않음
    - 두 조치 모두 Period 공격으로부터 보호하는데 필요함
- 이 readObject 메소드를 사용하려면 start와 end 필드에서 final 한정자를 제거해야 함
    - final 필드는 방어적 복사가 불가능하기 때문

 

---
 
<br/>
 
💡 **기본 readObject 메소드를 써도 좋을지를 판단하는 간단한 방법**

transient 필드를 제외한 모든 필드의 값을 매개변수로 받아 유효성 검사 없이 필드에 대입하는 public 생성자를 추가해도 괜찮은가? 

→ ‘아니오’라면 커스텀 readObject 메소드를 만들어 모든 유효성 검사와 방어적 복사를 수행해야 한다.

→ 직렬화 프록시 패턴을 사용하는 방법도 있다.
 
<br/>
 
💡 **final이 아닌 직렬화 가능 클래스라면 readObject와 생성자의 공통점이 하나 더 있다.**

마치 생성자처럼 **readObject 메소드도 재정의 가능 메소드를 호출해선 안된다.**

만약 이 규칙을 어겼는데 해당 메소드가 재정의된다면?

→ 하위 클래스가 완전히 역직렬화되기 전에, 하위 클래스에서 재정의된 메소드가 실행된다.
 
<br/>
 
### 요약

> readObject 메소드를 작성할 때는 언제나 public 생성자를 작성하는 자세로 임해야 한다. readObject는 어떤 바이트 스트림이 넘어오더라도 유효한 인스턴스를 만들어내야 한다. 바이트 스트림이 진짜 직렬화된 인스턴스라고 가정해서는 안된다. 
>
> [안전한 readObject 메소드를 작성하는 지침]
>
>1. private이어야 하는 객체 참조 필드는 각 필드가 가리키는 객체를 방어적으로 복사하라. 불변 클래스 내의 가변 요소가 여기 속한다.
>
>2. 모든 불변식을 검사하여 어긋나는 게 발견되면 InvalidObjectException을 던진다. 방어적 복사 다음에는 반드시 불변식 검사가 뒤따라야 한다.
>
>3. 역직렬화 후 객체 그래프 전체의 유효성을 검사해야 한다면 ObjectInputValidation 인터페이스를 사용하라.
>
>4. 직접적이든 간접적이든, 재정의할 수 있는 메소드는 호출하지 말자.
>
 
<br/>
 