# 아이템 36. 비트 필드 대신 EnumSet을 사용하라
 
<br/>
 
### 비트필드

열거한 값들이 주로 집합으로 사용될 경우, 각 상수에 서로 다른 2의 거듭제곱을 할당한 정수 열거 패턴을 사용해왔다.

```java
public class Text {
    public static final int STYLE_BOLD = 1 << 0; // 1
    public static final int STYLE_ITALIC = 1 << 1; // 2
    public static final int STYLE_UNDERLINE = 1 << 2; // 4
    public static final int STYLE_STRIKETHROUGH = 1 << 3; // 8

    // 매개변수 styles는 0개 이상의 STYLE_ 상수를 비트별 OR한 값
    public void applyStyles(int styles) { ... }
}
```

다음과 같은 식으로 비트별 OR을 사용해 여러 상수를 하나의 집합으로 모을 수 있으며, 이를 **비트 필드(bit field)**라 한다.

```java
text.applyStyles(STYLE_BOLD | STYLE_ITALIC);
```

- 비트필드를 사용하면 비트별 연산을 사용해 합집합과 교집합 같은 집합 연산을 효율적으로 수행할 수 있음
- but, 정수 열거 상수의 단점을 그대로 지님
- 비트 필드값이 그대로 출력되면 단순한 정수 열거 상수를 출력할 때보다 해석하기 훨씬 어려움
- 비트 필드 하나에 녹아 있는 모든 원소를 순회하기도 까다로움
- 최대 몇 비트가 필요한지를 API 작성 시 미리 예측하여 적절한 타입을 선택해야 함
 
<br/>
 
### EnumSet

java.util. 패키지의 EnumSet 클래스는 열거 타입 상수의 값으로 구성된 집합을 효과적으로 표현해준다. 

- Set 인터페이스를 완벽히 구현하며, 타입 안전하고 다른 어떤 Set 구현체와도 함께 사용할 수 있음
- EnumSet의 내부는 비트 벡터로 구현되어 있음
    - 원소가 총 64개 이하라면, EnumSet 전체를 long 변수 하나로 표현하여 비트 필드에 비견되는 성능을 보여줌

```java
public class Text {
    public enum Style { BOLD, ITALIC, UNDERLINE, STRIKETHROUGH }
    
    // 어떤 Set을 넘겨도 되나, EnumSet이 가장 좋다.
    public void applyStyles(Set<Style> styles) { ... }
}
```

```java
text.applyStyles(EnumSet.of(Style.BOLD, Style.ITALIC));
```

- EnumSet<Style>이 아닌 Set<Style>을 받은 이유
    - 모든 클라이언트가 EnumSet을 건네겠지만, 인터페이스로 받는 게 좋은 습관임
    - 다른 Set 구현체를 넘겨도 처리할 수 있음
 
<br/>
 
### 요약

> 열거할 수 있는 타입을 한데 모아 집합 형태로 사용한다고 해도 비트 필드를 사용할 이유는 없다. EnumSet 클래스가 비트 필드 수준의 명료함과 성능을 제공하고 아이템 34애서 설명한 열거 타입의 장점까지 선사하기 때문이다. EnumSet의 유일한 단점이라면 불변 EnumSet을 만들 수 없다는 것이다. 그래도 향후 릴리스에서 수정되리라 본다. 그때까지는 Collections.unmodifiableSet으로 EnumSet을 감싸 사용할 수 있다.
 
<br/>
 