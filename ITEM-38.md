# 아이템 38. 확장할 수 있는 열거 타입이 필요하면 인터페이스를 사용하라
 
<br/>
 
**💡 열거 타입은 확장할 수 없다.**

거의 모든 상황에서 열거 타입은 타입 안전 열거 패턴(typesafe enum pattern)보다 우수하다. 단, 타입 안전 열거 패턴은 확장할 수 있으나 열거 타입을 그럴 수 없다. 

- 대부분 상황에서 열거 타입을 확장하는 것은 좋지 않은 생각임
- 기반 타입과 확장된 타입들의 원소 모두를 순회할 방법도 마땅치 않음
- 확장성을 높이려면 고려할 요소가 늘어나 설계와 구현이 복잡해짐
 
<br/>
 
**💡 인터페이스를 이용해 확장 가능 열거 타입을 흉내낼 수 있다.**

확장할 수 있는 열거 타입이 어울리는 쓰임으로 연산 코드가 있다. 이따금 API가 제공하는 기본 연산 외에 사용자 확장 연산을 추가할 수 있도록 열어줘야 할 때가 있다.

- 연산 코드용 인터페이스를 정의하고 열거 타입이 이 인터페이스를 구현하게 하면 됨
    - 이때, 열거 타입이 그 인터페이스의 표준 구현체 역할을 함

```java
// 아이템의 34를 Operation 타입을 확장할 수 있게 만든 코드
public interface Operation {
    double apply(double x, double y);
}

public enum BasicOperation implements Operation {
   ... // 내부 코드는 동일함 (추상 메소드 제외 - 인터페이스가 역할을 대신함)
}
```

열거 타입인 BasicOperation은 확장할 수 없지만 인터페이스인 Operation은 확장할 수 있고, 이 인터페이스를 연산의 타입으로 사용하면 된다.
 
<br/>
 
ex. Operation 타입을 확장해 지수 연산과 나머지 연산을 추가해보자.

```java
public enum ExtendedOperation implements Operation {
    EXP("^"){
        public double apply(double x, double y) {
        	return Math.pow(x, y);
    	}
    },
    REMAINER("%") {
        public double apply(double x, double y) {
            return x % y;
        }
    };
    
    private final String symbol;
    ExtendedOperation(String symbol){
        this.symbol = symbol;
    }
    
    @Override public String toString() {
        return symbol;
    }
}
```

- 기존 연산을 쓰던 곳이면 어디든 쓸 수 있음
    - Operation 인터페이스를 사용하도록 작성되어 있기만 하면 됨
 
<br/>
 
💡 **개별 인스턴스 수준에서뿐 아니라 타입 수준에서도, 확장된 열거 타입을 넘겨 확장된 열거 타입의 원소 모두를 사용하게 할 수도 있다.**

ex. 

```java
public static void main(String[] args) {
    double x = Double.parseDouble(args[0]);
    double y = Double.parseDouble(args[1]);
    test(ExtendedOperation.class, x, y);
}

private static <T extends Enum<T> & Operation> void 
               test (Class<T> opEnumType, double x, double y) {
    for(Operation op : opEnumType.getEnumConstants())
        System.out.printf("%f %s %f = %f %n", x, op, y, op.apply(x, y));
}
```

- main 메소드는 test 메소드에 ExtendedOperation의 class 리터럴을 넘겨 확장된 연산들이 무엇인지 알려줌
    - class 리터럴은 한정적 타입 토큰 역할을 함
- opEnumType 매개변수의 선언은 Class 객체가 열거 타입인 동시에 Operation의 하위 타입이어야 한다는 뜻임
    - 열거 타입이어야 원소를 순회할 수 있고, Operation이어야 원소가 뜻하는 연산을 수행할 수 있기 때문
 
<br/>
 
ex. 

Class 객체 대신 한정적 와일드카드 타입인 Collection<? extends Operation>을 넘기는 방법

```java
public static void main(String[] args) {
    double x = Double.parseDouble(args[0]);
    double y = Double.parseDouble(args[1]);
    test(Arrays.asList(ExtendedOperation.values()), x, y);
}

private static void test(Collection<? extends Operation> opSet,
                             double x, double y) {
    for(Operation op : opSet)
        System.out.printf("%f %s %f = %f %n", x, op, y, op.apply(x, y));
}
```

- 덜 복잡하고 test 메소드가 더 유연해짐
- 여러 구현 타입의 연산을 조합해 호출할 수 있게 됨
    - but, 특정 연산에서는 EnumSet과 EnumMap을 사용하지 못함
 
<br/>
 
**💡 열거 타입끼리 구현을 상속할 수 없다.**

인터페이스를 이용해 확장 가능한 열거 타입을 흉내 내는 방식에는 열거 타입끼리 구현을 상속할 수 없다는 사소한 문제가 있다.

- 아무 상태에 의존하지 않는 경우
    - 디폴트 구현을 이용해 인터페이스에 추가하는 방법으로 해결
- Operation 예제
    - 연산 기호를 저장하고 찾는 로직이 BasicOperation과 ExtendedOperation 모두에 들어가야만 함
    - 공유하는 기능이 많다면 그 부분을 별도의 도우미 클래스나 정적 도우미 메소드로 분리하는 방식으로 코드 중복을 없앨 수 있음
 
<br/>
 
**💡 java.nio.file.LinkOption 열거 타입은 CopyOption과 OpenOption 인터페이스를 구현했다.**
 
<br/>
 
### 요약

> 열거 타입 자체는 확장할 수 없지만, 인터페이스와 그 인터페이스를 구현하는 기본 열거 타입을 함께 사용해 같은 효과를 낼 수 있다. 
이렇게 하면 클라이언트는 이 인터페이스를 구현해 자신만의 열거 타입을 만들 수 있다. 그리고 API가 기본 열거 타입을 직접 명시하지 않고 인터페이스 기반으로 작성되었다면 기본 열거 타입의 인스턴스가 쓰이는 모든 곳을 새로 확장한 열거 타입의 인스턴스로 대체해 사용할 수 있다.
 
<br/>
 