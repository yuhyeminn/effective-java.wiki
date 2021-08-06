# 아이템 14. Comparable을 구현할지 고려하라
 
<br/>
 
## Comparable

Comparable을 구현했다는 것은 그 클래스의 인스턴스들에는 **자연적인 순서(natural order)**가 있음을 뜻한다. 그래서 Comparable을 구현한 객체들의 배열은 다음처럼 정렬할 수 있다.

```java
Arrays.sort(arr);
```

**검색, 극단값 계산, 자동 정렬되는 컬렉션 관리도 역시 쉽게 할 수 있다.** 사실상 자바 플랫폼 라이브러리의 모든 값 클래스와 열거 타입이 Comparable을 구현했다. **알파벳, 숫자, 연대 같이** **순서가 명확한 값 클래스를 작성한다면 반드시 Comparable 인터페이스를 구현하자.**
 
<br/>
 

## compareTo

Comparable의 유일무이한 메소드이며, equals와 거의 같지만 단순 동치성 비교에 더해 **순서까지 비교할 수 있으며 제네릭하다.**

```java
public interface Comparable<T> {
    int compareTo(T t);
}
```

- 모든 객체에 대해 전역 동치관계를 부여하는 equals와 달리, compareTo는 타입이 다른 객체를 신경 쓰지 않아도 됨
- compareTo 규약을 지키지 못하면 *비교를 활용하는 클래스*와 어울리지 못함
    - ex. 정렬된 컬렉션 `TreeSet` `TreeMap` , 검색과 정렬 알고리즘을 활용하는 유틸리티 클래스 `Collections` `Arrays`
 
<br/>
 

### compareTo 규약

> **compareTo 규약 (equals 규약과 비슷)**
>
> 이 객체와 주어진 객체의 순서를 비교한다. 이 객체가 주어진 객체보다 작으면 음의 정수를, 같으면 0을, 크면 양의 정수를 반환한다. 이 객체와 비교할 수 없는 타입의 객체가 주어지면 ClassCastException을 던진다. 
>
> 다음 설명에서 sgn(표현식) 표기는 수학에서 말하는 부호 함수(signum function)를 뜻하며, 표현식의 값이 음수, 0, 양수일 때 -1, 0, 1을 반환하도록 정의했다.
> - Comparable을 구현한 클래스는 모든 x, y에 대해 sgn(x.compareTo(y)) == -sgn(y.compareTo(x))여야 한다.
> - Comparable을 구현한 클래스는 추이성을 보장해야 한다. 즉, ( x.comparetTo(y) > 0 && y.compareTo(z) > 0) 이면 x.compareTo(z) > 0 이다.
> - Comparable을 구현한 클래스는 모든 z에 대해 x.compareTo(y) == 0 이면 sgn( x.compareTo(z) ) == sgn( y.compareTo(z) )다.
> - 이번 권고가 필수는 아니지만 꼭 지키는 게 좋다. (x.compareTo(y) == 0) == (x.equals(y))여야 한다. Comparable을 구현하고 이 권고를 지키지 않는 모든 클래스는 그 사실을 명시해야 한다. 다음과 같이 명시하면 적당할 것이다. <br/>
> **" 주의 : 이 클래스의 순서는 equals 메소드와 일관되지 않다. "**

<br/>

- compareTo 메소드로 수행하는 동치성 검사도 equals 규약과 똑같이 **반사성, 대칭성, 추이성**을 충족해야 함
- Comparable을 구현한 클래스를 확장해 값 컴포넌트를 추가하고 싶은 경우
    - 확장하는 대신 독립된 클래스를 만들고, 이 클래스에 원래 클래스의 인스턴스를 가리키는 필드를 둘 것
    - 그 다음 내부 인스턴스를 반환하는 '뷰' 메소드를 제공하면 됨
- 마지막 규약은 필수는 아니지만 꼭 지킬 것
    - **compareTo 메소드로 수행한 동치성 검사의 결과가 equals와 같아야 함**
    - 이를 잘 지키면 compareTo로 줄지은 순서와 equals의 결과가 일관됨
    - 지키지 않을 경우 동작은 하지만, 정렬된 컬렉션에 넣을 경우 해당 컬렉션이 구현한 인터페이스의 메소드와 엇박자를 내기때문에 주의할 것
    - ex. compareTo와 equals가 일관되지 않는 `BigDecimal` 클래스
        - hashSet은 equals로 비교, treeSet은 compareTo로 비교

        ```java
        Set<BigDecimal> hashSet = new HashSet<>();
        `
        hashSet.add(new BigDecimal("1.0"));
        hashSet.add(new BigDeciamal("1.00"));
        System.out.println(hashSet.size());   // 2

        Set<BigDecimal> treeSet = new TreeSet<>();
        treeSet.add(new BigDecimal("1.0"));
        treeSet.add(new BigDeciamal("1.00"));
        System.out.println(hashSet.size());   // 1
        ```
 
<br/>
 

### compareTo 작성 요령

compareTo 메소드 작성 요령은 equals와 비슷하다. 다음의 몇가지 차이점만 주의하면 된다.
 
<br/>
 

#### 💡 Comparable은 타입을 인수로 받는 제네릭 인터페이스이므로 compareTo 메소드의 인수 타입은 컴파일타임에 의해 정해진다.

- 입력 인수의 타입을 확인하거나 확인하거나 형변환할 필요가 없다는 뜻
- 인수의 타입이 잘못됐다면 컴파일 자체가 되지 않음
- null을 인수로 넣어 호출하면 `NullPointerException` 을 던져야 함
 
<br/>
 

#### 💡 compareTo 메소드는 각 필드가 동치인지를 비교하는 게 아니라 그 순서를 비교한다.

- 객체 참조 필드를 비교하려면 compareTo 메소드를 재귀적으로 호출함
- Comparable을 **구현하지 않은 필드나 표준이 아닌 순서로 비교해야 한다면 `Comparator` 를 대신 사용**
- ex. `CaseInsensitiveSring` 용 compareTo 메소드 (자바 제공 Comparator 사용)

    ```java
    public final class CaseInsensitiveString 
            implements Comparable<CaseInsensitiveString> {
        public int compareTo(CaseInsensitiveString cis){
            return String.CASE_INSENSITIVE_ORDER.compare(s, cis.s);
        }
        ...
    }
    ```
 
<br/>
 

#### 💡 자바 7부터는 **정수 기본 타입 필드의 compareTo 메소드에서 관계 연산자(<, >)를 사용하는 이전 방식보다 새로 추가된 정적 메소드인 compare를 이용하면 된다.**
 
<br/>
 

#### 💡 클래스에 핵심 필드가 여러 개라면 어느 것을 먼저 비교하느냐가 중요해진다.

- 가장 핵심적인 필드부터 비교해 나갈 것
- 비교 결과 똑같다면, 똑같지 않은 필드를 찾을 때까지 그 다음으로 중요한 필드를 비교해 나감
- ex. 아이템 10의 PhoneNumber 클래스용 compareTo 메소드

    ```java
    public int compareTo(PhoneNumber pn) {
        int result = Short.compare(areaCode, pn.areaCode);
        if (result == 0) {
            result = Short.compare(prefix, pn.prefix);
            if (result == 0){
               result = Short.compare(lineNum, pn.lineNum); 
            }
        }
        return result;
    }
    ```
 
<br/>
 

### Comparator의 비교자 생성 메소드

자바 8에서는 Comparator 인터페이스가 일련의 **비교자 생성 메소드(comparator construction method)**와 팀을 꾸려 메소드 연쇄 방식으로 비교자를 생성할 수 있게 되었다. 
 
<br/>
 

💡 비교자 생성 메소드를 활용한 Comparator 예제 (PhoneNumber클래스 compareTo)

```java
private static final Comparator<PhoneNumber> COMPARATOR =
    comparingInt((PhoneNumber pn) -> pn.areaCode)
    	.thenComparingInt(pn -> pn.prefix)
    	.thenComparingInt(pn -> pn.lineNum);

public int compareTo(PhoneNumber pn) {
    return COMPARATOR.compare(this, pn);
}
```

- 클래스를 초기화할 때 비교자 생성 메소드 2개를 이용해 비교자를 생성함
    1. `**comparingInt**`
        - **객체 참조를 int 타입 키에 매핑하는 키 추출 함수(key extractor function)를 인수로 받아, 그 키를 기준으로 순서를 정하는 비교자를 반환하는 정적 메소드**
        - 위의 예제코드에선 람다(lamda)를 인수로 받으며, 이 람다는 PhoneNumber에서 추출한 지역 코드를 기준으로 전화번호의 순서를 정하는 비교자를 반환함
        - 람다에서 인수 타입을 명시 → 원활히 컴파일 되도록 도움
    2. `**thenComparingInt**`
        - **int 키 추출자 함수를 입력받아 다시 비교자를 반환함**
            - 첫번째 비교자를 적용한 다음 새로 추출한 키로 추가 비교를 수행함
        - Comparator의 인스턴스 메소드
        - 원하는 만큼 연달아 호출할 수 있음
 
<br/>
 

### 타입별로 사용되는 비교자 생성 메소드

- 숫자용 기본 타입
    - long, double은  `comparingInt` `thenComparingInt` 의 변형 메소드 사용
    - short처럼 더 작은 정수 타입은 int용 버전을 사용
    - float은 double용 사용
- 객체 참조용
    - `comparing` 정적 메소드 다중 정의
        1. 키 추출자를 받아서 그 키의 자연적 순서 사용
        2. 키 추출자 하나와 추출된 키를 비교할 비교자까지 2개의 인수를 받음
    - `thenComparing` 인스턴스 메소드 다중정의
        1. 비교자 하나만 인수로 받아 그 비교자로 부차 순서를 정함
        2. 키 추출자를 인수로 받아 그 키의 자연적 순서로 보조 순서를 정함
        3. 키 추출자 하나와 추출된 키를 비교할 비교자까지 2개의 인수를 받음
 
<br/>
 

💡 **'값의 차'**를 기준으로 첫번째 값이 두 번째 값보다 작으면 음수를, 값이 같으면 0을, 크면 양수를 반환하는 compareTo나 compare 메소드

```java
static Comparator<Object> hashCodeOrder = new Comparator<>() {
    public int compare(Object o1, Object o2) {
        return o1.hashCode() - o2.hashCode();
    }
}
```

⚠ **이 방식은 사용하면 안됨**

- 정수 오버플로를 일으키거나, IEEE754 부동 소수점 계산 방식에 따른 오류를 발생시킬 수 있음

#### → 다음의 두 방식 중 하나를 사용하자 !

```java
// 정적 compare 메소드 활용한 비교자
static Comparator<Object> hashCodeOrder = new Comparator<>() {
    public int compare(Object o1, Object o2) {
        return Integer.compare(o1.hashCode(), o2.hashCode());
    }
}
```

```java
// 비교자 생성 메소드를 활용한 비교자
static Comparator<Object> hashCodeOrder = new Comparator.comparingInt(o -> o.hashCode());
```
 
<br/>
 

### 요약

> **순서를 고려해야 하는 값 클래스**를 작성한다면 꼭 Comparable 인터페이스를 구현하여, 그 인스턴스들을 쉽게 정렬하고, 검색하고, 비교 기능을 제공하는 **컬렉션과 어우러지도록** 해야 한다. **compareTo 메소드에서 필드의 값을 비교할 때 <와 > 연산자는 쓰지 말아야 한다.** 그 대신 박싱된 기본 타입 클래스가 제공하는 **정적 compare 메소드나 Comparator 인터페이스가 제공하는 비교자 생성 메소드를 사용**하자.

<br/>