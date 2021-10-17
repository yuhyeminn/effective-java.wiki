# 아이템 56. 공개된 API 요소에는 항상 문서화 주석을 작성하라
 
<br/>
 
### 문서화 주석(doc comment)

자바에서는 자바독(Javadoc)이라는 유틸리티가 소스코드 파일에서 문서화 주석(doc comment : 자바독 주석)이라는 특수한 형태로 기술된 설명을 추려 API 문서를 변환해준다.

- 작성 규칙은 공식 언어 명세에 속하진 않지만 업계 표준 API라 할 수 있음
- [문서화 주석 작성법] 웹페이지에 기술되어 있음
- 자바 버전이 올라가며 추가된 중요한 자바독 태그
    - `@literal` `@code` `@implSpec` `@index`
 
<br/>
 
**💡 API를 올바로 문서화하려면 공개된 모든 클래스, 인터페이스, 메소드, 필드 선언에 문서화 주석을 달아야 한다.**

- 직렬화할 수 있는 클래스라면 직렬화 형태에 관해서도 적어야 함
- 문서화 주석이 없다면 자바독도 그저 공개 API 요소들의 선언만 나열해주는게 전부
- 문서가 잘 갖춰지지 않은 API는 쓰기 헷갈려 오류의 원인이 되기 쉬움
- 기본 생성자에는 문서화 주석을 달 방법이 없음
    - 공개 클래스는 절대 기본 생성자를 사용하면 안됨
- 유지보수까지 고려하면 대다수의 공개되지 않은 클래스, 인터페이스, 생성자, 메소드, 필드에도 문서화 주석을 달아야 함
 
<br/>
 
### 메소드용 문서화 주석
 
<br/>
 
**💡 메소드용 문서화 주석에는 해당 메소드와 클라이언트 사이의 규약을 명료하게 기술해야 한다.**

- 상속용으로 설계된 클래스의 메소드가 아니라면 **무엇을 하는 메소드인지 기술**해야 함
- 클라이언트가 해당 메소드를 호출하기 위한 **전제조건(precondition)**을 모두 나열해야 함
    - 일반적으로 @throws 태그로 비검사 예외를 선언하여 암시적으로 기술
    - @param 태그를 이용해 그 조건에 영향받는 매개변수에 기술할 수도 있음
- 메소드가 성공적으로 수행된 후에 만족해야 하는 **사후조건(postcondition)**도 모두 나열해야 함
- 부작용도 문서화해야 함
    - 사후조건으로 명확히 나타나지는 않지만 시스템의 상태에 어떠한 변화를 가져오는 것
    - 예를들어 백그라운드 스레드를 시작시키는 메소드라면 그 사실을 문서에 밝혀야 함

- 메소드 계약을 완벽히 기술하려면 **모든 매개변수에 @param 태그**를, **반환타입이 void가 아니라면 @return 태그**를, **발생할 가능성이 있는 모든 예외에 @throws 태그**를 달아야 함
- 관례상 @param 태그와 @return 태그의 설명은 해당 매개변수가 뜻하는 값이나 반환값을 설명하는 명사구를 씀
    - 드물게는 명사구 대신 산술 표현식을 쓰기도 함 (ex. BigInteger)
- throws 태그의 설명은 if로 시작해 해당 예외를 던지는 조건을 설명하는 절이 뒤따름
- 관례상 @param, @return, @throws 태그의 설명에는 마침표를 붙이지 않음
 
<br/>
 
**💡 규칙을 모두 반영한 문서화 주석의 예**

```java
/**
 * Returns the element at the specified position in this list.
 *
 * <p>This method is <i>not</i> guaranteed to run in constant time. 
 * In some implementations it may run in time proportional 
 * to the element position
 *
 * @param index index of the element to return; must be
 *        non-negative and less than the size of this lis
 * @return the element at the specified position in this list
 * @throws IndexOutOfBoundsException if the index is out of range
 *         ({@code index < 0 || index >= this.size()})
 */
E get(int index);
```

- HTML 태그
    - 자바독 유틸리티는 문서화 주석을 HTML로 변환하므로 최종 문서에 반영됨
- {@code} 태그
    - 태그에 감싼 내용을 코드용 폰트로 렌더링 함
    - 태그로 감싼 내용에 포함된 HTML 요소나 다른 자바독 태그를 무시함
- 문서화 주석에 여러 줄로 된 코드 예시를 넣으려면 {@code}를 다시 \<pre>로 감싸면 됨
    - 이렇게 하면 HTML의 탈출 메타문자를 쓰지 않아도 코드 줄바꿈이 그대로 유지됨
    - 단, @ 기호에는 무조건 탈출문자를 붙여야 하니 문서화 주석 안의 코드에서 애너테이션을 사용한다면 주의할 것
- "this list"
    - 관례상 인스턴스 메소드의 문서화 주석에 쓰인 "this"는 호출된 메소드가 자리하는 객체를 가리킴
 
<br/>
 
---
 
<br/>
 
**💡 @implSpec** 

**클래스를 상속용으로 설계할 때는 자기사용 패턴에 대해서도 문서에 남겨야 한다.** 자기사용 패턴은 자바 8에 추가된 @implSpec 태그로 문서화 한다.

- @implSpec 주석은 해당 메소드와 하위 클래스 사이의 계약을 설명함
    - 일반적인 문서화 주석은 해당 메소드와 클라이언트 사이의 계약을 설명함
- 하위 클래스들이 그 메소드를 상속하거나 super 키워드를 이용해 호출할 때, 그 메소드가 어떻게 동작하는지를 명확히 인지하고 사용하도록 해줌

```java
/**
 * Returns true if this collection is empty.
 * 
 * @implSpec
 * This implementation returns {@code this.size() == 0}.
 *
 * @return true if this collection is empty
 */
public boolean isEmpty() { ... }
```

- 자바 11까지도 자바독 명령줄에서 `-tag "implSpec:a:Implementation Require ments:"` 스위치를 켜주지 않으면 @implSpec 태그를 무시해버림
 
<br/>
 
**💡 {@literal}**

API 설명에 <, >, & 등의 HTML 메타문자를 포함시키려면 {@literal} 태그로 감싸면 된다. 이 태그는 HTML 마크업이나 자바독 태그를 무시하게 해준다. {@code}태그와 비슷하지만 코드 폰트로 렌더링하지는 않는다.

```java
* A geometric series converges if {@literal |r| < 1}.
```

- '<' 기호만 감싸도 되지만, 그렇게 하면 가독성이 떨어짐
    - 문서화 주석은 코드에서건 변환된 API 문서에서건 읽기 쉬워야 함
    - 양쪽을 만족하지 못한다면 API 문서에서의 가독성을 우선하자
 
<br/>
 
**💡 각 문서화 주석의 첫번째 문장은 해당 요소의 요약 설명(summary description)으로 간주된다.**

요약 설명은 반드시 대상의 기능을 고유하게 기술해야 한다. **한 클래스(혹은 인터페이스) 안에서 요약 설명이 똑같은 멤버(혹은 생성자)가 둘 이상이면 안된다.** 

- 다중정의된 메소드가 있다면 특히 더 조심해야 함
- 마침표(.)에 주의해야 함
    - 문서화 주석의 **첫 번째 마침표**가 나오는 부분까지만 요약 설명이 됨
- 요약 설명이 끝나는 판단 기준이 {<마침표> <공백> <다음 문장 시작>} 패턴의 <마침표> 까지임
    - 공백은 space, tab, 줄바꿈, 혹은 첫 번째 블록 태그
    - **다음 문장 시작은 '소문자가 아닌' 문자**
- 의도치 않은 마침표는 {@literal}로 감싸주도록 하자
    
    ```java
    /**
     * A suspect, such as Colonel Mustard or {@literal Mrs. Peacock}.
     */
    public class Suspect {...}
    ```
    
- 자바 10부터는 **{@summary}라는 요약 설명 전용 태그**가 추가되어 한결 깔끔하게 처리할 수 있음
    
    ```java
    /**
     * {@summary A suspect, such as Colonel Mustard or Mrs. Peacock}.
     */
    public class Suspect {...}
    ```
    
- **메소드와 생성자의 요약 설명**은 **해당 메소드와 생성자의 동작을 설명하는 동사구**여야 함
    - **ArrayList(int initialCapacity)** : Constructs an empty list with the specified initial capacity.
    - **Collection.size()** : Returns the number of elements in this collection.
    
    → 2인칭 문장이 아닌 3인칭 문장으로 써야 함
    
- **클래스, 인터페이스, 필드의 요약 설명은 대상을 설명하는 명사절**이어야 함
    - **Instant** : An instantaneous point on the time-line.
    - **Math.PI** : The double value that is closer than any other to pi, the ratio of the circumference of a circle to its diameter.
 
<br/>
 
**💡 자바 9부터는 자바독이 생성한 HTML 문서에 *검색 기능*이 추가되어 광대한 API문서들을 누비는 일이 한결 수월해졌다.**

- API 문서 페이지 오른쪽 위에 있는 검색창에 키워드를 입력하면 관련 페이지들이 드롭다운 메뉴로 나타남
- 클래스, 메소드, 필드 같은 API 요소의 색인은 자동으로 만들어짐
- {@index} 태그를 사용해 중요한 용어를 추가로 색인화 할 수 있음
    
    ```
    * This method complies with the {@index IEEE 754} standard.
    ```
    
 
<br/>
 
---
 
<br/>
 
### 제네릭 문서화 주석

제네릭 타입이나 제네릭 메소드를 문서화할 때는 모든 타입 매개변수에 주석을 달아야 한다.

```java
/**
 * An object that maps keys to values. A map cannot contain
 * duplicate keys; each key can map to at most one value.
 * 
 * (Remainder omitted)
 * 
 * @param \<K> the type of keys maintained by this map
 * @param \<V> the type of mapped values
 */
public interface Map<K, V> { ... }
```
 
<br/>
 
### 열거 타입 문서화 주석

열거 타입을 문서화할 때는 상수들에도 주석을 달아야 한다. 열거 타입 자체와 그 열거 타입의 public 메소드도 물론이다.

설명이 짧다면 주석 전체를 한 문장으로 써도 된다.

```java
/**
 * An instrument section of a symphony orchestra.
 */
public enum OrchestraSection {
    /** Woodwinds, such as flute, clarinet, and oboe. */
    WOODWIND,
    
    /** Brass instruments, such as french horn and trumpet. */
    BRASS,
    
    /** Percussion instruments, such as timpani and cymbals. */
    PERCUSSION,
    
    /** Stringed instruments, such as violin and cello. */
    STRING;
}
```
 
<br/>
 
### 애너테이션 타입 문서화 주석

애너테이션 타입을 문서화할 때는 멤버들에도 모두 주석을 달아야 한다. 애터네이션 타입 자체도 물론이다.

- 필드 설명은 명사구로 함
- 요약 설명은 프로그램 요소에 이 애너테이션을 단다는 것이 어떤 의미인지를 설명하는 동사구로 함
    - 한글로 쓴다면 동사로 끝나는 평범한 문장이면 됨

```java
/**
 * Indicates that the annotated method is a test method that
 * must throw the designated exception to pass.
 */
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface ExceptionTest {
    /**
     * The exception that the annotated test method must throw
     * in order to pass. (The test is permitted to throw any
     * subtype of the type described by this class object.)
     */
    Class<? extends Throwable> value();
}
```
 
<br/>
 
### 패키지 문서화 주석

패키지를 설명하는 문서화 주석은 [package-info.java](http://package-info.java) 파일에 작성한다. 이 파일은 패키지 선언을 반드시 포함해야 하며 패키지 선언 관련 애너테이션을 추가로 포함할 수 있다. 

자바 9부터 지원하는 모듈 시스템을 사용한다면 모듈 관련 설명은 [module-info.java](http://module-info.java) 파일에 작성하면 된다.
 
<br/>
 
---
 
<br/>
 
### 그 외 주의 사항
 
<br/>
 
**💡 클래스 혹은 정적 메소드의 스레드 안전 수준을 반드시 API 설명에 포함해야 한다.**

**💡 직렬화 할 수 있는 클래스라면 직렬화 형태도 API 설명에 포함해야 한다.**

**💡 여러 클래스가 상호작용하는 복잡한 API라면 문서화 주석 외에도 전체 아키텍처를 설명하는 별도의 설명이 필요할 때가 있다.**

이런 설명 문서가 있다면 관련 클래스나 패키지의 문서화 주석에서 그 문서의 링크를 제공해주면 좋다.
 
<br/>
 
**💡 자바독은 메소드 주석을 상속시킬수 있다.**

- 문서화 주석이 없는 API 요소를 발견하면 자바독이 가장 가까운 문서화 주석을 찾아줌
- 상위 클래스보다 그 클래스가 구현한 인터페이스를 먼저 찾음
- {@inheritDoc} 태그를 사용해 상위 타입의 문서화 주석 일부를 상속할 수 있음
    - 클래스는 자신이 구현한 인터페이스의 문서화 주석을 재사용 할 수 있다는 뜻
    - 사용하기 까다롭고 제약이 조금 있음
 
<br/>
 
**💡 자바독은 자바독 문서를 올바르게 작성했는지 확인하는 기능을 제공한다.**

- 자바 7에서는 명령줄에서 `-Xdoclint` 스위치를 켜주면 활성화 됨
- 자바 8부터는 기본으로 작동함
- checkstype 같은 IDE 플러그인을 사용하면 더 완벽하게 검사됨
- 생성된 HTML 파일을 HTML 유효성 검사기로 돌리면 문서화 주석의 오류를 한층 더 줄일 수 있음
- 자바 9와 10 에서 `-html5` 스위치를 켜면 HTML5 버전으로 만들어줌
 
<br/>
 
### 요약

> 문서화 주석은 API를 문서화하는 가장 훌륭하고 효과적인 방법이다. 공개 API라면 빠짐없이 설명을 달아야 한다. 표준 규약을 일관되게 지키자. 문서화 주석에 임의의 HTML 태그를 사용할 수 있음을 기억하라. 단, HTML 메타문자는 특별하게 취급해야 한다.
>
 
<br/>
 