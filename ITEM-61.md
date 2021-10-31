# 아이템 61. 박싱된 기본 타입보다는 기본 타입을 사용하라

<br/>
 
> 기본 타입 : int, double boolean ... <br/>
> 박싱된 기본 타입 : Integer, Double, Boolean ...
> 

<br/>
 
### 기본 타입 vs 박싱된 기본 타입

1. 기본 타입은 값만 가지고 있으나, 박싱된 기본 타입은 값에 더해 식별성이란 속성을 갖는다.
2. 기본 타입의 값은 항상 유효하나, 박싱된 기본 타입은 유효하지 않은 값, 즉 null을 가질 수 있다
3. 기본 타입이 박싱된 기본 타입보다 시간과 메모리 사용면에서 더 효율적이다

<br/>
 
ex. 

Integer 값을 오름차순으로 정렬하는 비교자

```java
Comparator<Integer> naturalOrder =
    (i, j) -> (i < j) ? -1 : (i == j ? 0 : 1);
```

- 실제로 테스트해봐도 잘 동작하지만 심각한 결함이 숨어있음
    - `naturalOrder.compare(new Integer(42), new Integer(42))`
    - 인스턴스 값이 같으므로 0을 출력해야하지만 1을 출력함
- 첫 번째 검사는 잘 작동함
    - i와 j가 참조하는 Integer 인스턴스가 기본 타입 값으로 변환됨
- **두 번째 검사에서는 *두 '객체의 참조'의 식별성을 검사*함**
    - 비교의 결과가 false기 때문에 1을 반환함
- **박싱된 기본 타입에 == 연산자를 사용하면 오류가 일어남**
    - 실무에서 기본 타입을 다루는 비교자가 필요하다면 Comparator.naturalOrder()를 사용할 것

<br/>
 
🔨 

지역 변수 2개를 두어 각각 박싱된 Integer매개변수의 값을 기본 타입 정수로 저장한 다음, 모든 비교를 기본 타입 변수로 수행해야 함

```java
Comparator<Integer> naturalOrder = (iBoxed, jBoxed) -> {
    int i = iBoxed, j = jBoxed;
    return i < j ? -1 : (i == j ? 0 : 1);
}
```

<br/>
 
ex.

```java
public class Unbelievable {
    static Integer i;

    public static void main(String[] args) {
        if(i == 42)
            System.out.println("Unbelievable!");
    }
}
```

- i == 42를 검사할 때 NullPointerException을 던짐
    - i의 초깃값이 null이기 때문
- **기본 타입과 박싱된 기본 타입을 혼용한 연산에서는 박싱된 기본 타입이 자동으로 언박싱 됨**
    - null 참조를 언박싱하면 NullPointerException이 발생

→ 간단히 i를 int로 선언해주면 해결됨

<br/>
 
ex.

```java
public static void main(String[] args) {
    Long sum = 0L;
    for (long i = 0; i <= Integer.MAX_VALUE; i++) }
        sum += i;
    }
    System.out.println(sum);
}
```

- 지역변수 sum을 박싱된 기본 타입으로 선언하여 느려짐
    - 박싱과 언박싱이 반복해서 일어나 성능이 매우 느려짐

<br/>
 
**💡 박싱된 기본 타입은 언제 써야 할까?**

1. 컬렉션의 원소, 키, 값으로 사용
    - 컬렉션은 기본 타입을 담을 수 없기에 박싱된 기본 타입을 써야 함
2. 매개변수화 타입이나 매개변수화 메소드의 타입 매개변수로 사용
3. 리플렉션을 통해 메소드를 호출할 때 사용

<br/>
 
### 요약

> 기본 타입과 박싱된 타입 중 하나를 선택해야 한다면 가능한 기본 타입을 사용하라.
기본 타입은 간단하고 빠르다. 오토박싱이 박싱된 기본 타입을 사용할 때의 번거로움을 줄여주지만, 그 위험까지 없애주지는 않는다. <br/> 
> 같은 연산에서 기본 타입과 박싱된 기본 타입을 혼용하면 언박싱이 이뤄지며, 언박싱 과정에서 NullPointerException을 던질 수 있다. <br/>
> 마지막으로, 기본 타입을 박싱하는 작업은 필요 없는 객체를 생성하는 부작용을 나을 수 있다.
>

<br/>
 