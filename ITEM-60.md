# 아이템 60. 정확한 답이 필요하다면 float과 double은 피하라

float과 double 타입은 과학과 공학 계산용으로 설계되었다.

이진 부동소수점 연선에 쓰이며, 넓은 범위의 수를 빠르게 근사치로 계산하도록 세심하게 설계되었다.

**따라서 정확한 결과가 필요할 때는 사용하면 안된다.** 
 
<br/>
 
**💡 float과 double 타입은 특히 금융 관련 계산과는 맞지 않는다.**

0.1 혹은 10의 음의 거듭 제곱 수 등을 표현할 수 없기 때문이다.

```java
public static void main(String[] args) {
    double funds = 1.00;
    int itemsBought = 0;
    for (double price = 0.10; funds >= price; price += 0.10) {
        funds -= price;
        itemsBought++;
    }
    System.out.println(itemBought + "개 구입");
    System.out.println("잔돈(달러):" + funds);
}
```

실행해보면 사탕 3개를 구입한 후 잔돈이 0.3999999999999999 달러가 남는다.

**→ 금융 계산에는 BigDecimal, int 혹은 long을 사용해야 한다.**

```java
public static void main(String[] args) {
    final BigDecimal TEN_CENTS = new BigDecimal(".10");
    
    int itemsBought = 0;
    BigDecimal funds = new BigDecimal("1.00");
    for(BigDecimal price = TEN_CENTS;
        	funds.compareTo(price) >= 0;
        	price = price.add(TEN_CENTS)) {
        funds = funds.subtract(price);
        itemsBought++;
    }
    System.out.println(itemBought + "개 구입");
    System.out.println("잔돈(달러):" + funds);
}
```

- BigDecimal의 생성자 중 문자열을 받는 생성자를 사용함
    - 계산 시 부정확한 값이 사용되는 걸 막기 위한 조치
- 결과로 사탕 4개를 구입한 후 잔돈은 0달러가 남음
 
<br/>
 
**💡 BigDecimal은 기본 타입보다 쓰기가 훨씬 불편하고 훨씬 느리다.**

BigDecimal의 대안으로 **int 혹은 long 타입**을 쓸 수도 있다. 그럴 경우 다룰 수 있는 **값의 크기가 제한되고, 소수점을 직접 관리**해야 한다.

위의 예제같은 경우에는 모든 계산을 달러 대신 센트로 수행하면 이 문제가 해결된다.

```java
public static void main(String[] args) {
    int itemsBought = 0;
    int funds = 100;
    for (int price = 10; funds >= price; price +=10) {
        funds -= price;
        itemsBought++;
    }
    System.out.println(itemBought + "개 구입");
    System.out.println("잔돈(센트):" + funds);
}
```
 
<br/>
 
### 요약

> 정확한 답이 필요한 계산에는 float이나 double을 피하라. <br/>
> 소수점 추적은 시스템에 맡기고, 코딩 시의 불편함이나 성능 저하를 신경쓰지 않는다면 BigDecimal을 사용하라. <br/>
> 반면, 성능이 중요하고 소수점을 직접 추적할 수 있고 숫자가 너무 크지 않다면 int나 long을 사용하라. 숫자를 아홉 자리 십진수로 표현할 수 있다면 int를 사용하고, 열여덟 자리 십진수로 표현할 수 있다면 long을 사용하라.
>
 
<br/>
 