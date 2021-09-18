# 아이템 35. ordinal 메서드 대신 인스턴스 필드를 사용하라
 
<br/>
 
**💡 ordinal 메소드**

모든 열거 타입은 해당 상수가 그 열거 탕입에서 몇 번째 위치인지를 반환하는 ordinal이라는 메소드를 제공한다. 이런 이유로 열거 타입 상수와 연결된 정숫값이 필요하면 ordinal 메소드를 이용하고 싶은 유혹에 빠진다.
 
<br/>
 
ex. 합주단의 종류를 솔로(1)부터 디텍트(10)까지 정의한 열거 타입

```java
public enum Ensemble {
    SOLO, DUET, TRIO, QUARTET, QUINTET, SEXTET, SEPTET, OCTET, NONET, DECTET;

    public int numberOfMusicians() { return ordinal() + 1; }
}
```

- 상수 선언 순서를 바꾸는 순간 numberOfMusicians가 오동작하며, 이미 사용중인 정수와 값이 같은 상수는 추가할 방법이 없음
    - 8중주(octet) 상수가 이미 있으니 똑같이 8명이 연주하는 복4중주는 추가할 수 없음
- 값을 중간에 비워둘 수도 없음
    - 12명이 연주하는 3중 4중주를 추가하려는데, 11명으로 구성된 연주를 일컫는 말이 없음
    - 더미 상수를 같이 추가해야만 하는데, 이는 코드가 깔끔하지 못할 뿐 아니라 실용성이 떨어짐
 
<br/>
 
**→ 열거 타입 상수에 연결된 값은 ordinal 메소드로 얻지말고, 인스턴스 필드에 저장하자.**

```java
public enum Ensemble {
    SOLO(1), DUET(2), TRIO(3), QUARTET(4), QUINTET(5), 
    SEXTET(6), SEPTET(7), OCTET(8), DOUBLE_QUARTET(8), 
    NONET(9), DECTET(10), TRIPLE_QUARTET(12);

    private final int numberOfMusicians;
    Ensemble(int size) { this.numberOfMusicians = size; 
    public int numberOfMusicians() { return numberOfMusicians; }
}
```
 
<br/>
 
> Enum의 API문서를 보면 ordinal에 대해 이렇게 쓰여 있다. <br/>
"대부분 프로그래머는 이 메소드를 쓸 일이 없다. 이 메소드는 EnumSet과 EnumMap 같이 열거 타입 기반의 범용 자료구조에 쓸 목적으로 설계되었다." <br/>
따라서 이런 용도가 아니라면 ordinal 메소드는 절대 사용하지 말자.
 
<br/>
 