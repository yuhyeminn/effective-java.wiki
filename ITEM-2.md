# 아이템 2. 생성자에 매개변수가 많다면 빌더를 고려하라

정적팩터리와 생성자는 선택적 매개변수가 많을 때 적절히 대응하기가 어렵다. 그래서 다음과 같은 패턴들을 사용한다. 

1. 점층적 생성자 패턴
2. 자바빈즈 패턴
3. 빌더 패턴
 
<br/>
 
## 점층적 생성자 패턴(telescoping constructor pattern)

- 필수 매개변수만 받는 생성자부터 선택 매개변수를 전부 다 받는 생성자까지 늘려가는 방식
    - [필수 매개변수], [필수 매개변수, 선택 매개변수 1개], [필수 매개변수, 선택 매개변수 2개] ...와 같은 형태

```java
public class NutritionFacts {
    private final int servingSize;  // (mL, 1회 제공량)     필수
    private final int servings;     // (회, 총 n회 제공량)  필수
    private final int calories;     // (1회 제공량당)       선택
    private final int fat;          // (g/1회 제공량)       선택
    private final int sodium;       // (mg/1회 제공량)      선택
    private final int carbohydrate; // (g/1회 제공량)       선택

    public NutritionFacts(int servingSize, int servings) {
        this(servingSize, servings, 0);
    }

    public NutritionFacts(int servingSize, int servings,
                          int calories) {
        this(servingSize, servings, calories, 0);
    }

    public NutritionFacts(int servingSize, int servings,
                          int calories, int fat) {
        this(servingSize, servings, calories, fat, 0);
    }

    public NutritionFacts(int servingSize, int servings,
                          int calories, int fat, int sodium) {
        this(servingSize, servings, calories, fat, sodium, 0);
    }
    public NutritionFacts(int servingSize, int servings,
                          int calories, int fat, int sodium, int carbohydrate) {
        this.servingSize = servingSize;
        this.servings = servings;
        this.calories = calories;
        this.fat = fat;
        this.sodium = sodium;
        this.carbohydrate = carbohydrate;
    }
}
```
 
<br/>
 
### 단점

- 사용자가 설정하길 원치 않는 매개변수까지 포함한 생성자를 사용해야 하는 경우가 드물다
- **매개변수 개수가 많아지면 클라이언트 코드를 작성하거나 읽기 어렵다.**
    - 즉, 확장하기 어렵다
    - 타입이 같은 매개변수가 연달아 늘어 있으면 찾기 어려운 버그로 이어질 수 있음
    - 클라이언트가 실수로 매개변수의 순서를 바꿔 건네줘도 컴파일러는 알아채지 못함
 
<br/>
 
## 자바빈즈 패턴(JavaBeans pattern)

- 매개변수가 없는 생성자로 객체를 만든 후, `setter` 메서드를 호출해 원하는 매개변수의 값을 설정하는 방식
- 점층적 생성자 패턴의 단점들을 커버함. 인스턴스를 만들기가 쉬워졌고, 더 읽기 쉬운 코드가 됨

```java
public class NutritionFacts {
    // 매개변수들은 (기본값이 있다면) 기본값으로 초기화된다.
    private int servingSize = -1; // 필수; 기본값 없음
    private int servings = -1; // 필수; 기본값 없음
    private int calories = 0;
    private int fat = 0;
    private int sodium = 0;
    private int carbohydrate = 0;

    public NutritionFacts() { }

    // Setters
    public void setServingSize(int val) { servingSize = val; }
    public void setServings(int val) { servings = val; }
    public void setCalories(int val) { calories = val; }
    public void setFat(int val) { fat = val; }
    public void setSodium(int val) { sodium = val; }
    public void setCarbohydrate(int val) { carbohydrate = val; }
}
```
 
<br/>
 
### 단점

- **객체 하나를 만들려면 메서드를 여러 개 호출해야 하고, 객체가 완전히 생성되기 전까지는 일관성(consistency)이 무너진 상태에 놓이게 된다**
    - 점층적 생성자 패턴에서는 매개변수들이 유효한지 생성자에서 확인하기 때문에 일관성을 유지함
    - 일관성이 깨진 객체가 만들어지면 디버깅도 만만치 않음
- 일관성이 무너지는 문제 때문에 **클래스를 불변으로 만들 수 없다**
    - 스레드 안정성을 얻으려면 프로그래머가 추가 작업을 해줘야 함

> 이러한 단점을 보완하기 위해 생성이 끝난 객체를 수동으로 `freezing` 하기 전에는 사용할 수 없도록 하기도 한다. 그러나 실전에서는 거의 쓰이지 않고, `freeze` 메서드를 확실히 호출해줬는지를 컴파일러가 보증할 방법이 없어 런타임 에러에 취약하다
 
<br/>
 
## 빌더 패턴(Builder Pattern)

- 동작 방식
    1. 클라이언트가 필요한 객체를 직접 만드는 대신, 필수 매개변수만으로 생성자를 호출해 빌더 객체를 얻는다
    2. 빌더 객체가 제공하는 일종의 setter 메서드들로 원하는 선택 매개변수들을 설정한다
    3. 매개변수가 없는 build 메서드를 호출해 필요한 객체를 얻는다
- 점층적 생성자 패턴의 **안정성** + 자바빈즈 패턴의 **가독성**
- 보통 빌더는 생성할 클래스 안에 정적 멤버 클래스들로 만들어 둠

```java
public class NutritionFacts {
    private final int servingSize;
    private final int servings;
    private final int calories;
    private final int fat;
    private final int sodium;
    private final int carbohydrate;

    public static class Builder {
        // 필수 매개변수
        private final int servingSize;
        private final int servings;

        // 선택 매개변수 - 기본값으로 초기화한다.
        private int calories = 0;
        private int fat = 0;
        private int sodium = 0;
        private int carbohydrate = 0;

        public Builder(int servingSize, int servings) {
            this.servingSize = servingSize;
            this.servings = servings;
        }

        public Builder calories(int val){ calories = val; return this; }
        public Builder fat(int val){ fat = val; return this; }
        public Builder sodium(int val){ sodium = val; return this; }
        public Builder carbohydrate(int val){ carbohydrate = val; return this; }

	public NutritionFacts build() {
            return new NutritionFacts(this);
        }
    }

    private NutritionFacts(Builder builder) {
        servingSize = builder.servingSize;
        servings = builder.servings;
        calories = builder.calories;
        fat = builder.fat;
        sodium = builder.sodium;
        carbohydrate = builder.carbohydrate;
    }
}
```

- 빌더의 setter 메서드들은 빌더 자신을 반환하기 때문에 연쇄적으로 호출 할 수 있다
    - 메서드 호출이 흐르듯 연결된다는 의미로 `플루언트 API(fluent API)` ,  `메서드 연쇄(method chaining)` 라고도 함

```java
// 클라이언트 코드
NutritionFacts cocaCola = new NutritionFacts.Builder(240, 8)
				.calories(100).sodium(35).carbohydrate(27).build();
```

- 클라이언트 코드는 쓰기 쉽고, 읽기 쉽다
    - 파이썬과 스칼라에 있는 `명명된 선택적 매개변수(named optional parameters)`를 흉내낸 것
- 빌더를 이용하면 가변인수 매개변수를 여러 개 사용할 수 있다
    - 또는 메서드를 여러 번 호출하게 하고, 호출 때마다 넘겨진 매개 변수들을 하나로 모을 수도 있음
- 빌더 패턴은 상당히 유연하다
    - 빌더 하나로 여러 객체를 순회하면서 만들 수 있음
    - 빌더에 넘기는 매개변수에 따라 다른 객체를 만들 수도 있음
    - 객체마다 부여되는 일련번호와 같은 필드는 빌더가 알아서 채우도록 할 수 있음
- 단점
    - 빌더 생성 비용이 크지는 않지만 성능에 민감한 상황이면 문제 될 수 있음
    - 점층적 생성자 패턴보다 코드가 장황해 매개변수가 4개 이상은 되어야 유용함
- 유효성 검사
    - 빌더의 생성자와 메서드에서 입력 매개변수를 검사하고, build 매서드가 호출하는 생성자에서 여러 매개변수에 걸친 **불변식을 검사할 것
    - 불변식을 보장하려면 빌더로부터 매개변수를 복사한 후 해당 객체 필드들을 검사
    - 잘못된 점을 발견하면 어떤 매개변수의 오류인지 메시지를 담아 `IllegalArgumentException`을 던지면 됨

    ** `불변식(invariant)` : 프로그램이 실행되는 동안이나 정해진 기간 동안 반드시 만족해야 하는 조건. 변경을 허용할 수 있으나 주어진 조건 내에서만 허용함
 
<br/>
 
### 계층구조에서의 빌더 패턴

빌더 패턴은 계층적으로 설계된 클래스와 함께 쓰기 좋다.

- 추상클래스는 추상빌더, 구체 클래스는 구체 빌더

```java
// 계층구조의 루트 클래스인 Pizza 클래스
public abstract class Pizza {
    public enum Topping { HAM, MUSHROOM, ONION, PEPPER, SAUSAGE }
    final Set<Topping> toppings;

    abstract static class Builder<T extends Builder<T>> {
        EnumSet<Topping> toppings = EnumSet.noneOf(Topping.class);
				// 메서드 호출 때 넘겨진 매개변수들을 하나의 필드(toppings)로 모음
        public T addTopping(Topping topping) {
            toppings.add(Objects.requireNonNull(topping));
            return self();
        }

        abstract Pizza build();

        // 하위 클래스는 이 메서드를 재정의(overriding)하여
        // "this"를 반환하도록 해야 한다.
        protected abstract T self();
    }
    
    Pizza(Builder<?> builder) {
        toppings = builder.toppings.clone(); // 아이템 50 참조
    }
}
```

- Pizza.Builder 클래스
    - **`재귀적 타입 한정`을 이용하는 제네릭 타입

    **자기 자신이 들어간 표현식을 사용하여 타입 매개변수의 허용 범위를 한정하는 것

    - `self` 메서드로 인해 하위 클래스에서 형변환하지 않고도 메서드 연쇄를 지원할 수 있음
        - 이러한 우회방법을 `시뮬레이트한 셀프 타입(simulated self-type)`라고 함

```java
// 뉴욕피자 - Pizza 하위 클래스
public class NyPizza extends Pizza {
    public enum Size { SMALL, MEDIUM, LARGE }
    private final Size size;

    public static class Builder extends Pizza.Builder<Builder> {
        private final Size size;

        public Builder(Size size) {
            this.size = Objects.requireNonNull(size);
        }

        @Override public NyPizza build() {
            return new NyPizza(this);
        }

        @Override protected Builder self() { return this; }
    }

    private NyPizza(Builder builder) {
        super(builder);
        size = builder.size;
    }

    @Override public String toString() {
        return toppings + "로 토핑한 뉴욕 피자";
    }
}
```

```java
// 칼초네 피자 - Pizza 하위 클래스
public class Calzone extends Pizza {
    private final boolean sauceInside;

    public static class Builder extends Pizza.Builder<Builder> {
        private boolean sauceInside = false; // 기본값

        public Builder sauceInside() {
            sauceInside = true;
            return this;
        }

        @Override public Calzone build() {
            return new Calzone(this);
        }

        @Override protected Builder self() { return this; }
    }

    private Calzone(Builder builder) {
        super(builder);
        sauceInside = builder.sauceInside;
    }

    @Override public String toString() {
        return String.format("%s로 토핑한 칼초네 피자 (소스는 %s에)",
                toppings, sauceInside ? "안" : "바깥");
    }
}
```

- `NyPizza.Builder`는 `NyPizza`를, `Calzone.Builder` 는 `Calzone`를 반환하도록 `build` 메서드 재정의
    - 공변 반환 타이핑(covariant return typing)
        - 하위 클래스의 메서드가 상위 클래스의 메서드가 정의한 반환 타입이 아닌, 하위 타입을 반환하는 기능
        - 클라이언트가 형변환에 신경 쓰지 않고도 빌더를 사용할 수 있음
 
<br/>
 
### 요약

생성자나 정적 팩터리가 처리해야 할 매개변수가 많다면, 특히 매개변수 중 다수가 필수가 아니거나 같은 타입일 경우 빌더 패턴이 더 나음

#### → 빌더가 점층적 생성자보다 클라이언트 코드를 읽고 쓰기가 훨씬 간결하고, 자바빈즈보다 훨씬 안전함

<br/>