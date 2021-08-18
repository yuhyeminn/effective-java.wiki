# 아이템 25. 톱레벨 클래스는 한 파일에 하나만 담으라
 
<br/>
 
💡 **소스 파일 하나에 톱레벨 클래스를 여러 개 선언한다면 ?**

- 자바 컴파일러는 불평하지 않음
- but, 아무런 득도 없고 심각한 위험을 감수해야 하는 행위임
- **한 클래스를 여러가지로 정의하게 되는 문제 발생**
    - 그 중 어느것을 사용할 지는 **어느 소스파일을 먼저 컴파일하느냐에 따라 달라지기 때문**
 
<br/>
 
ex.

```java
public class Main {
    public static void main(String[] args) {
        System.out.println(Utensil.NAME + Dessert.Name);
    }
}
```

```java
// Utensil과 Dessert가 한 파일(Utensil.java)에 정의되어있다
class Utensil {
    static final String NAME = "pan";
}

class Dessert {
    static final String NAME = "cake";
}
```

Main을 실행한다면 "pancake"가 출력된다. 

다음은 우연히 똑같은 두 클래스를 담은 Dessert.java를 만들었다고 해보자.

```java
// Utensil과 Dessert가 한 파일(Dessert.java)에 정의되어있다
class Utensil {
    static final String NAME = "pot";
}

class Dessert {
    static final String NAME = "pie";
}
```

- **`javac Main.java Dessert.java` 명령으로 컴파일할 경우**
    - 컴파일 오류가 나고 Utensil과 Dessert 클래스를 중복 정의했다고 알려줄 것
    - 컴파일러는 Main.java를 컴파일하고, 그 안에서 Utensil 참조를 만나면 Utensil.java를 살펴 두 클래스를 찾아냄
    - 그런 다음 두 번째 명령줄 인수로 넘어온 Dessert.java를 처리하려 할 때 같은 클래스가 정의되어 있음을 알게된다.
- **`javac Main.java` 나 `javac Main.java Utensil.java` 명령으로 컴파일할 경우**
    - Dessert.java 파일을 작성하기 전처럼 "pancake"를 출력함
- **`javac Dessert.java Main.java` 명령으로 컴파일할 경우**
    - "potpie" 출력

**→ 어느 소스 파일을 먼저 건네느냐에 따라 동작이 달라지므로 반드시 바로잡아야 함**
 
<br/>
 
**💡 해결책**

단순히 **톱레벨 클래스들을 서로 다른 소스파일로 분리하면 그만**이다.

- 여러 톱레벨 클래스를 한 파일에 담고 싶다면 **정적 멤버 클래스를 사용**하는 방법을 사용할 것

    ```java
    public class Test {
        public static void main(String[] args) {
            System.out.println(Utensil.NAME + Dessert.NAME);
        }

        private static class Utensil {
            static final String NAME = "pan";
        }

        private static class Dessert {
            static final String NAME = "cake";
        }
    }
    ```
 
<br/>
 
### 요약

> 소스 파일 하나에는 반드시 톱레벨 클래스를 하나만 담자.

<br/>
 