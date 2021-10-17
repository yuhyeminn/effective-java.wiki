# 아이템 52. 다중정의는 신중히 사용하라
 
<br/>
 
## 재정의와 다중정의
 
<br/>
 
**💡 재정의한 메소드는 동적으로 선택되고, 다중정의한 메소드는 정적으로 선택된다.**

```java
// [코드52-1]
public class CollectionClassifier {
    public static String classify(Set<?> s) {
        return "집합";
    }

    public static String classify(List<?> list) {
        return "집합";
    }

    public static String classify(Collection<?> c) {
        return "집합";
    }
    public static void main(String[] args){
        Collection<?>[] collections = {
            new HashSet<String>(),
            new ArrayList<BigInteger>(),
            new HashMap<String, String>().values()
        };
        
        for(Collection<?> c : collections)
            System.out.println(classify(c));
    }
}
```
 
<br/>
 
**💡 메소드를 재정의했다면, 해당 객체의 런타임 타입이 어떤 메소드를 호출할지의 기준이 된다.**

- 메소드를 재정의한 다음 '하위 클래스의 인스턴스'에서 그 메소드를 호출하면 재정의한 메소드가 실행됨
    - 컴파일타임에 그 인스턴스의 타입이 무엇이었는지는 상관없음

```java
class Wine {
    String name() {return "포도주";}
}

class SparklingWine extends Wine {
    @Override String name() {return "발포성 포도주";}
}

class Champagne extends SparklingWine {
    @Override String name() {return "샴페인";}
}

public class Overriding {
    public static void main(String[] args){
        List<Wine> wineList = List.of(
        new Wine(), new SparklingWine(), new Champagne());
        
        for(Wine wine : wineList){
            System.out,println(wine.name());
        }
    }
}
```

→ for문에서의 컴파일타임 타입이 모두 Wine인 것에 무관하게 항상 '가장 하위에서 정의한' 재정의 메소드가 실행된다.
 
<br/>
 
**💡 다중정의된 메소드 사이에서는 객체의 런타임 타입은 전혀 중요치 않다.**

선택은 컴파일타임에, 오직 매개변수의 컴파일타임 타입에 의해 이뤄진다.

- [코드52-1] 모든 classify 메소드를 하나로 합친 후 instanceof로 명시적으로 검사하면 Wine의 name메소드와 같은 동작을 할 수 있음
    
    ```java
    public static String classify(Collection<?> c) {
        return c instanceof Set ? "집합" :
               c instanceof List ? "리스트" : "그 외";
    }
    ```
    
- API 사용자가 매개변수를 넘기면서 어떤 다중정의 메소드가 호출될지 모른다면 프로그램이 오동작하기 쉬움
- 안전하고 보수적으로 가려면 **매개변수 수가 같은 다중정의는 만들지 말것**
    - **가변인수를 사용하는 메소드라면 다중정의를 아예 하지 말아야 함**
- 되도록 다중정의하는 대신 메소드 이름을 다르게 지을 것
    - ex. ObjectOutputStream의 write 메소드
    - 이 메소드의 변형을 다중정의가 아닌 writeBoolean, writeInt, writeLong과 같은 형식으로 모든 메소드에 다른 이름을 지어줌
 
<br/>
 
### 생성자의 다중정의

생성자는 이름을 다르게 지을 수 없기에 두 번째 생성자부터는 무조건 다중정의가 된다. 하지만 정적 팩토리라는 대안을 활용할 수 있는 경우가 많다.

여러 생성자가 같은 수의 매개변수를 받아야 하는 경우를 대비해 안전 대책을 배워보자.
 
<br/>
 
**💡 매개변수 중 하나 이상이 근본적으로 다르다면 헷갈릴 일이 없다.**

근본적으로 다르다는 건 두 타입의 값을 **서로 어느쪽으로든 형변환할 수 없다**는 뜻이다. 이 조건만 충족하면 어느 다중정의 메소드를 호출할지가 매개변수들의 런타임 타입만으로 결졍된다.

→ 컴파일타임 타입에 영향을 받지 않게 되고, 혼란을 주는 주된 원인이 사라진다.

→ int를 받는 생성자와 Collection을 받는 생성자가 있다면, 어떤 상황에서도 두 생성자 중 어느 것이 호출될지 헷갈릴 일은 없을 것이다.
 
<br/>
 
ex. 

```java
public class SetList {
    public static void main(String[] args){
        Set<Integer> set = new TreeSet<>();
        List<Integer> list = new ArrayList<>();
        
        for(int i=-3; i<3; i++){
            set.add(i);
            list.add(i);
        }
        
        for(int i=0; i<3; i++){
            set.remove(i);
            list.remove(i);
        }
        
        System.out.println(set + " " + list);
    }
}
```

> 예상 출력값 : "[-3, -2, -1] [-3, -2, -1]" <br/>
실제 출력값 : "[-3, -2, -1] [-2, 0, 2]"
> 
- Set에서는 음이 아닌 값을 제거하고, 리스트에서는 홀수를 제거함
- `set.remove(i)`의 시그니처는 remove(Object) 하나임
- 반면 `list.remove(i)`는 다중정의된 remove(int index)를 선택함
    - 지정한 인덱스의 원소를 제거하는 기능을 수행함
    - 오토언박싱으로 인해 생긴 해프닝
    
    → 인수를 Integer로 형변환하여 올바른 다중정의 메소드를 선택하게 하면 해결됨
     
<br/>
 

**💡 자바 언어에 제네릭과 오토박싱을 더한 결과 List 인터페이스가 취약해졌다.**

List<E> 인터페이스는 remove(Object)와 remove(int)를 다중정의했다. 

자바4까지의 List에서는 Object와 int가 근본적으로 달라 문제가 없었지만, 제네릭과 오토박싱이 등장하면서 두 매개변수가 더는 근본적으로 다르지 않게 되었다.

**→ 다중정의시 주의를 기울여야 한다!**
 
<br/>
 
**💡 람다와 메소드 참조 역시 다중정의 시의 혼란을 키웠다.**

```java
// 1번. Thread의 생성자 호출
new Thread(System.out::println).start();

// 2번. ExecutorService의 submit 메소드 호출
ExecutorService exec = Executors.newCachedThreadPool();
exec.submit(System.out::println);
```

- 넘겨진 인수가 같고, 양쪽 모두 Runnable을 받는 형제 메소드를 다중정의하는데 **2번만 컴파일 오류가 남**
    - submit 다중정의 메소드 중에 Callable<T>를 받는 메소드가 있기 때문
    - printlnt이 void를 반환하니 Callable과 헷갈릴 리가 없다고 생각할 수도 있지만 다중정의 해소는 이렇게 동작하지 않음
    - 다중정의 해소(resolution) : 적절한 다중정의 메소드를 찾는 알고리즘
- System.out::println은 **부정확한 메소드 참조(inexact method reference)**
    - 암시적 타입 람다식이나 부정확한 메소드 참조 같은 인수 표현식은 목표 타입이 선택되기 전에는 그 의미가 정해지지 않음
    - 그로인해 적용성 테스트(applicability test)때 무시됨

**→ 다중정의된 메소드들이 함수형 인터페이스를 인수로 받을 때, 서로 다른 함수형 인터페이스라도 인수 위치가 같으면 혼란이 생긴다.**

→ 서로 다른 함수형 인터페이스라도 서로 근본적으로 다르지 않다.

- Object 외의 클래스 타입과 배열 타입은 근본적으로 다름
- Serializable과 Cloneable 외의 인터페이스 타입과 배열 타입도 근본적으로 다름
- String과 Throwable처럼 상위/하위 관계가 아닌 두 클래스는 '관련 없다(unrelated)' 라고 함
 
<br/>
 
**💡 이미 만들어진 클래스가 끼어들면 위의 지침을 어기고싶을 때도 있을 것이다.**

ex. String의 contentEquals(StringBuffer)

- 자바 5에서 StringBuffer, StringBuilder, String, CharBuffer 등의 비슷한 부류의 타입을 위한 공통 인터페이스로 CharSequence가 등장함
- 그 결과 String에도 CharSequence를 받은 contentEquals가 다중정의 됨
    - but, 두 메소드는 완전히 같은 작업을 수행하기 때문에 해로울 건 없음
    - 이런 경우 인수를 포워드하여 두 메소드가 동일한 일을 하도록 보장함
    
    ```java
    public boolean contentEquals(StringBuffer sb) {
        return contentEquals((CharSequence) sb);
    }
    ```
     
<br/>
 

### 요약

> 프로그래밍 언어가 다중정의를 허용한다고 해서 다중정의를 꼭 활용하란 뜻은 아니다. 일반적으로 매개변수 수가 같을 때는 다중정의를 피하는 게 좋다.
상황에 따라 헷갈릴 만한 매개변수는 형변환하여 정확한 다중정의 메소드가 선택되도록 해야 한다.
이것이 불가능하면, 예컨대 기존 클래스를 수정해 새로운 인터페이스를 구현해야 할 때는 같은 객체를 입력받는 다중정의 메소드들이 모두 동일하게 동작하도록 만들어야 한다.
>
 
<br/>
 