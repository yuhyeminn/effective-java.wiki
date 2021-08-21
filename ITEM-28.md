# 아이템 28. 배열보다는 리스트를 사용하라
 
<br/>
 
### 배열과 제네릭 타입의 차이

1. 공변(convariant)과 불공변(invariant)  
    - **배열은 공변**
        - `공변` : 함께 변한다.
        - Sub가 Super의 하위 타입이라면, 배열 Sub[]는 배열 Super[]의 하위타입이 됨
    - **제네릭은 불공변**
        - 서로 다른 Type1과 Type2가 있을 때, 
        List<Type1>은 List<Type2>의 하위 타입도 아니고 상위 타입도 아님

    ```java
    // 배열 - 런타임에 실패함
    // 문법상 허용되는 코드
    Object[] objectArray = new Long[1];
    objectArray[0] = "타입이 달라 넣을 수 없다.";  // ArrayStoreException을 던짐

    // 제네릭 - 컴파일되지 않음
    // 문법상 허용되지 않는 코드
    List<Object> ol = new ArrayList<Long>();
    ol.add("타입이 달라 넣을 수 없다.");
    ```

2. 메커니즘 - 실체화와 소거  
    - 배열은 **실체화(reify)** 됨
        - 배열은 런타임에도 자신이 담기로 한 원소의 타입을 인지하고 확인함
        - ex. Long 배열에 String을 넣으려 하면 ArrayStoreException이 발생함
    - 제네릭은 **타입 정보가 런타임에 소거(erasure)** 됨
        - 원소 타입을 컴파일타임에만 검사하며 런타임에는 알수조차 없음
        - **소거(erasure)** : 제네릭이 지원되기 전의 레거시 코드와 제네릭 타입을 함께 사용할 수 있게 해주는 메커니즘

3. **배열은 제네릭 타입, 매개변수화 타입, 타입 매개변수로 사용할 수 없음**
    - new List\<E>[], new List\<String>[], new E[] 이런식으로 작성하면 컴파일할 때 제네릭 배열 생성 오류를 일으킴
 
<br/>
 
### **제네릭 배열은 왜 만들지 못할까?**

→ 타입이 안전하지 않기 때문 <br/>
→ 이를 허용한다면 컴파일러가 자동 생성한 형변환 코드에서 런타임에 ClassCastException이 발생할 수 있음
  - 런타임에 ClassCastException이 발생하는 일을 막아준다는 제네릭 타입 시스템의 취지에 어긋남

```java
List<String>[] stringLists = new List<String>[1];  //(1)
List<Integer> intList = List.of(42);               //(2)
Object[] objects = stringLists;                    //(3)
object[0] = intList;                               //(4)
String s = stringLists[0].get(0);                  //(5)
```

> 1. (1)이 허용된다고 가정한다면, (2)는 원소가 하나인 List<Integer>를 생성한다.
> 2. (3)은 (1)에서 생성한 List\<String>배열을 Object 배열에 할당한다.
>    - 배열은 공변이기 때문에 문제 없음
> 3. (4)는 (2)에서 생성한 List<Integer>의 인스턴스를 Object 배열의 첫 원소로 저장한다.
>    - 제네릭은 소거 방식으로 구현되어서 역시 문제 없음
>    - 런타임에는 List<Integer> 인스턴스의 타입은 단순히 List가 되고, List<Integer>[] 인스턴스의 타입은 List[]가 됨
> 4. (5)에서 stringLists 배열의 처음 리스트에서 첫 원소를 꺼낸다
>    - List\<String>인스턴스만 담겠다고 선언한** stringLists 배열에는 List<Integer>가 저장돼 있음**
> 5. **컴파일러는 꺼낸 원소를 자동으로 String으로 형변환하는데, 이 원소는 Integer이므로 런타임에 ClassCastException이 발생함**

***→ 이런 일을 방지하려면 제네릭 배열이 생성되지 않도록 (1)에서 컴파일 오류를 내야 한다.***
 
<br/>
 
**💡 실체화 불가 타입(non-reifiable type)**

- 실체화되지 않아서 런타임에 컴파일타임보다 타입 정보를 적게 가지는 타입
- **E, List\<E>, List\<String> 같은 타입**을 실체화 불가 타입이라 함
- **매개변수화 타입 중 실체화 될 수 있는 타입은 List\<?>와 Map\<?,?> 같은 비한정적 와일드카드 타입 뿐**임
    - 소거 메커니즘 때문
 
<br/>
 
**💡 배열을 제네릭으로 만들 수 없어 생기는 단점**

- 제네릭 컬렉션에서 자신의 원소 타입을 담은 배열을 반환하는 게 보통은 불가능하다는 점
- 제네릭 타입과 가변인수 메소드(varargs method)를 함께 쓰면 해석하기 어려운 경고 메시지를 받게 된다는 점
    - 가변인수 메소드를 호출할 때마다 가변인수 매개변수를 담을 배열이 하나 만들어지는데, 이때 그 배열의 원소가 실체화 불가 타입이라면 경고가 발생하는 것
    - 이 문제는 `@SafeVarargs` 애너테이션으로 대처할 수 있음
 
<br/>
 
💡 **배열로 형변환할 때 제네릭 배열 생성 오류나 비검사 형변환 경고가 뜬다면?**

- **배열인 E[] 대신 컬렉션인 List\<E>를 사용하면 해결됨**

    → 코드가 조금 복잡해지고 성능이 나빠질 수 있지만, 타입 안정성과 상호운용성이 좋아짐
 
<br/>
 
ex. 생성자에서 컬렉션을 받는 Chooser 클래스

- 컬렉션 안의 원소 중 하나를 무작위로 선택해 반환하는 choose 메소드를 제공
- 생성자에 어떤 컬렉션을 넘기냐에 따라 이 클래스를 주사위판, 매직8볼, 몬테카를로 시뮬레이션용 데이터 소스 등으로 사용할 수 있음

```java
public class Chooser {
    private final Object[] choiceArray;
    
    public Chooser(Collection choices) {
        choiceArray = choices.toArray();
    }
    
    public Object choose() {
        Random rnd = ThreadLocalRandom.current();
        return choiceArray[rnd.nextInt(choiceArray.length)];
    }
}
```

- choose 메소드를 호출할 때마다 반환된 Object를 원하는 타입으로 형변환 해야함
    - 타입이 다른 원소가 들어있었다면 런타임에 형변환 오류가 날 것임
 
<br/>
 
**🔨 1. 제네릭으로 변경해보자**

```java
public class **Chooser<T>** {
    private final **T[]** choiceArray;
    
    public Chooser(Collection choices) {
        choiceArray = choices.toArray();
    }
    // choose 메소드는 그대로
}
```

- 이 클래스를 컴파일하면 다음과 같은 오류 메시지가 출력됨

    ```java
    error: incompatible types: Object[] cannot be converted to T[]
        choiceArray = choices.toArray();
                                      ^
      where T is a type-variable: T extends Object declared in class Chooser
    ```

    → Object배열을 T배열로 형변환하면 됨. but 이번엔 경고가 뜸

    ```java
    warning: [unchecked] unchecked cast
        choiceArray = (T[]) choices.toArray();
                                           ^
     required: T[], found: Object[]
     where T is a type-variable: T extends Object declared in class Chooser
    ```

    - T가 무슨 타입인지 알 수 없어 컴파일러는 이 형변환이 런타임에도 안전함을 보장할 수 없다는 메시지
    - 이 프로그램은 동작하지만 컴파일러가 안전을 보장하지 못함
    - 작성자가 안전한다고 확신한다면 주석을 남기고 애너테이션을 달아 경고를 숨겨도 되지만, 경고의 원인을 제거하는 편이 나음

    **→ 이러한 비검사 형변환 경고를 제거하려면 배열 대신 리스트를 쓰면 된다.**

<br/>

**🔨 2. 배열을 리스트로 변경하자**

```java
// 리스트 기반 Chooser 클래스	
public class Chooser<T> {
    private final List<T> choiceList;

    public Chooser(Collection<T> choices) {
        choiceList = **new ArrayList<>(choices);**
    }

    public T choose() {
        Random rnd = ThreadLocalRandom.current();
        return **choiceList.get(rnd.nextInt(choiceList.size()));**
    }
}
```

배열을 리스트로 변경하면 코드 양이 늘고, 조금 더 느리지만 런타임에 ClassCastException을 만날 일은 없게 된다.
 
<br/>
 
### 요약

> 배열과 제네릭에는 매우 다른 타입 규칙이 적용된다. <br/>
>배열은 공변이고 실체화되는 반면, 제네릭을 불공변이고 타입 정보가 소거된다, 그 결과 배열은 런타임에는 타입 안전하지만 컴파일타임에는 그렇지 않다. 제네릭은 반대기 때문에 둘을 섞어 쓰기란 쉽지 않다. 둘을 섞어 쓰다가 컴파일 오류나 경고를 만나면, 가장 먼저 배열을 리스트로 대체하는 방법을 적용해보자.
 
<br/>
 