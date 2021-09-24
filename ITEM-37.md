# 아이템 37. ordinal 인덱싱 대신 EnumMap을 사용하라
 
<br/>
 
**💡예제. 배열이나 리스트에서 원소를 꺼낼 때 ordinal 메소드로 인덱스를 얻는 코드**

```java
class Plant {
    enum LifeCycle { ANNUAL, PERENNIAL, BIENNIAL }
    
    final String name;
    final LifeCycle lifeCycle;
    
    Plant(String name, LifeCycle lifeCycle) {
        this.name = name;
        this.lifeCycle = lifeCycle;
    }
    
    @Override public String toString() {
        return name;
    }
}
```

정원에 심은 식물들을 배열 하나로 관리하고, 이들을 생애주기별로 묶어보자.

```java
Set<Plant>[] plantsByLifeCycle = 
    (Set<Plant>[]) new Set[Plant.LifeCycle.values().length];
for (int i = 0; i < plantsByLifeCycle.length; i++)
    plantsByLifeCycle[i] = new HashSet<>();

// ordinal()을 배열 인덱스로 사용 - 따라 하지 말 것!
for(Plant p : garden)
    plantsByLifeCycle[p.lifeCycle.ordinal()].add(p);

// 결과 출력
for (int i = 0; i < plantsByLifeCycle.length; i++) {
    System.out.printf("%s: %s%n", 
                      Plant.LifeCycle.values()[i], plantsByLifeCycle[i]);
}
```

- 비검사 형변환을 수행해야 하고 깔끔히 컴파일 되지 않음
    - 배열은 제네릭과 호환되지 않기 때문
- 배열은 각 인덱스의 의미를 모르니 출력 결과에 직접 레이블을 달아야 함
- 정확한 정숫값을 사용한다는 것을 직접 보증해야한다는 점이 가장 심각함
    - 정수는 열거 타입과 달리 안전하지 않음
 
<br/>
 
**🔨 EnumMap으로 수정하기**

배열은 실질적으로 Map과 같이 열거 타입 상수를 값으로 매핑하는 일을 한다.  열거 타입을 키로 사용하도록 설계한 EnumMap을 사용해 수정해보자.

```java
Map<Plant.LifeCycle, Set<Plant>> plantsByLifeCycle = 
    new EnumMap<>(Plant.LifeCycle.class);

for(Plant.LifeCycle lc : Plant.LifeCycle.values())
    plantsByLifeCycle.put(lc, new HashSet<>());

for(Plant p : garden)
    plantsByLifeCycle.get(p.lifeCycle).add(p);

System.out.println(plantsByLifeCycle);
```

- 더 짧고 명료하며, 안전하고 성능도 원래 버전과 비등함
    - 내부에서 배열을 사용하기 때문
- 안전하지 않은 형변환은 쓰지 않고, 맵의 키인 열거 타입이 그 자체로 출력용 문자열을 제공하기 때문에 레이블이 필요 없음
- 배열 인덱스를 계산하는 과정에서 오류가 날 가능성도 없음
- EnumMap의 생성자가 받는 키 타입의 Class 객체는 한정적 타입 토큰으로, 런타임 제네릭 타입 정보를 제공함
 
<br/>
 
**💡 스트림을 사용해 맵을 관리하면 코드를 더 줄일 수 있다.**

```java
System.out.println(Arrays.stream(garden)
                   .collect(groupingBy(p -> p.lifeCycle)));
```

고유한 맵 구현체를 사용했기 때문에 EnumMap을 써서 얻은 공간과 성능 이점이 사라진다. 
Collectors.groupingBy 메소드는 mapFactory 매개변수에 원하는 맵 구현체를 명시해 호출 할 수 있다.

```java
System.out.println(Arrays.stream(garden)
    .collect(groupingBy(p -> p.lifeCycle,
        () -> new EnumMap<>(LifeCycle.class), toSet())));
```

- 스트림을 사용하면 EnumMap만 사용했을 때와는 다르게 동작함
    - EnumMap 버전은 식물의 생애주기당 하나씩의 중첩 맵을 만들지만, 스트림 버전에서는 해당 생애주기에 속하는 식물이 있을 때만 만듦
 
<br/>
 
**💡 두 가지 상태(Phase)를 전이(Transition)와 매핑하도록 구현한 프로그램**

**ex. 두 열거 타입 값들을 매핑하느라 ordinal을 두번이나 사용한 경우**

```java
// 배열들의 배열의 인덱스에 ordinal()을 사용 - 따라 하지 말 것!
public enum Phase {
    SOLID, LIQUID, GAS;
    
    public enum Transition {
        MELT, FREEZE, BOIL, CONDENSE, SUBLIME, DEPOSIT;
        
        // 행은 from의 ordinal을, 열은 to의 ordinal을 인덱스로 씀
        private static final Transition[][] TRANSITIONS = {
            { null, MELT, SUBLIME },
            { FREEZE, null, BOIL },
            { DEPOSIT, CONDENSE, null }
        };
        
        // 한 상태에서 다른 상태로의 전이를 반환함
        public static Transition from(Phase from, Pahse to){
            return TRANSITIONS[from.ordinal()][to.ordinal()];
        }
    }
}
```

- 컴파일러는 ordinal과 배열 인덱스의 관계를 알 도리가 없음
- Phase나 Transition 열거 타입을 수정하면서 TRANSITIONS를 함께 수정하지 않거나 실수로 잘못 수정하면 런타임 오류가 날 것
- 상전이 표의 크기는 상태의 가짓수가 늘어나면 제곱해서 커지며 null로 채워지는 칸도 늘어날 것
 
<br/>
 
→ EnumMap을 사용하는 편이 훨씬 나음
 
<br/>
 
**ex. EnumMap을 중첩해서 사용 한 경우**

전이 하나를 얻으려면 이전 상태(from)과 이후 상태(to)가 필요하니, 맵 2개를 중첩하면 쉽게 해결 할 수 있다.

- 안쪽 맵은 이전 상태와 전이를 연결, 바깥 맵은 이후 상태와 안쪽 맵을 연결
- 전이 전후 두 상태를 전이 열거 타입 Transition의 입력으로 받아, Transition 상수들로 중첩된 EnumMap을 초기화

```java
public enum Phase {
    SOLID, LIQUID, GAS;
    
    public enum Transition {
        MELT(SOLID, LIQUID), FREEZE(LIQUID, SOLID),
        BOIL(LIQUID, GAS), CONDENSE(GAS, LIQUID),
        SUBLIME(SOLID, GAS), DEPOSIT(GAS, SOLID);
        
        private final Phase from;
        private final Phase to;
        
        Transition(Phase from, Phase to) {
            this.from = from;
            this.to = to;
        }
        
        // 상전이 맵을 초기화함
        private static final Map<Phase>, Map<Phase, Transition>> 
           m = Stream.of(values()).collect(groupingBy(t -> t.from, 
               ()-> new EnumMap<>(Phase.class),
               toMap(t-> t.to, t -> t ,
                  (x,y) -> y, () -> new EnumMap<>(Phase.class))));
        
        public static Transition from(Phase from, Phase to) {
            return m.get(from).get(to);
        }
    }
}
```

- Map<Phase, Map<Phase, Transition>>
    - 이전 상태에서 '이후 상태에서 전이로의 맵'에 대응시키는 맵
- 초기화 위해 수집기(java.util.stream.Collector) 2개를 차례로 사용함
    1. groupingBy
        - 전이를 이전 상태 기준으로 묶음
    2. toMap
        - 이후 상태를 전이에 대응시키는 EnumMap을 생성함
        - `(x, y) -> y`는 선언만 하고 쓰이지 않음
            - EnumMap을 얻으려면 맵 팩터리가 필요하고 수집기들은 점층적 팩토리(telescoping factory)를 제공하기 때문
 
<br/>
 
**💡 새로운 상태인 플라스마(PLASMA)를 추가해보자.**

- 배열로 만든 코드를 수정하려면 새로운 상수를 Phase에 1개, Transition에 2개를 추가해야 하며, 상전이 표 배열을 원소 16개로 교체해야 함
- EnumMap 버전은 상태 목록에 PLASMA를 추가하고, 전이 목록에 IONIZE(GAS, PLASMA)와 DEIONIZE(PLASMA, GAS)만 추가하면 됨

    ```java
    public enum Phase {
        SOLID, LIQUID, GAS, PLASMA;
        
        public enum Transition {
            MELT(SOLID, LIQUID), FREEZE(LIQUID, SOLID),
            BOIL(LIQUID, GAS), CONDENSE(GAS, LIQUID),
            SUBLIME(SOLID, GAS), DEPOSIT(GAS, SOLID),
            IONIZE(GAS, PLASMA), DEIONIZE(PLASMA, GAS);
            
            ...
        }
    }
    ```
 
<br/>
 
### 요약

> 배열의 인덱스를 얻기 위해 ordinal을 쓰는 것은 일반적으로 좋지 않으니, 대신 EnumMap을 사용하라. 다차원 관계는 EnumMap<..., EnumMap<...>>으로 표현하라. "애플리케이션 프로그래머는 Enum.ordinal을 사용하지 말아야 한다"는 일반 원칙의 특수한 사례다.
 
<br/>
 