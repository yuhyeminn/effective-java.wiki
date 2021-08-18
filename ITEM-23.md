# 아이템 23. 태그 달린 클래스보다는 클래스 계층구조를 활용하라
 
<br/>
 
## 태그 달린 클래스

두 가지 이상의 의미를 표현할 수 있으며, 그 중 현재 표현하는 의미를 태그 값으로 알려주는 클래스
 
<br/>

### 예제 - 원과 사각형을 표현할 수 있는 클래스

```java
class Figure {
    enum Shape { RECTANGLE, CIRCLE };

    // 태그 필드 - 현재 모양을 나타냄
    final Shape shape;

    // shape이 사각형(RECTANGLE)일 때만 쓰임
    double length;
    double width;

    // shape이 원(CIRCLE)일 때만 쓰임
    double radius;

    // 원용 생성자
    Figure(double radius) {
        shape = Shape.CIRCLE;
        this.radius = radius;
    }

    // 사각형용 생성자
    Figure(double length, double width) {
        shape = Shape.RECTANGLE;
        this.length = length;
        this.width = width;
    }

    double area() {
        switch(shape) {
            case RECTANGLE:
                return length * width;
            case CIRCLE:
                return Math.PI * (radius * radius);
            default:
                throw new AssertionError(shape);
        }
    }
}
```
 
<br/>
 
### 태그 달린 클래스의 단점

- 열거 타입 선언, 태그 필드, switch 문 등 쓸데없는 코드가 많음
- 여러 구현이 한 클래스에 혼합돼 있어서 가독성이 나쁨
- 메모리를 많이 사용함
- 필드들을 final로 선언하려면 해당 의미에 쓰이지 않는 필드들까지 생성자에서 초기화해야 함
    - 쓰지 않는 필드를 초기화하는 불필요한 코드가 늘어남
- 엉뚱한 필드를 초기화해도 런타임 시 문제가 드러남

**→ 태그달린 클래스는 장황하고, 오류를 내기 쉽고, 비효율적이다.**
 
<br/>
 
**💡 서브타이핑(subtyping)**

자바와 같은 객체 지향 언어에서는 타입 하나로 다양한 의미의 객체를 표현하는 `서브타이핑(subtyping)`을 제공한다. 서브타이핑은 클래스 **계층구조를 활용**한다.
 
<br/>
 
### 태그 달린 클래스를 클래스 계층구조로 바꾸는 방법

1. 계층구조의 루트가 될 추상 클래스를 정의하고, 태그 값에 따라 동작이 달라지는 메소드들을 루트 클래스의 추상 메소드로 선언한다.
    - ex. Figure 클래스의 area 메소드
2. 태그 값에 상관없이 동작이 일정한 메소드들을 루트 클래스에 일반 메소드로 추가한다.
    - 모든 하위 클래스에서 공통으로 사용하는 데이터 필드들도 전부 루트클래스로 올린다.
    - Figure 클래스에서는 태그 값에 상관없는 메소드가 없고, 공통 데이터 필드도 없음 → 루트클래스에 추상 메소드 area 하나만 남음
3. 루트 클래스를 확장한 구체 클래스를 의미별로 하나씩 정의한다.
    - Figure를 확장한 원(Circle) 클래스와 사각형(Rectangle) 클래스를 만들면 됨
4. 각 하위 클래스에는 각자의 의미에 해당하는 데이터 필드를 넣는다.
5. 루트 클래스가 정의한 추상 메소드를 각자의 의미에 맞게 구현한다.
 
<br/>
 
💡 Figure 클래스를 클래스 계층구조 방식으로 구현

```java
abstract class Figure {
    abstract double area();
}

class Circle extends Figure {
    final double radius;

    Circle(double radius) { this.radius = radius; }

    @Override double area() { return Math.PI * (radius * radius); }
}

class Rectangle extends Figure {
    final double length;
    final double width;

    Rectangle(double length, double width) {
        this.length = length;
        this.width  = width;
    }
    @Override double area() { return length * width; }
}
```

정사각형도 지원하도록 수정하려면 아래와 같이 간단히 반영할 수 있음

```java
class Square extends Rectangle {
    Square(double side) {
        supler(side, side);
    }
}
```
 
<br/>
 
### 클래스 계층구조 방식의 장점

- 루트 클래스의 코드를 건드리지 않고도 다른 프로그래머들이 독립적으로 계층구조를 확장하고 함께 사용할 수 있음
- 타입이 의미별로 따로 존재하기 때문에 변수의 의미를 명시하거나 제한할 수 있고, 특정 의미만 매개변수로 받을 수 있음
- 타입 사이의 자연스러운 계층 관계를 반영할 수 있어서 유연성을 높여주고, 컴파일타임 타입 검사 능력도 높여줌
 
<br/>
 
### 요약

> 태그 달린 클래스를 써야 하는 상황은 거의 없다. 새로운 클래스를 작성하는 데 태그 필드가 등장한다면 태그를 없애고 계층구조로 대체하는 방법을 생각해보자. 기존 클래스가 태그 필드를 사용하고 있다면 계층구조로 리팩토링하는 걸 고민해보자.