# 아이템 77. 예외를 무시하지 말라
 
<br/>
 
API 설계자가 메소드 선언에 예외를 명시하는 까닭은, 그 메소드를 사용할 때 적절한 조치를 취해달라고 말하는 것이다.
 
<br/>
 
**💡 catch 블록에서 아무 일도 하지 않으면 예외를 무시하게 된다.**

예외는 문제상황에 잘 대처하기 위해 존재하는데 catch 블록을 비워두면 예외가 존재할 이유가 없어진다.
 
<br/>
 
**💡 예외를 무시해야 할 때도 있다.**

예를 들어 FileInputStream 을 닫을 때가 그렇다.

- ex. FileInputStream을 닫을 때
    - 파일의 상태를 변경하지 않았으니 복구할 것이 없음
    - 필요한 정보는 다 읽었다는 뜻이니 남은 작업을 중단할 이유도 없음
 
<br/>
 
**💡 예외를 무시하기로 했다면 catch 블록 안에 그렇게 결정한 이유를 주석으로 남기고 예외 변수의 이름도 ignored로 바꿔놓도록 하자.**

ex.

```java
Future<Integer> f = exec.submit(planarMap::chromaticNumber);
int numColors = 4; // 기본값
try {
    numColors = f.get(1L, TimeUnit.SECONDS);
} catch (TimeoutException | ExecutionException ignored) {
    // 기본값을 사용한다
}
```
 
<br/>
 
### 요약

> 예외를 무시하지 말라. 이는 검사와 비검사 예외에 똑같이 적용된다. <br/>
> 예외를 무시하면 프로그램은 오류를 내재한 채 동작하게 되며, 어느 순간 아무 상관없는 곳에서 프로그램이 종료될 수 있다. 
> 예외를 적절히 처리하면 오류를 완전히 피할 수도 있다. 바깥으로 전파되게만 놔둬도 최소한 디버깅 정보를 남긴 채 프로그램이 신속히 중단되게는 할 수 있다.
>
 
<br/>
 