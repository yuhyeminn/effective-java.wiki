# 아이템 27. 비경사 경고를 제거하라
 
<br/>
 
## 비검사 경고

제네릭을 사용하기 시작하면 수많은 컴파일러 경고를 보게 될 것이다. 

비검사 형변환 경고, 비검사 메소드 호출 경고, 비검사 매개변수화 가변인수 타입 경고, 비검사 변환 경고 등이다. 대부분의 비검사 경고는 쉽게 제거할 수 있다.

ex.

```java
// 잘못 작성한 코드
Set<Lark> exaltation = new HashSet();
```

이렇게 잘못 작성한다면, 컴파일러는 무엇이 잘못됐는지 설명해준다.

```java
warning: [unchecked] unchecked conversion
     Set<Lark> exaltation = new HashSet();
                            ^
required: Set<Lark>
found:    HashSet
```

- 컴파일러가 알려준대로 수정하면 경고가 사라짐
- 자바 7부터는 **다이아몬드 연산자(<>)**만으로 해결할 수 있음 → 컴파일러가 타입 추론함

    ```java
    Set<Lark> exaltation = new HashSet<>();
    ```
 
<br/>
 
⚠ **_할 수 있는 한 모든 비검사 경고를 제거하라. 모두 제거한다면 그 코드는 타입 안정성이 보장된다._**
 
<br/>
 
**💡 경고를 제거할 수는 없지만 타입이 안전하다고 확신할 수 있다면?**

- `@SuppressWarnings("unchecked")` 애너테이션을 달아 경고를 숨김
- 단, 타입 안전함을 검증하지 않으면 안됨
    - 경고 없이 컴파일되겠지만, 런타임에 오류 발생할 수 있음
- 안전이 검증된 비검사 경고를 숨기지 않고 둔다면, 진짜 문제를 알리는 새로운 경고가 나와도 눈치채지 못할 수 있음
 
<br/>
 
💡 **`@SuppressWarnings`**

- 개별 지역변수 선언부터 클래스 전체까지 어떤 선언에도 달 수 있음
- but, 항상 가능한 한 좁은 범위에 적용하도록 함
    - 변수 선언, 아주 짧은 메소드 혹은 생성자
    - 클래스 전체에 적용해선 안됨
 
<br/>
 
ex. ArrayList의 toArray 메소드

```java
public <T> T[] toArray(T[] a) {
    if (a.length < size)
        return (T[]) Arrays.copyOf(elements, size, a.getClass());
    System.arraycopy(elements, 0, a, 0, size);
    if (a.length > size)
        a[size] = null;
    return a;
}
```

ArrayList 컴파일하면 경고 발생

```java
warning: [unchecked] unchecked cast
    return (T[]) Arrays.copyOf(elements, size, a.getClass());
                               ^
required : T[]
found :    Object[]
```

애너테이션은 선언에만 달 수 있기 때문에 return 문에는 `@SuppressWarnings` 를 달 수 없다.

(메소드 전체에는 범위가 넓어지니 자제할 것)

**🔨 반환값을 담을 지역변수를 하나 선언하고 그 변수에 애너테이션을 달아주자**

```java
// 깔끔하게 컴파일되고 비검사 경고를 숨기는 범위도 최소로 좁힘
public <T> T[] toArray(T[] a) {
    if (a.length < size) {

        // 지역변수를 추가해 @SuppressWarnings의 범위를 좁힘
        // 생성한 배열과 매개변수로 받은 배열의 타입이 모두 T[]이므로 올바른 형변환
        @SuppressWarnings("unchecked") 
        T[] result = (T[]) Arrays.copyOf(elements, size, a.getClass());
        
        return result;
    }
    System.arraycopy(elements, 0, a, 0, size);
    if (a.length > size)
        a[size] = null;
    return a;
}
```
 
<br/>
 
**⚠ `@SuppressWarnings("unchecked")` 애너테이션을 사용할 때는 그 경고를 무시해도 안전한 이유를 항상 주석으로 남겨야 한다.**
 
<br/>
 
### 요약

> 비검사 경고는 중요하니 무시하지 말자.<br/>
>모든 비검사 경고는 런타임에 ClassCastException을 일으킬 수 있는 잠재적 가능성을 뜻하니 최선을 다해 제거하라. <br/>
>경고를 없앨 방법을 찾지 못했다면, 그 코드가 타입 안전함을 증명하고 가능한 한 범위를 좁혀  @SuppressWarnings("unchecked") 애너테이션으로 경고를 숨겨라. 그런 다음 경고를 숨기기로 한 근거를 주석으로 남겨라
 
<br/>
 