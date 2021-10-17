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
 
<br/>
 
- 메소드 계약을 완벽히 기술하려면 **모든 매개변수에 @param 태그**를, **반환타입이 void가 아니라면 @return 태그**를, **발생할 가능성이 있는 모든 예외에 @throws 태그**를 달아야 함
- 관례상 @param 태그와 @return 태그의 설명은 해당 매개변수가 뜻하는 값이나 반환값을 설명하는 명사구를 씀
    - 드물게는 명사구 대신 산술 표현식을 쓰기도 함 (ex. BigInteger)
- throws 태그의 설명은 if로 시작해 해당 예외를 던지는 조건을 설명하는 절이 뒤따름
- 관례상 @param, @return, @throws 태그의 설명에는 마침표를 붙이지 않음
 
<br/>
 
💡 규칙을 모두 반영한 문서화 주석의 예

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
- 문서화 주석에 여러 줄로 된 코드 예시를 넣으려면 {@code}를 다시 <pre>로 감싸면 됨
    - 이렇게 하면 HTML의 탈출 메타문자를 쓰지 않아도 코드 줄바꿈이 그대로 유지됨
    - 단, @ 기호에는 무조건 탈출문자를 붙여야 하니 문서화 주석 안의 코드에서 애너테이션을 사용한다면 주의할 것
- "this list"
    - 관례상 인스턴스 메소드의 문서화 주석에 쓰인 "this"는 호출된 메소드가 자리하는 객체를 가리킴
 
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
 
💡 {@literal}
