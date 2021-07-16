# 아이템 5. 자원을 직접 명시하지 말고 의존 객체 주입을 사용하라
 

<br/> 
 
 
많은 클래스가 하나 이상의 자원에 의존한다. 예를들어 맞춤법 검사기는 사전(dictionary)에 의존하는데, 이런 클래스를 정적 유틸리티나 싱글턴으로 구현한다면 **자원 사용에 유연하지 않고 테스트하기 어려워진다.**

- *정적 유틸리티로 구현할 경우*

```java
// 정적 유틸리티를 잘못 사용한 예
public class SpellChecker{
	  private static final Lexicon dictionary = ...;
    
    private SpellChecker() {} // 객체 생성 방지
   
    public static boolean isValid(String word) {...}
    public static List<String> suggestions(String tyop) {...}
}
```

- *싱글턴으로 구현할 경우*

```java
// 싱글턴을 잘못 사용한 예
public class SpellChecker{
	  private final Lexicon dictionary = ...;
    
    private SpellChecker() {} // 객체 생성 방지
    public static SpellChecker INSTANCE = new SpellChecker(...);
   
    public boolean isValid(String word) {...}
    public List<String> suggestions(String tyop) {...}
}
```

여러 사전을 사용할 수 있게 하기 위해 final 한정자를 제거하고 다른 사전으로 교체하는 메서드를 추가할 수 있지만, 이 방식은 어색하고 오류를 내기 쉬우며 멀티스레드 환경에서는 사용할 수 없다.

**즉, 사용하는 자원에 따라 동작이 달라지는 클래스에는 정적 유틸리티 클래스나 싱글턴 방식이 적합하지 않다.**
 

<br/> 
 
 
## 의존 객체 주입 패턴

`클래스(SpellChecker)`는 여러 자원 인스턴스를 지원해야하고, 클라이언트가 원하는 `자원(dictionary)`을 사용해야 한다. 

→ `의존 객체 주입(인스턴스를 생성할 때 생성자에 필요한 자원을 넘겨주는 방식)`을 사용

```java
public class SpellChecker{
    private final Lexicon dictionary;
    
    public SpellChecker(Lexion dictionary){
        this.dictionary = Objects.requireNonNull(dictionary);
    }
    
    public boolean isValid(String word){...}
    public List<String> suggestions(String typo) {...}
}
```

- 의존 객체 주입 패턴은 자원이 몇 개든 의존관계가 어떻게 되든 상관없이 잘 작동한다
- 불변을 보장하기 때문에 여러 클라이언트가 의존 객체들을 안심하고 공유할 수 있다
- 생성자, 정적 팩터리, 빌더 모두에 똑같이 응용할 수 있다
- 유연성과 테스트 용이성이 개선된다
    - But, 의존성이 수천개나 되는 대형 프로젝트에서는 코드를 어지럽게 만든다
    - 의존 객체 주입 프레임워크(`Dagger`, `Guice`, `Spring`  등)를 사용하면 어질러짐을 해소할 수 있다
 

<br/> 
 
 
## 팩터리 메서드 패턴(Factory Method Pattern)

- 의존 객체 주입 패턴의 변형으로, 생성자에 자원 팩터리를 넘겨주는 방식
    - `팩터리(factory)` 란?
        - 호출할 때마다 특정 타입의 인스턴스를 반복해서 만들어 주는 객체
        - 자바 8의 `Supplier<T>` 인터페이스가 팩터리를 표현한 완벽한 예
- Supplier<T>를 입력으로 받는 메서드는 `한정적 와일드 카드 타입(bounded wildcard type)`을 사용해 팩터리의 타입 매개변수를 제한해야 함
- 클라이언트는 자신이 명시한 타입의 하위 타입이라면 무엇이든 생성할 수 있는 팩터리를 넘길 수 있다
- ex. 클라이언트가 제공한 팩터리가 생성한 타일들로 구성된 모자이크를 만드는 메서드

    ```java
    Mosaic create(Supplier<? extends Tile> tileFactory) {...}
    ```
 

<br/> 
 
 
### 요약


클래스가 내부적으로 하나 이상의 자원에 의존하고, 그 자원이 클래스 동작에 영향을 준다면 싱글턴과 정적 유틸리티 클래스는 사용하지 않는 것이 좋음<br/> 
#### → `의존 객체 주입`으로 **필요한 자원을 생성자에 넘겨줌**으로써 **클래스의 유연성, 재사용성, 테스트 용이성을 개선**
 

<br/> 
 
 