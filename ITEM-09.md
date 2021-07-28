# 아이템 9. try-finally보다는 try-with-resources를 사용하라
 
<br/>
 
### 자원 닫기

- 자바 라이브러리에는 close 메소드를 호출해 직접 닫아줘야 하는 자원이 많음
    - `InputStream` `OutputStream` `java.sql.Connection`
- 클라이언트가 놓치기 쉬워 예측할 수 없는 성능 문제로 이어지기도 함
- 대부분 안전망으로 finalizer를 활용하고 있지만 그리 믿을만하지 못함
 
<br/>
 
### try-finally

- 전통적으로 자원이 제대로 닫힘을 보장하는 수단으로 try-finally가 쓰임
    - 예외가 발생하거나 메소드에 반환되는 경우도 포함

```java
// [9-1]
static String firstLineOfFile(String path) throws IOException {
    BufferedReader br = new BufferedReader(new FileReader(path));
    try {
        return br.readLine();
    } finally {
        br.close();
    }
}
```

```java
// [9-2] 자원이 둘 이상일 경우 - 지저분해짐
static void copy(String src, String dst) throws IOException {
    InputStream in = new FileInputStream(src);
    try {
        OutputStream out = new FileOutputStream(dst);
        try {
            byte[] buf = new byte[BUFFER_SIZE];
            int n;
            while ((n = in.read(buf)) >= 0)
                out.write(buf, 0, n);
        } finally {
            out.close();
        }
    } finally {
        in.close();
    }
}
```

- 예외가 try 블록과 finally 블록 모두에서 발생할 수 있음
    - [9-1] 물리적인 문제가 생긴다면 readLine 메소드가 예외를 던지고, 같은 이유로 close 메소드도 실패할 것
    - 이 경우 두번째 예외가 첫번째 예외를 집어삼켜 정보가 남지 않아 디버깅을 어렵게 함

#### → 자바7에서 등장한 `try-with-resources`로 해결
 
<br/>
 
### try-with-resources

- **해당 자원이 `AutoCloseable` 인터페이스를 구현해야 이 구조를 사용할 수 있음**
    - `AutoCloseable` 인터페이스
        - 단순히 `void close 메소드`만 정의한 인터페이스
        - **닫아야 하는 자원을 뜻하는 클래스를 작성한다면 `AutoCloseable` 을 반드시 구현할 것**

```java
// [9-3] try-with-resources를 사용해 코드 9-1 재작성
static String firstLineOfFile(String path) throws IOException {
    try (BufferedReader br = new BufferedReader(
            new FileReader(path))) {
        return br.readLine();
    }
}
```

```java
// [9-4] try-with-resources를 사용해 코드 9-2 재작성
static void copy(String src, String dst) throws IOException {
    try (InputStream in = new FileInputStream(src);
        OutputStream out = new FileOutputStream(dst)) {
        byte[] buf = new byte[BUFFER_SIZE];
        int n;
        while ((n = in.read(buf)) >= 0)
            out.write(buf, 0, n);
    }
}
```

- 코드가 짧고 읽기 쉬울 뿐 아니라, 문제를 진단하기도 훨씬 좋음
- [9-3] readLine과 close 호출 양쪽에서 예외가 발생할 경우
    - close에서 발생한 예외는 숨겨지고, readLine에서 발생한 예외가 기록됨
    - 숨겨진 내용도 스택 추적 내역에 `suppressed` 를 달고 출력됨
    - Throwable의 getSuppressed 메소드를 통해 가져올 수도 있음
- `catch` 절도 사용할 수 있음
    - try문을 중첩하지 않고도 다수의 예외를 처리할 수 있음
    - 코드 9-3 수정 → 파일을 열거나 데이터를 읽지 못했을 때, 예외를 던지는 대신 기본값을 반환하도록 함

    ```java
    // try-with-resources를 catch 절과 함께 이용
    static String firstLineOfFile(String path, String defaultVal) {
        try (BufferedReader br = new BufferedReader(
               new FileReader(path))) {
           return br.readLine();
       } catch (IOException e) {
           return defaultVal;
       }
    }
    ```
 
<br/>
 
### 요약

**꼭 회수해야 하는 자원을 다룰 때는 try-finally 말고, try-with-resources를 사용하자.  <br/>
코드는 더 짧고 분명해지고, 예외 정보도 훨씬 유용하여 정확하고 쉽게 자원을 회수 할 수 있다.**
 
<br/>
 