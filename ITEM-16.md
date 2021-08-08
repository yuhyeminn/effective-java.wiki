# 아이템 16. public 클래스에서는 public 필드가 아닌 접근자 메소드를 활용하라
 
<br/>
 
#### 💡 인스턴스 필드들을 모아놓는 일 외에는 아무 목적도 없는 클래스

```java
class Point {
    public double x;
    public double y;
}
```

- 데이터 필드에 직접 접근할 수 있으니 캡슐화의 이점을 제공하지 못함
    - **API를 수정하지 않고는 내부 표현을 바꿀 수 없고, 불변식을 보장할 수도 없으며, 외부에서 필드에 접근할 때 부수 작업을 수행할 수도 없음**
 
<br/>
 
**해결 👉 필드를 모두 private로 바꾸고 public 접근자(getter를 추가)**

- 패키지 바깥에서 접근할 수 있는 클래스라면 접근자를 제공함으로써 클래스 내부 표현 방식을 언제든 바꿀 수 있는 유연함을 얻을 수 있음

```java
class Point {
    private double x;
    private double y;

    public Point(double x, double y) {
        this.x = x;
        this.y = y;
    }

    public double getX() {return x;}
    public double getY() {return y;}

    public void setX(double x) {this.x = x;}
    public void setY(double y) {this.y = y;}

}
```
 
<br/>
 
#### 💡 package-private 클래스 혹은 private 중첩 클래스라면 데이터 필드를 노출한다 해도 문제가 발생하지 않는다.

- 그 클래스가 표현하려는 추상 개념만 올바르게 표현해주면 됨
- 이 방식은 접근자 방식보다 훨씬 깔끔함
- 패키지 바깥 코드는 전혀 손대지 않고도 데이터 표현 방식을 바꿀 수 있음
- private 중첩 클래스의 경우 수정 범위가 더 좁아져서 이 클래스를 포함하는 외부 클래스까지로 제한됨
 
<br/>
 
#### 💡 public 클래스의 필드를 직접 노출하지 말라는 규칙을 어긴 사례 - java.awt.package 패키지의 Point와 Dimension
 
<br/>
 
#### 💡 public 클래스의 필드가 불변이라면 불변식을 보장할 수 있게되지만, 그 외의 단점은 여전하다.

- 다음 클래스는 각 인스턴스가 유효한 시간을 표현함을 보장함

    ```java
    public final class Time{
        private static final int HOURS_PER_DAY = 24;
        private static final int MINUTES_PER_HOUR = 60;
        
        public final int hour;
        public final int minute;
        
        public Time(int hour, int minute) {
            if(hour < 0 || hour >= HOURS_PER_DAY)
                throw new IllegalArgumentException("시간: " + hour);
            if(minute < 0 || minute >= MINUTES_PER_HOUR)
                throw new IllegalArgumentException("분: " + minute);
            this.hour = hour;
            this.minute = minute;
        }
        ...
    }
    ```
 
<br/>
 
### 요약

> public 클래스는 절대 가변 필드를 직접 노출해서는 안된다. 불변 필드라면 노출해도 덜 위험하지만 완전히 안심할 수는 없다. 하지만 package-private 클래스나 private 중첩 클래스에서는 종종 필드를 노출하는 편이 나을때도 있다.

 
<br/>
 