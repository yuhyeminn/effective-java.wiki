# 아이템 63. 문자열 연결은 느리니 주의하라
 
<br/>
 
문자열 연결 연산자로 문자열 n개를 잇는 시간은 n^2에 비례한다.

**문자열은 불변이라서 두 문자열을 연결할 경우 양쪽의 내용을 모두 복사해야 하므로 성능 저하는 피할 수 없는 결과다.**
 
<br/>
 
ex. 청구서의 품목을 하나의 문자열로 연결하는 메소드

```java
public String statement() {
    String result = "";
    for (int i=0; i < numItems(); i++) 
        result += lineForItem(i); // 문자열 연결
    return result;
}
```

품목이 많을 경우 이 메소드는 심각하게 느려질 수 있다.

**성능을 포기하고 싶지 않다면 String 대신 StringBuilder를 사용하자.**

```java
public String statement2() {
    StringBuilder b = new StringBuilder(numItems() * LINE_WIDTH);
    for (int i = 0; i < numItems(); i++) 
        b.append(lineForItem(i));
    return b.toString();
}
```

→ statement 메소드 수행시간은 품목 수의 제곱이 비례해 늘어나고, statement2는 선형으로 늘어나므로 품목 수가 늘어날수록 성능 격차도 점점 벌어질 것이다.
 
<br/>
 
### 요약

> 많은 문자열을 연결할 때는 문자열 연결 연산자(+)를 피하자.
대신 StringBuilder의 append 메소드를 사용하라. 문자 배열을 사용하거나, 문자열을 하나씩 처리하는 방법도 있다.
>
 
<br/>
 