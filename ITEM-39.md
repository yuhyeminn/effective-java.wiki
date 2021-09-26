# 아이템 39. 명명 패턴보다 애너테이션을 사용하라
 
<br/>
 
### 명명패턴

- 전통적으로 도구나 프레임워크가 특별히 다뤄야 할 프로그램 요소에는 명명 패턴을 적용해 옴
    - 테스트 프레임워크인 JUnit은 버전 3까지 테스트 메소드 이름을 test로 시작하게끔 함
**- 오타가 나면 안됨**
    - 실수로 tsetSafetyOverride로 지으면 JUnit3은 이 메소드를 무시하고 지나침
**- 올바른 프로그램 요소에서만 사용되리라 보증할 방법이 없음**
    - 메소드가 아닌 클래스 이름을 TestSafetyMechanisms로 지어 던져도 JUnit은 클래스 이름엔 관심이 없어 전혀 수형되지 않음
**- 프로그램 요소를 매개변수로 전달할 마땅한 방법이 없음**
    - 특정 예외를 던져야만 성공하는 테스트가 있을 때, 기대 예외 타입을 테스트에 매개변수로 전달해야 하는 상황에서 예외의 이름을 테스트 메소드 이름에 덧붙이는 방법을 사용한다면?
    - 컴파일러는 메소드 이름에 덧붙인 문자열이 예외를 가르키는지 알 도리가 없으며, 테스트를 실행하기 전에는 그런 이름의 클래스가 존재하는지 혹은 예외가 맞는지조차 알 수 없음
 
<br/>
 
_**→ 애너테이션이 이 모든 문제를 해결해주는 멋진 개념으로, JUnit도 버전 4부터 전면 도입하였다.**_
 
<br/>
 
### 애너테이션

애너테이션의 동작 방식을 보여주고자 작은 테스트 프레임워크을 제작해보자.
 
<br/>
 
💡 **Test라는 이름의 애너테이션 정의**

```java
import java.lang.annotation.*;

/**
 * 테스트 메소드임을 선언하는 애너테이션이다.
 * 매개변수 없는 정적 메소드 전용이다.
 */
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface Test {
}
```

- `@Retention(RetentionPolicy.RUNTIME)` 메타 애너테이션
    - @Test가 런타임에도 유지되어야 한다는 표시
    - 이 애너테이션을 생략하면 테스트 도구는 @Test를 인식할 수 없음
- `@Target(ElementType.METHOD)` 메타애너테이션
    - @Test가 반드시 메소드 선언에서만 사용돼야 한다고 알려줌
    - 즉, 클래스 선언, 필드 선언 등 다른 프로그램 요소에는 달 수 없음
- 메소드 주석의 '매개변수 없는 정적 메소드 전용이다'라는 제약
    - 컴파일러가 강제할 수 있으면 좋겠지만, 그렇게 하려면 적절한 애너테이션 처리기를 구현해야 함 (javax.annotation.processing API 문서 참고)
    - 적절한 애너테이션 처리기 없이 인스턴스 메소드나 매개변수가 있는 메소드에 달면 컴파일은 잘 되겠지만 테스트 도구를 실행할 때 문제가 됨
 
<br/>
 
💡 **@Test를 실제 적용한 모습**

- 이와 같은 애너테이션을 '아무 매개변수 없이 단순히 대상에 마킹한다' 는 뜻에서 `마커(marker) 애너테이션`이라 함
- 이 애너테이션을 사용하면 프로그래머가 Test 이름에 오타를 내거나 메소드 선언 외의 프로그램 요소에 달면 컴파일 오류를 내줌

```java
public class Sample {
    @Test public static void m1() { }  // 성공해야 함
    public static void m2() { }
    @Test public static void m3() {    // 실패해야 함
        throw new RuntimeException("실패");
    }
    public static void m4() { }
    @Test public void m5() { }         // 잘못 사용한 예 : 정적 메소드가 아님
    public static void m6() { }
    @Test public static void m7() {    // 실패해야 함
        throw new RuntimeException("실패");
    }
    public static void m8() { }
}
```

- 총 4개 테스트 메소드 중 1개는 성공, 2개는 실패, 1개는 잘못 사용함
    - m3와 m7는 예외를 던지고, m1과 m5는 그렇지 않음
    - m5는 인스턴스 메소드이므로 @Test를 잘못 사용한 경우임
- @Test가 Sample 클래스의 의미에 직접적인 영향을 주지는 않음
    - 대상 코드의 의미는 그대로 둔 채 그 애너테이션에 관심 있는 도구에서 특별한 처리를 할 기회를 줌
 
<br/>
 
**💡 마커 애너테이션을 처리하는 프로그램 - RunTests**

이 테스트 러너는 명령줄로부터 완전 정규화된 클래스 이름을 받아, 그 클래스에서 @Test 애너테이션이 달린 메소드를 차례로 호출한다.

```java
import java.lang.reflect.*;

public class RunTests {
    public static void main(String[] args) thorws Exception {
        int tests = 0;
        int passed = 0;
        Class<?> testClass = Class.forName(args[0]);
        for(Method m : testClass.getDeclaredMethods()) {
            if(m.isAnnotationPresent(Test.class)) {
                tests++;
                try {
                    m.invoke(null);
                    passed++;
                } catch (InvocationTargetException wrappedExc) {
                    Throwable exc = wrappedExc.getCause();
                    System.out.println(m + "실패: " + exc);
                } catch (Exception exc) {
                    System.out.println("잘못 사용한 @Test: " + m);
                }
            }
        }
        System.out.printf("성공: %d, 실패: %d%n", passed, test - passed);
    }
}
```

- `isAnnotationPresent` 가 실행할 메소드를 찾아주는 메소드
    - 테스트 메소드가 예외를 던지면 리플렉션 메커니즘이 InvocationTargetException으로 감싸서 다시 던짐
- 이 프로그램은 InvocationTargetException을 잡아 원래 예외에 담긴 실패 정보를 추출(getCause)해 출력함
- 그 외의 예외가 발생한다면 @Test 애너테이션을 잘못 사용한 것
    - 두번째 catch 블록에서 이런 예외를 잡아 적절한 오류 메시지를 출력함
 
<br/>
 
**💡 특정 예외를 던져야만 성공하는 테스트를 지원하도록 해보자.**

```java
import java.lang.annotation.*;

/**
 * 명시한 예외를 던져야만 성공하는 테스트 메소드용 애너테이션
 */
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface ExceptionTest {
    Class<? extends Throwable> value();
}
```

- Class<? extends Throwable>
    - Throwable을 확장한 클래스의 Class 객체
    - 모든 예외 타입을 다 수용함
    - 한정적 타입 토큰의 또 하나의 활용 사례
    - class 리터럴은 애너테이션 매개변수의 값으로 사용됨
- 이 애너테이션을 사용한 프로그램

    ```java
    public class Sample2 {
        @ExceptionTest(ArithmeticException.class)
        public static void m1() {   // 성공해야 함
            int i = 0;
            i = i / i;
        }
        @ExceptionTest(ArithmeticException.class)
        public static void m2() {   // 실패해야 함 (다른 예외 발생)
            int[] a = new int[0];
            int i = a[i];
        }
        @ExceptionTest(ArithmeticException.class)
        public static void m3() { } // 실패해야 함 (예외가 발생하지 않음)
    }
    ```

- 이 애너테이션을 다룰 수 있도록 테스트 도구를 수정

    RunTests의 main 메소드를 다음처럼 수정하면 됨

    ```java
    if(m.isAnnotationPresent(Test.class)) {
        tests++;
        try {
            m.invoke(null);
            System.out.printf("테스트 %s 실패: 예외를 던지지 않음%n", m);
        } catch (InvocationTargetException wrappedExc) {
            Throwable exc = wrappedExc.getCause();
            Class<? extends Throwable> excType = 
                m.getAnnotation(ExceptionTest.class).value;
            if(excType.isInstance(exc)){
                passed++;
            }else {
                System.out.printf(
                    "테스트 %s 실패: 기대한 예외 %s, 발생한 예외 %s%n", m, 
                    excType.getName(), exc);
            }
        } catch (Exception exc) {
            System.out.println("잘못 사용한 @ExceptionTest: " + m);
        }
    }
    ```

    - 애너테이션 매개변수의 값을 추출하여 테스트 메소드가 올바른 예외를 던지는지 확인함
    - 형변환 코드가 없어 ClassCastException 걱정은 없음
    - 테스트 프로그램이 문제 없이 컴파일되면 애너테이션 매개변수가 가리키는 예외가 올바른 타입이라는 뜻
    - 해당 예외 클래스 파일이 컴파일 타임에 존재했으니 런타임에 존재하지 않다면, 테스트 러너가 TypeNotPresentException을 던질 것
 
<br/>
 
**💡 @ExceptionTest 애너테이션의 매개변수 타입을 Class 객체의 배열로 수정해보자.**

- 예외를 여러 개 명시하고 그 중 하나가 발생하면 성공하도록 만드는 것임
    - 애너테이션 메커니즘에는 이런 쓰임에 유용한 기능이 기본으로 들어있음

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface ExceptionTest {
    Class<? extends Throwable>[] value();
}
```

- 배열 매개변수를 받는 애너테이션용 문법은 아주 유연함
    - 앞의 @ExceptionTest들도 모두 수정 없이 수용함
- 애너테이션 사용
원소가 여럿인 배열을 지정할 때는 다음과 같이 원소들을 중괄호로 감싸고, 쉼표로 구분해주기만 하면 됨

    ```java
    @ExceptionTest({indexOutOfBoundsException.class, NullPointerException.class })
    public static void doublyBad() {
        List<String> list = new ArrayList<>();

        // 자바 API 명세에 따르면 다음 메소드는 IndexOutBoundsException이나 
        // NullPointerException을 던질 수 있음
        list.addAll(5, null);
    }
    ```

- 이 새로운 @ExceptionTest를 지원하도록 테스트 러너 수정

    ```java
    if(m.isAnnotationPresent(Test.class)) {
        tests++;
        try {
            m.invoke(null);
            System.out.printf("테스트 %s 실패: 예외를 던지지 않음%n", m);
        } catch (InvocationTargetException wrappedExc) {
            Throwable exc = wrappedExc.getCause();
            int oldPassed = passed;
            Class<? extends Throwable>[] excType = 
                m.getAnnotation(ExceptionTest.class).value();
           for(Class<? extends Throwable> excType : excTypes){
               if(excType.isInstance(exc)) {
                   passed++;
                   break;
               }
           }
            if(passed == oldPassed)
                System.out.printf("테스트 %s 실패: %s %n", m, exc)
    }
    ```
 
<br/>
 
### @Repeatable 메타애너테이션

자바 8에서는 배열 매개변수를 사용하는 대신 **애너테이션에 @Repeatable 메타애너테이션을 달아 여러 개의 값을 받는 애너테이션을 만들 수 있다**. @Repeatable을 단 애너테이션은 하나의 프로그램 요소에 여러 번 달 수 있으며 다음과 같이 주의할 점이 있다.
 
<br/>
 
1. **@Repeatable을 단 애너테이션을 반환하는 '컨테이너 애너테이션'을 하나 더 정의하고, @Repeatable에 이 컨테이너 애너테이션의 class 객체를 매개변수로 전달해야 함**
2. 컨테이너 애너테이션은 **내부 애너테이션 타입의 배열을 반환하는 value 메소드를 정의해야 함**
3. 컨테이너 애너테이션 타입에는 **적절한 보존 정책(@Retention)과 적용 대상(@Target)을 명시해야 함**
    - 그렇지 않다면 컴파일 되지 않음

<br/>

```java
// 반복 가능한 애너테이션
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
@Repeatable(ExceptionTestContainer.class)
public @interface ExceptionTest {
    Class<? extends Throwable> value();
}

// 컨테이너 애너테이션
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface ExceptionTestContainer {
    ExceptionTest[] value();
}
```

```java
// 반복 가능 애너테이션 적용
@ExceptionTest (IndexOutOfBoundsException.class)
@ExceptionTest (NullPointerException.class)
public static void doublyBad() {...}
```
 
<br/>
 
**💡 반복 가능 애너테이션을 처리할 때 주의할 점**

- 반복 가능 애너테이션을 여러 개 달면, 하나만 달았을 때와 구분하기 위해 해당 '컨테이너' 애너테이션 타입이 적용됨
- getAnnotationsByType 메소드는 이 둘을 구분하지 않지만, isAnnotationPresent 메소드는 둘을 명확히 구분함
    - 반복 가능 애너테이션을 여러 번 단 다음 isAnnotationPresent로 반복 가능 애너테이션이 달렸는지 검사하면 "그렇지 않다"라고 알려줌
    - isAnnotationPresent로 컨테이너 애너테이션이 달렸는지 검사한다면, 반복 가능 애너테이션을 한번만 단 메소드를 무시하고 지나침

    → 달려 있는 수와 상관 없이 모두 검사하려면 둘을 따로따로 확인 해야 함

```java
// Runtest 프로그램 일부를 다음과 같이 수정
if(m.isAnnotationPresent(ExceptionTest.class) 
  || m.isAnnotationPresent(ExceptionTestContainer.class)) {
    tests++;
    
    try{
        m.invoke(null);
        System.out.printf("테스트 %s 실패: 예외를 던지지 않음%n", m);
    } catch (Throwable wrappedExc) {
        Throwable exc = wrappedExc.getCause();
        int oldPassed = passed;
        ExceptionTest[] excTests = m.getAnnotationsByType(ExceptionTest.class);
        for(ExceptionTest excTest : excTests) {
            if(excTest.value().isInstance(exc)){
                passed++;
                break;
            }
        }
        if(passed == oldPassed)
            System.out.printf("테스트 %s 실패: %s %n", m, exc);
    }
}
```
 
<br/>
 
### 요약

> 다른 프로그래머가 소스코드에 추가 정보를 제공할 수 있는 도구를 만드는 일을 한다면 적당한 애너테이션 타입도 함께 정의해 제공하자. 애너테이션으로 할 수 있는 일을 명명 패턴으로 처리할 이유는 없다. <br/>
>일반 프로그래머가 애너테이션 타입을 직접 정의할 일은 거의 없지만, 자바 프로그래머라면 예외 없이 자바가 제공하는 애너테이션 타입들은 사용해야 한다.<br/>
>
>반복 가능 애너테이션 방식으로 코드의 가독성을 높일 수 있다면 이 방식을 사용하자. 하지만 애너테이션을 선언하고 이를 처리하는 부분에서 코드 양이 늘어나며, 특히 처리 코드가 복잡해져 오류가 날 가능성이 커짐을 명심하자.
 
<br/>
 