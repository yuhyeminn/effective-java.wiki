# 아이템 6. 불필요한 객체 생성을 피하라
 
<br/>
 
## 객체의 재사용

- 똑같은 기능의 객체를 매번 생성하기보다는 객체 하나를 재사용하는 편이 나을 때가 많음
- 객체를 재사용하는 것은 빠르고 세련됨
    - 특히, 불변 객체는 언제든 재사용 가능

```java
// 하지 말아야 할 예
// 실행될 때마다 String 인스턴스를 새로 생성함
String s = new String("bikini");

// 개선된 버전
// 하나의 String 인스턴스를 사용함
// 같은 가상머신 안에서 이와 똑같은 문자열 리터럴을 사용하는 모든 코드가 같은 객체를 재사용함이 보장됨
String s = "bikini";
```

- 불변 클래스는 정적 팩토리 메소드를 사용해 불필요한 객체 생성을 피할 수 있음
    - `Boolean(String)` 생성자 대신 `Boolean.valueOf(String)` 팩토리 메소드를 사용하는 것이 좋음
    - 생성자는 호출할 때마다 새로운 객체를 만들지만 팩토리 메소드는 그렇지 않음
 
<br/>
 
### 비싼 객체

- 생성비용이 비싼 객체가 반복해서 필요하다면 캐싱하여 재사용 할 것
- ex. 주어진 문자열이 유효한 로마 숫자인지 확인하는 메소드

    ```java
    // 정규 표현식 활용한 가장 쉬운 해법
    static boolean isRomanNumeral(String s){
        return s.matches("^(?=.)M*(C[md]|d?c{0,3})"
    			+ "(X[CL]|L?X{0,3})(I[XV]|V?I{0,3})$");
    }
    ```

    - `String.matches` 는 정규표현식으로 문자열 형태를 확인하는 가장 쉬운 방법이지만, 성능이 중요한 상황해서 반복해 사용하기엔 적합하지 않음
    - `Pattern` 은 **인스턴스 비용이 높음**
        - 입력받은 정규표현식에 해당하는 `유한 상태 기계(finite state machine)`를 만들기 때문
        - 내부에서 만들어진 정규 표현식용  `Pattern` 인스턴스는 한번 쓰고 버려져서 가비지 컬렉션 대상이 됨
    - 성능 개선 → 불변의 `Pattern` 인스턴스를 클래스 초기화(정적 초기화) 과정에서 생성해 캐싱해두고, 해당 메소드가 호출될 때마다 이 인스턴스를 재사용함

    ```java
    // 성능 개선
    public class RomanNumerals {
        private static final Pattern ROMAN = Pattern.compile(
            	"^(?=.)M*(C[md]|d?c{0,3})"
    			+ "(X[CL]|L?X{0,3})(I[XV]|V?I{0,3})$");
        
        static boolean isRomanNumeral(String s){
        	return ROMAN.matcher(s).matches();
        }
    }
    ```

    - 성능(속도)이 좋아진 것 뿐만 아니라 코드도 더 명확해짐(의미가 잘 드러남)
    - `isRomanNumeral` 메소드를 한번도 호출하지 않는다면 ROMAN 필드는 쓸데 없이 초기화 된 것
        - **`지연 초기화(lazy initialization)` 로 불필요한 초기화를 없앨 수 있지만 권하지 않음
            - 코드를 복잡하게 만들면서 성능이 크게 개선되지 않는 경우가 많음

        ** `지연 초기화` : 메소드가 처음 호출 될 때 필드를 초기화 하는 것
 
<br/>
 
### 어댑터(Adaptor 또는 View)

- 실제 작업은 뒷단 객체에 위임하고, 자신은 제 2의 인터페이스 역할을 해주는 객체
- 어댑터는 뒷단 객체만 관리하면 됨
    - 즉, **뒷단 객체 외에는 관리 할 상태가 없기 때문에 뒷단 객체 하나당 어댑터 하나씩만 만들어지면 됨**
- ex. `Map` 인터페이스의 `keySet` 메소드
    - `Map` 객체 안의 키 전부를 담은 Set 뷰를 반환
    - 반환한 객체 중 하나를 수정하면 다른 모든 객체가 따라서 바뀜
        - **모두가 똑같은 Map 인스턴스를 대변하기 때문**

        ```java
        Map<String, Integer> serviceSinceMap = new HashMap<>(); serviceSinceMap.put("Kakao", 2010); 
        serviceSinceMap.put("Naver", 1999); 

        Set<String> test1 = serviceSinceMap.keySet(); 
        Set<String> test2 = serviceSinceMap.keySet(); 

        test1.remove("Kakao"); 
        System.out.println(test1 == test2); // true
        System.out.println(test1.size()); // 1
        System.out.println(test2.size()); // 1
        System.out.println(serviceSinceMap.size()); // 1

        출처: https://sjh836.tistory.com/168 [빨간색코딩]
        ```

    - `keySet`이 뷰 객체를 여러 개 만들어도 상관 없지만, 그럴 필요도 이득도 없음
        - 그냥 같은 인스턴스라는 소리
<br/>
 
### 오토 박싱(auto boxing)

- 기본 타입과 박싱된 기본 타입을 섞어 쓸 때 자동으로 상호 변환해주는 기술
    - 기본 타입과 박싱된 기본타입의 구분을 흐려주지만, 완전히 없애주는 것은 아님
- ex. 모든 양의 정수의 총합을 구하는 메소드

    ```java
    private static long sum(){
    	Long sum = 0L;
        for(long i = 0; i <= Integer.MAX_vALUE; i++){
            sum += i;
        }
        return sum;
    }
    ```

    - sum 변수를 `Long` 타입으로 선언해서 불필요한 `Long` 인스턴스가 반복마다 만들어짐

#### → 박싱된 타입보다는 기본 타입을 사용하고, 의도치 않은 오토박싱이 숨어들지 않도록 주의할 것
 
<br/>
 
### 객체 풀(pool)

- 비싼 객체가 아님에도 **단순히 객체 생성을 피하고자 `객체 풀(pool)`을 만들지는 말 것**
- 객체 풀을 만드는 것이 나은 경우
    - 데이터베이스 연결 (생산 비용이 큼)
- 일반적으로 자체 객체 풀은 코드를 헷갈리게 만들고, **메모리 사용량을 늘리면서 성능을 떨어뜨림**
- JVM의 가비지 컬렉터는 최적화되어 있기에 가벼운 객체를 다룰 때는 직접 만든 객체 풀보다 훨씬 빠름
 
<br/>
 
<br/>
 
> 이번 아이템은 방어적 복사(defensive copy)를 다루는 아이템 50과 대조적이다. 이번 아이템이 "기존 객체를 재사용해야 한다면 새로운 객체를 만들지 마라"라면, 아이템 50은 "새로운 객체를 만들어야 한다면 기존 객체를 재사용하지 마라"다. 방어적 복사가 필요한 상황에서 객체를 재사용했을 때가 필요 없는 객체를 반복 생성했을 때보다 피해가 훨씬 크다. 방어적 복사에 실패하면 언제 터져 나올지 모르는 버그와 보안 구멍으로 이어지지만, 불필요한 객체 생성은 그저 코드 형태와 성능에만 영향을 준다.