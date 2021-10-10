# 아이템 49. 매개변수가 유효한지 검사하라
 
<br/>
 
**💡 메소드 몸체가 실행되기 전에 매개변수를 확인한다면 잘못된 값이 넘어왔을 때 즉각적이고 깔끔한 방식으로 예외를 던질 수 있다.**

매개변수 검사를 제대로 하지 못한다면 다음과 같은 몇 가지 문제가 생길 수 있다.

1. 메소드가 수행되는 중간에 모호한 예외를 던지며 실패할 수 있음
2. 메소드가 잘 수행되지만 잘못된 결과를 반환할 수 있음
3. 메소드는 문제 없이 수행됐지만, 어떤 객체를 이상한 상태로 만들어놓아서 미래의 알 수 없는 시점에 이 메소드와 관련없는 오류를 낼 수 있음

→ 매개변수 검사에 실패하면 원자성(failure atomicity)을 어기는 결과를 낳을 수 있다.

<br/>
 
**💡 public과 protected 메소드는 매개변수 값이 잘못됐을 때 던지는 예외를 문서화해야 한다.**

- `IllegalArgumentException`, `IndexOutOfBoundsException`, `NullPointerException`
- 매개변수의 제약을 문서화한다면 그 제약을 어겼을 때 발생하는 예외도 함께 기술해야 함
    - API 사용자가 제약을 지킬 가능성을 크게 높일 수 있음

```java
/**
 * (현재 값 mod m) 값을 반환한다.
 * 이 메소드는 항상 음이 아닌 BigInteger를 반환한다는 점에서 remainder 메소드와 다르다.
 * 
 * @param m 계수 (양수여야 한다.)
 * @return 현재 값 mod m
 * @throws AritmeticException m이 0보다 작거나 같으면 발생한다.
 */
public BigInteger mod(BigInteger m) {
    if (m.signum() <= 0)
        throw new ArithmeticException("계수(m)는 양수여야 합니다. " + m);
    ... // 계산 수행
}
```

- m이 null이면 m.signum() 호출 때 NullPointerException을 던짐
    - 메소드 설명을 BigInteger 클래스 수준에서 기술했기 때문에 위의 예외 상황에 대한 설명이 없음
    - 클래스 수준 주석은 그 클래스 모든 public에 적용되므로 훨씬 깔끔한 방법임

<br/>
 
**💡  java.util.Objects.requireNonNull 메소드**

자바 7에 추가된 java.util.Objects.requireNonNull 메소드는 유연하고 사용하기도 편하여 더이상 null 검사를 수동으로 하지 않아도 된다.

```java
this.stratgy = Object.requireNonNull(strategy, "전략")
```

- 원하는 예외 메시지도 지정할 수 있음
- 입력을 그대로 반환하므로 값을 사용하는 동시에 null 검사를 수행할 수 있음
- 반환값은 무시하고 순수히 null 검사 목적으로 사용해도 됨

<br/>
 
**💡 자바 9에서는 Objects에 범위 검사 기능도 더해졌다.**

`checkFromIndexSize`, `checkFromToIndex`, `checkIndex` 메소드

- null 검사 메소드만큼 유연하지는 않음
- 예외 메시지를 지정할 수 없고, 리스트와 배열 전용으로 설계됐음
- 닫힌 범위(closed range)는 다루지 못함
- 그래도 위의 제약이 없는 상황에선 아주 유용하고 편함

<br/>
 
**💡 public이 아닌 메소드라면 단언문(assert)을 사용해 매개변수 유효성을 검증할 수 있다.**

ex. 재귀 정렬용 private 도우미 함수

```java
private static void sort(long a[], int offset, int length) {
    assert a != null;
    assert offset >= 0 && offset <= a.length;
    assert length >= 0 && length <= a.length - offset;
    ... // 계산 수행
}
```

- 이 단언문들은 자신이 단언한 조건이 무조건 참이라고 선언함
- 일반적인 유효성 검사와 다른 점
    - 실패하면 AssertionError를 던짐
    - 런타임에 아무런 효과도, 아무런 성능 저하도 없음
    

<br/>
 
**💡 메소드가 직접 사용하지는 않으나 나중에 쓰기 위해 저장하는 매개변수는 더 신경 써서 검사해야 한다.**

생성자는 "나중에 쓰려고 저장하는 매개변수의 유효성을 검사하라"는 원칙의 특수한 사례다. 생성자 매개변수의 유효성 검사는 클래스 불변식을 어기는 객체가 만들어지지 않게 하는 데 꼭 필요하다.

<br/>
 
**💡 메소드 몸체 실행 전에 매개변수 유효성을 검사해야 한다는 규칙에도 예외는 있다.**

유효성 검사 비용이 지나치게 높거나 실용적이지 않을 때, 혹은 계산과정에서 암묵적으로 검사가 수행될 때다.

ex. Collections.sort(List)처럼 객체 리스트를 정렬하는 메소드

- 리스트 안의 객체들은 모두 상호 비교될 수 있어야 하며, 정렬 과정에서 이 비교가 이루어짐
- 상호 비교될 수 없는 타입의 객체가 들어 있다면 그 객체와 비교할 때 예외를 던질 것
- 비교하기 앞서 리스트 안의 모든 객체가 상호 비교될 수 있는지 검사해봐야 함
- but, 암묵적 유효성 검사에 너무 의존했다가는 실패 원자성을 해칠 수 있으니 주의해야 함

<br/>
 
**💡 계산 중 잘못된 매개변수 값을 사용해 발생한 예외와 API 문서에서 던지기로 한 예외가 다를 수 있다.**

이런 경우에는 아이템 73에서 설명하는 `예외 번역(exception translate)` 관용구를 사용하여 API 문서에 기재된 예외로 번역해줘야 한다.

<br/>
 
### 요약

> 메소드나 생성자를 작성할 때면 그 매개변수들에 어떤 제약이 있을지 생각해야 한다. 그 제약들을 문서화하고 메소드 코드 시작 부분에서 명시적으로 검사해야 한다.
>

<br/>
 