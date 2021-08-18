# 아이템 22. 인터페이스는 타입을 정의하는 용도로만 사용하라
 
<br/>
 
## 인터페이스의 역할

인터페이스는 **자신을 구현한 클래스의 인스턴스를 참조할 수 있는 타입 역할**을 한다. 클래스가 어떤 인터페이스를 구현한다는 것은 자신의 인스턴스로 무엇을 할 수 있는지를 클라이언트에게 얘기해주는 것과 같다.
 
<br/>
 
### 인터페이스를 잘못 사용한 예 - 상수 인터페이스

- 메소드 없이 static final 필드로만 가득 찬 인터페이스
    - 이 상수들을 사용하려는 클래스에서는 정규화된 이름을 쓰는 걸 피하고자 그 인터페이스를 구현함

```java
public interface PhysicalConstants {
    // 아보가드로 수 (1/몰)
    static final double AVOGADROS_NUMBER = 6.022_140_857e23;

    // 볼츠만 수 (J/K)
    static final double BOLTZMANN_CONSTANT = 1.380_648_52E-23;

    // 전자 질량 (kg)
    static final double ELECTRON_MASS = 9.109_383_56e-31;
}
```

- 상수 인터페이스 안티패턴은 인터페이스를 잘못 사용한 예
    - 클래스 내부에서 사용하는 상수는 외부 인터페이스가 아니라 내부 구현에 해당됨

    **→ 상수 인터페이스를 구현하는 것은 이 내부 구현을 클래스의 API로 노출하는 행위**

- final이 아닌 클래스가 상수 인터페이스를 구현한다면, 모든 하위 클래스의 이름 공간이 그 인터페이스가 정의한 상수들로 오염되어버림
- ex. java.io.ObjectStreamConstants
 
<br/>
 
### 상수를 공개하기 위한 합당한 방법

1. 특정 클래스나 인터페이스와 강하게 연관된 상수
    - 클래스나 인터페이스 자체에 추가함
    - Integer와 Double에 선언된 MIN_VALUE와 MAX_VALUE
2. 열거 타입으로 나타내기 적합한 상수
    - 열거 타입으로 만들어 공개
3. 인스턴스화할 수 없는 유틸리티 클래스에 담아 공개

    ```java
    package effectivejava.chapter4.item22.constantutilityclass;

    public class PhysicalConstants {
        private PhysicalConstants() {}  // 인스턴스화 방지

        // 아보가드로 수 (1/몰)
        static final double AVOGADROS_NUMBER = 6.022_140_857e23;
        // 볼츠만 수 (J/K)
        static final double BOLTZMANN_CONSTANT = 1.380_648_52E-23
        // 전자 질량 (kg)
        static final double ELECTRON_MASS = 9.109_383_56e-31;
    }
    ```

    - 유틸클래스에 정의된 상수를 클라이언트에서 사용하려면 클래스 이름까지 함께 명시해야 함

        → PhysicalConstants.AVOGADROS_NUMBER

    - 빈번히 사용한다면 정적 임포트로 클래스 이름 생략하여 사용할 수 있음

        ```java
        import static effectivejava.chapter4.item22.constantutilityclass.PhysicalConstants.*;

        public class Test {
            double atoms(double mols) {
                return AVOGADROS_NUMBER * mols;
            }
        }
        ```
 
<br/>
 
### 요약
> 인터페이스는 타입을 정의하는 용도로만 사용해야 한다. 상수 공개용 수단으로 사용하지 말자.