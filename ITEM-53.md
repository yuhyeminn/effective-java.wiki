# 아이템 53. 가변인수는 신중히 사용하라
 
<br/>
 
### 가변인수(varargs)

가변인수 메소드는 명시한 타입의 인수를 0개 이상 받을 수 있다. 가변인수 메소드를 호출하면, 가장 먼저 인수의 개수와 길이가 같은 배열을 만들고 인수들을 이 배열에 저장하여 가변인수 메소드에 건네준다. 가변인수는 인수 개수가 정해지지 않았을 때 아주 유용하다.
 
<br/>
 
ex. 간단한 가변인수 활용 예제

sum(1, 2, 3)은 6을, sum()은 0을 반환한다.

```java
static int sum(int... args) {
    int sum = 0;
    for (int arg : args)
        sum += args;
    return sum;
}
```
 
<br/>
 
**💡 인수가 1개 이상이어야 하는 가변인수 메소드**

ex. 최솟값 찾는 메소드

잘못 구현한 예 - **인수를 0개만 받을 수 있도록 설계하는 것은 좋지 않다!**

```java
static int min(int... args){
    if (args.length == 0)
        throw new IllegalArgumentException("인수가 1개 이상 필요합니다.");
    int min = args[0];
    for (int i=1;i<args.length;i++)
        if(args[i] < min)
            min = args[i];
    return min;
}
```

- 인수 개수는 런타임에 자동생성된 배열 길이로 알 수 있음
- args 유효성 검사를 명시적으로 해야 하고, min의 초깃값을 Integer.MAX_VALUE로 설정하지 않고는 더 명료한 for-each문도 사용할 수 없음
 
<br/>
 
🔨 2개의 매개변수를 받으면 된다.

```java
// 첫번째로 평범한 매개변수를 받고, 가변인수는 두번째로 받음
static int min(int firstArg, int... remainingArgs){
    int min = firstArg;
    for(int arg : remainingArgs)
        if(arg < min)
            min = arg;
    return min;
}
```
 
<br/>
 
**💡 성능이 민감한 상황이라면 가변인수가 걸림돌이 될 수 있다.**

가변인수 메소드는 호출될 때마다 배열을 새로 하나 할당하고 초기화한다. 

이 비용을 감당할 수는 없지만 가변인수의 유연성이 필요할때는 다음과 같은 패턴을 사용한다.
 
<br/>
 
ex. 해당 메소드 호출의 95%가 인수를 3개 이하로 사용하는 경우

- 인수가 0개인 것부터 4개인 것까지 총 5개를 다중정의
- 마지막 다중정의 메소드가 인수 4개 이상인 5%의 호출을 담당함

```java
public void foo() { }
public void foo(int a1) { }
public void foo(int a1, int a2) { }
public void foo(int a1, int a2, int a3) { }
public void foo(int a1, int a2, int a3, int... rest) { }
```

→ 이렇게하면 메소드 호출 중 단 5%만이 배열을 생성함

→ EnumSet의 정적 팩토리도 이 기법을 사용하여 열거 타입 집합 생성 비용을 최소화 함
 
<br/>
 
### 요약

> 인수 개수가 일정하지 않은 메소드를 정의해야 한다면 가변인수가 반드시 필요하다. 메소드를 정의할 때 필수 매개변수는 가변인수 앞에 두고, 가변인수를 사용할 때는 성능 문제까지 고려해야 한다.
 
<br/>
 
>