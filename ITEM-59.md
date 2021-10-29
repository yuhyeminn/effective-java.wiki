# 아이템 59. 라이브러리를 익히고 사용하라
 
<br/>
 
ex. 무작위 정수를 생성하는 예제

```java
static Random rnd = new Random();

static int random(int n) {
    return Math.abs(rnd.nextInt()) % n;
}
```

- n이 크지 않은 2의 제곱수라면 같은 수열이 반복됨
- n이 2의 제곱수가 아니라면 몇몇 숫자가 평균적으로 더 자주 반환됨
    
    ```java
    public static void main(String[] args) {
        int n = 2 * (Integer.MAX_VALUE / 3);
        int low = 0;
        for (int i = 0; i < 1000000; i++)
            if (random(n) < n/2)
                low++;
        System.out.println(low);
    }
    ```
    
    - 약 50만개가 출력돼야 하지만 실제로는 666,666에 가까운 값을 얻음
    - 무작위로 생성된 수 중 2/3 가량이 중간값보다 낮은쪽으로 쏠림
- 지정한 범위 '바깥'의 수가 종종 튀어나올 수 있음
    - `rnd.nextInt()`가 반환한 값을 `Math.abs`를 이용해 음수가 아닌 정수로 매핑하기 때문
    - nextInt()가 Integer.MIN_VALUE를 반환하면 Math.abs도 Integer.MIN_VALUE를 반환하고, 나머지 연산자(%)는 음수를 반환함
    - `*Random.nextInt(int)`를 사용하면 이 결함을 해결할 수 있음*
 
<br/>
 
**💡 자바 7부터는 Random을 더 이상 사용하지 않는 게 좋다.**

**`ThreadLocalRandom`**으로 대체하면 대부분 잘 작동한다. Random보다 더 고품질의 무작위 수를 생성할 뿐만 아니라 속도도 더 빠르다. 

한편, 포크-조인 풀이나 병렬 스트림에서는 `SplittableRandom`을 사용하라.
 
<br/>
 
**💡 표준 라이브러리를 사용할 때의 이점**

1. 그 코드를 작성한 전문가의 지식과 앞서 사용한 다른 프로그래머의 경험을 활용할 수 있다
2. 핵심적인 일과 크게 관련없는 문제를 해결하느라 시간을 허비하지 않아도 된다
3. 따로 노력하지 않아도 성능이 지속해서 개선된다
4. 기능이 점점 많아진다
5. 다른 개발자들이 더 읽기 좋고, 유지보수하기 좋고, 재활용하기 쉬운 코드가 된다
 
<br/>
 
**💡 메이저 릴리스마다 주목할 만한 수많은 기능이 라이브러리에 추가된다.**

ex. 지정한 URL의 내용을 가져오는 명령줄 애플리케이션 

자바 9에서 InputSteam에 추가된 transferTo 메소드를 사용하면 쉽게 구현 가능함

```java
public static void main(String[] args) throws IOException {
    try (InputStream in = new URL(args[0]).openStream()) {
        in.transferTo(System.out);
    }
}
```
 
<br/>
 
**💡 알아둬야 할 라이브러리**

- 적어도 java.lang, java.util, java.io와 그 하위 패키지들에는 익숙해져야 함
- 컬렉션 프레임워크
- 스트림 라이브러리
- java.util.concurrent의 동시성 기능
    - 멀티스레드 프로그래밍 작업을 단순화해주는 고수준의 편의기능과 저수준 요소들을 제공함
 
<br/>
 
**💡 우선 라이브러리를 사용하려 시도해보자 !**
 
<br/>
 
**💡 자바 표준 라이브러리에서 원하는 기능을 찾지 못하면, 그 다음 선택지는 고품질의 서드파티 라이브러리가 될 것이다.**

ex. 구글의 구아바 라이브러리
 
<br/>
 
### 요약

> 아주 특별한 나만의 기능이 아니라면 누군가 이미 라이브러리 형태로 구현해놓았을 가능성이 크다. 그런 라이브러리가 있다면, 쓰면 된다.
일반적으로 라이브러리의 코드는 직접 작성한 것보다 품질이 좋고, 점차 개선될 가능성이 크다.
>
 
<br/>
 