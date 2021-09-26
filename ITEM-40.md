# 아이템 40. @Override 애너테이션을 일관되게 사용하라
 
<br/>
 
### @Override

> 자바가 기본으로 제공하는 애너테이션 중 보통의 프로그래머에게 가장 중요한 것은 @Override일 것이다. @Override는 메소드 선언에만 달 수 있으며, 이 애너테이션이 달렸다는 것은 상위 타입의 메소드를 재정의했음을 뜻한다. 이 애너테이션을 일관되게 사용하면 여러 가지 악명 높은 버그들을 예방해준다.
 
<br/>
 
ex. 영어 알파벳 2개로 구성된 무자열을 표현 - 바이그램

```java
 public class Bigram {
    private final char first;
    private final char second;
    
    public Bigram(char first, char second) {
        this.first = first;
        this.second = second;
    }
    public boolean equals(Bigram b) {
        return b.first == first && b.second == second;
    }
    public int hashCode() {
        return 31 * first + second;
    }
    
    public static void main(String[] args) {
        Set<Bigram> s = new HashSet<>();
        for(int i = 0; i< 10; i++){
            for(char ch='a'; ch<='z';ch++){
                s.add(new Bigram(ch, ch));
            }
        }
        System.out.println(s.size());
    }
}
```

- 결과가 26이 출력되어야하지만 260이 출력됨
- equals를 `재정의(overriding)` 한 것이 아니라 `다중정의(overloading)` 을 함
    - Object의 equals를 재정의하려면 매개변수 타입을 Object로 해야 함
    - 새로 정의된 equals는 ==와 같이 객체 식별성만 판단하기 때문에 같은 소문자를 소유한 바이그램 10개 각각이 서로 다른 객체로 인식되어 260을 출력하게 된 것
- 이러한 오류를 컴파일러가 찾아낼 수 있게 하려면 **@Override를 달아 Object.equals를 재정의한다는 의도를 명시**해야 함

    ```java
    @Override public boolean equals(Bigram b) {
        return b.first == first && b.second == second;
    }
    ```

    다시 컴파일하면 다음의 컴파일 오류로 잘못한 부분을 명확히 알려줌

    ```java
    method does not override or implement a method
    from a supertype
        @Override public boolean equals(Bigram b) {
        ^
    ```

    ```java
    // 올바르게 수정한 equals
    @Override public boolean equals(Object o) {
        if(!(o instanceof Bigram))
            return false;
        Bigram b = (Bigram) o;
        return b.first == first && b.second == second;
    ```
 
<br/>
 
**→ 상위 클래스의 메소드를 재정의하려는 모든 메소드에 @Override 애너테이션을 달자.**

- 예외는 한가지 뿐
    - 구체 클래스에서 상위 클래스의 추상 메소드를 재정의할 때는 굳이 @Override를 달지 않아도 됨
    - 구체 클래스인데 아직 구현하지 않은 추상 메소드가 남아있다면 컴파일러가 알려주기 때문
 
<br/>
 
**💡 @Override는 클래스뿐 아니라 인터페이스의 메소드를 재정의할 때도 사용할 수 있다.**

- 디폴트 메소드를 지원하기 시작하면서, 인터페이스 메소드를 구현한 메소드에도 Override를 다는 습관을 들이면 시그니처가 올바른지 확신할 수 있음
- 구현하려는 인터페이스에 디폴트 메소드가 없음을 안다면 이를 구현한 메소드에서는 애너테이션을 생략해 코드를 좀 더 깔끔히 유지해도 좋음
- but, **추상 클래스나 인터페이스에서는 상위 클래스나 상위 인터페이스의 메소드를 재정의하는 모든 메소드에 @Override를 다는 것이 좋음**
    - ex. Set 인터페이스는 Collection 인터페이스를 확장했지만 새로 추가한 메소드는 없기 때문에 모든 메소드 선언에 @Override를 달아 실수로 추가한 메소드가 없음을 보장함
 
<br/>
 
### 요약

> 재정의한 모든 메소드에 @Override 애너테이션을 의식적으로 달면 실수했을 때 컴파일러가 바로 알려줄 것이다. 예외는 한 가지뿐이다. 구체 클래스에서 상위 클래스의 추상 메소드를 재정의한 경우엔 이 애너테이션을 달지 않아도 된다(단다고 해서 해로울 것도 없다).
 
<br/>
 