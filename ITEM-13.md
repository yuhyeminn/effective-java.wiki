# 아이템 13. clone 재정의는 주의해서 진행하라
 
<br/>
 
## Cloneable

### Cloneable이란?

복제해도 되는 클래스임을 명시하는 용도의 믹스인 인터페이스(mixin interface)이다. 다음과 같은 문제점으로 아쉽게도 의도한 목적을 제대로 이루지 못하였다.

- clone 메소드가 선언된 곳이 Cloneable이 아닌 Object이면서 protected인 점

    **→ Cloneable을 구현하는 것만으로는 외부 객체에서 clone메소드 호출 불가함**

    - 리플렉션을 사용하면 가능하지만, 해당 객체가 접근이 허용된 clone 메소드를 제공한다는 보장이 없기 때문에 전부 성공하진 않음

⚠ **여러 문제점에도 불구하고 Cloneable 방식은 널리 쓰이고 있으니 잘 알아둘 것!**

- Object의 protected 메소드인 clone의 동작 방식을 결정함
- `**Cloneable`을 구현한 클래스의 인스턴스에서 `clone`을 호출하면, 그 객체의 필드들을 하나하나 복사한 객체를 반환함**
    - 그렇지 않은 클래스의 인스턴스에서 호출하면 `CloneNotSupportedException` 던짐
- 일반적인 인터페이스 구현이 아니라, 이례적으로 상위 클래스(Object)에 정의된 protected 메소드의 동작방식을 변경한 것임
- 실무에서 Cloneable을 구현한 클래스는 public clone 메소드를 제공하며, 사용자는 복제가 제대로 이뤄지리라 기대함
    - 이 기대를 만족시키려면 그 클래스와 모든 상위 클래스는 복잡하고, 강제할 수 없고, 허술하게 기술된 프로토콜을 지켜야만 함

        → 깨지기 쉽고, 위험하고, 모순적인 메커니즘 탄생. 생성자를 호출하지 않고도 객체를 생성하게 됨
 
<br/>
 
### clone 메소드의 일반 규약

> 이 객체의 복사본을 생성해 반환한다. '복사'의 정확한 뜻은 그 객체를 구현한 클래스에 따라 다를 수 있다. 일반적인 의도는 다음과 같다. 어떤 객체 x에 대해 다음 식은 참이다.
>
>x.clone() != x
>
>또한 다음 식도 참이다.
>
>x.clone().getClass() == x.getClass()
>
>하지만 이상의 요구를 반드시 만족해야 하는 것은 아니다.
>한편 다음 식도 일반적으로 참이지만, 역시 필수는 아니다.
>
>x.clone().equals(x)
>
>관례상, 이 메소드가 반환하는 객체는 super.clone을 호출해 얻어야 한다. 이 클래스와(Object를 제외한) 모든 상위 클래스가 이 관례를 따른다면 다음 식은 참이다.
>
>x,clone().getClass() == x.getClass()
>
>관례상, 반환된 객체와 원본 객체는 독립적이어야 한다. 이를 만족하려면 super.clone으로 얻은 객체의 필드 중 하나 이상을 반환 전에 수정해야 할 수도 있다.

- 강제성이 없다는 점만 빼면 생성자 연쇄(constructor chaining)와 비슷한 메커니즘
    - clone 메소드가 super.clone이 아닌, 생성자를 호출해 얻은 인스턴스를 반환해도 컴파일러는 불평하지 않을 것
    - but, 이 클래스의 하위 클래스에서 super.clone을 호출한다면 잘못된 클래스의 객체가 만들어져, 하위 클래스의 clone 메소드가 제대로 동작하지 않게 됨
    ```
    클래스 B가 클래스 A를 상속할 때, 하위 클래스인 B의 clone은 B타입 객체를 반환해야 한다. 
    그런데 A의 clone이 자신의 생성자(new A(..))로 생성한 객체를 반환한다면 B의 clone도 A타입 객체를 반환하게 된다. 
    달리 말해 super.clone을 연쇄적으로 호출하도록 구현해두면 clone이 처음 호출된 상위 클래스의 객체가 만들어진다.
    ```
 
<br/>
 
### 불변 클래스에서의 clone

쓸데 없는 복사를 지양한다는 관점에서 보면, 불변 클래스는 굳이 clone 메소드를 제공하지 않는 게 좋다.

```java
@Override
public PhoneNumber clone(){
    try{
        return (PhoneNumber) super.clone();
    } catch (CloneNotSupportedException e) {
        throw new AssertionError(); 
    }
}
```

- 이 메소드를 동작하게 하려면, PhoneNumber 클래스 선언에 Cloneable을 구현한다고 추가해야 함
- 재정의한 메소드의 반환 타입은 상위 클래스의 메소드가 반환하는 타입의 하위 타입일 수 있음
    - 클라이언트는 형변환을 하지 않아도 됨
    - 위의 코드는 super.clone에서 얻은 객체를 반환 전에 PhoneNumber로 형변환 함
- super.clone 호출을 try-catch 블록으로 감싼 이유
    - Object의 clone 메소드가 checked exception인 `CloneNotSupportedException`을 던지도록 선언되었기 때문
 
<br/>
 
### 가변 클래스에서의 clone

간단했던 앞의 구현이 **클래스가 가변 객체를 참조하는 순간 재앙**으로 돌변한다.
 
<br/>
 

[ex. 아이템 7의 Stack 클래스]

#### 💡 만약 clone 메소드에서 단순히 super.clone의 결과를 그대로 반환한다면?

- 반환된 Stack 인스턴스의 size 필드는 올바른 값을 갖겠지만, **elements 필드는 원본 Stack 인스턴스와 똑같은 배열을 참조할 것**
    - **원본이나 복제본 중 하나를 수정하면 다른 하나도 수정되어 불변식을 해침**

    → 프로그램이 이상하게 동작하거나 NullPointerException 발생

- Stack의 생성자를 호출한다면 이러한 상황은 일어나지 않음
 
<br/>
 
#### 💡 Stack의 clone 메소드를 제대로 동작하려면?

- clone 메소드는 원본 객체에 아무런 해를 끼치지 않는 동시에 복제된 객체의 불변식을 보장해야 함 (생성자와 같은 효과)
- **스택 내부 정보를 복사**해야함 → **elements 배열의 clone을 재귀적으로 호출**해 줌

```java
// 일부 코드 생략됨
public class Stack implements Cloneable {
    private Object[] elements;
    private int size = 0;
		
    @Override public Stack clone() {
        try {
            Stack result = (Stack) super.clone();
            result.elements = elements.clone(); // 스택 내부 정보 복사
            return result;
        } catch (CloneNotSupportedException e) {
            throw new AssertionError();
        }
    }
}
```

- 배열의 clone은 런타임 타입과 컴파일타임 타입 모두가 원본과 똑같은 배열을 반환하기 때문에 형변환은 필요 없음

    **→ 배열의 복제할 때는 배열의 clone 메서드를 사용하라고 권장함**

- elements 필드가 final이라면 위의 방식은 작동하지 않음
    - **Cloneable 아키텍처는 '가변 객체를 참조하는 필드는 final로 선언하라'는 일반 용법과 충돌함**
    - 복제할 수 있는 클래스를 만들기 위해 일부 필드의 final 한정자를 제거해야 할 수도 있음
 
<br/>
 
### 해시테이블용 clone

해시테이블 내부는 버킷들의 배열이고, 각 버킷은 `키-값` 쌍을 담는 연결 리스트의 첫 번째 엔트리를 참조한다. 

#### 💡 Stack에서처럼 단순히 버킷 배열의 clone을 재귀적으로 호출한다면 ?

```java
@Override
public HashTable clone() {
    try {
        HashTable result = (HashTable) super.clone();
        result.buckets = buckets.clone();
        return result;
    } catch(CloneNotSupportedException e){
        throw new AssertionError();
    }
}
```

- 복제본은 자신만의 버킷 배열을 갖지만, 이 배열은 **원본과 같은 연결 리스트를 참조**하여 원본과 복제본 모두 예기치 않게 동작할 가능성이 생김

    **→ 각 버킷을 구성하는 연결 리스트를 복사해야 함**
 
<br/>
 
#### 💡 일반적인 해법으로 clone 메소드를 구현한 HashTable 클래스

```java
// [13-3]
public class HashTable implements Cloneable {
    private Entry[] buckets = ...;	
    
    private static class Entry {
        final Object key;
        Object value;
        Entry next;
        
        Entry(Object key, Object value, Entry next) {
            this.key = key;
            this.value = value;
            this.next = next;
        }
    }
    
    // 이 엔트리가 가리키는 연결 리스트를 재귀적으로 복사
    Entry deepCopy() {
        return new Entry(key, value, 
			next == null ? null : next.deepCopy());
    }
    
    @Override
    public HashTable clone() {
        try{
            HashTable result = (HashTable) super.clone();
            result.buckets = new Entry[bukets.length];
            for(int i=0; i < buckets.length; i++){
                if(buckets[i] != null)
                    result.buckets[i] = buckets[i].deepCopy();
                return result;
            }
        } catch (CloneNotSupportedException e) {
            throw new AssertionError();
        }
    }
    
    ... //나머지 코드 생략
}
```

- HashTable의 clone메소드는 먼저 적절한 크기의 **새로운 버킷 배열을 할당**한 다음, 원래의 버킷 배열을 순회하며 **비어 있지 않은 각 버킷에 대해 깊은 복사를 수행**함
- Entry.deepCopy 메소드는 자신이 가리키는 연결 리스트 전체를 복사하기 위해 자신을 재귀적으로 호출함
    - **재귀 호출 때문에 리스트의 원소 수만큼 스택 프레임을 소비하여, 리스트가 길면 스택 오버플로를 일으킬 위험이 있음**

        → deepCopy를 **재귀 호출 대신 반복자를 써서 순회하는 방향**으로 수정

        ```java
        Entry deepCopy() {
            Entry result = new Entry(key, value, next);
            for (Entry p = result; p.next != null; p = p.next){
                p.next = new Entry(p.next.key, p.next.value, p.next.next);
            return result;
        }
        ```
 
<br/>
 
### 고수준API를 이용한 가변 객체 복제 방법

- 먼저 super.clone을 호출하여 얻은 객체의 모든 필드를 초기 상태로 설정한 다음, 원본 객체의 상태를 다시 생성하는 고수준 메소드를 호출함
    - **`[HashTable]`** buckets 필드를 **새로운 버킷 배열로 초기화** 한 후, 원본 테이블에 담긴 모든 `키-값` 쌍 각각에 대해 복제본 테이블의 `**put(key, value)` 메소드를 호출**해 둘의 내용이 똑같게 해주면 됨
- 고수준 API를 활용해 복제하면 간단한 코드를 얻게 되지만, 저수준에서 처리할 때보다는 느림
- 필드 단위 객체 복사를 우회하기 때문에 전체 Cloneable 아키텍처와는 맞지 않음
 
<br/>
 
### clone 재정의 시 주의 사항

#### 💡 clone 메소드에서는 재정의 될 수 있는 메소드를 호출하지 않아야 한다.

- clone이 하위 클래스에서 재정의한 메소드를 호출 할 경우
    - 하위 클래스는 복제 과정에서 자신의 상태를 교정할 기회를 잃게 되어 원본과 복제본의 상태가 달라질 가능성이 큼
    - 따라서 앞의 `put(key, value)` 메소드는 final이거나 private이어야 함
 
<br/>
 
#### 💡 재정의한 clone 메소드에서는 throws 절을 없애야 한다.

> Object의 clone 메소드는 CloneNotSupportedException을 던진다고 선언했지만, 재정의한 메소드는 그렇지 않다. public인 clone 메소드에서는 throws절을 없애야 한다. checked exception을 던지지 않아야 그 메소드를 사용하기 편하기 때문이다.
 
<br/>
 
#### 💡 상속용 클래스는 Cloneable을 구현해선 안된다.

- 잘 작동하는 clone 메소드를 구현해 protected로 두고 CloneNotSupportedException도 던질수 있다고 선언하는 것과 같음
- 마치 Object를 바로 상속할 때처럼 Cloneable 구현 여부를 하위 클래스에서 선택하도록 함
- clone을 퇴화시켜놓으면 하위클래스에서 재정의하지 못하게 할 수 있음

    ```java
    // 하위 클래스에서 Cloneable을 지원하지 못하게 하는 clone 메소드
    @Override
    protected final Object clone() throws CloneNotSupportedException() {
        throw new CloneNotSupportedException();
    }
    ```
 
<br/>
 
#### 💡 Cloneable을 구현한 스레드 안전 클래스를 작성할 때는 clone 메소드 역시 적절히 동기화해줘야 한다.

> Object의 clone 메소드는 동기화를 신경쓰지 않았다. 그러니 super.clone 호출 외에 다른 할 일이 없더라도 clone을 재정의하고 동기화해줘야 한다.
 
<br/>
 
#### 💡 clone 재정의 요약

> **Cloneable을 구현하는 모든 클래스는 clone을 정의해야 한다.**<br/>
이때 **접근 제한자는 public**으로, **반환 타입은 클래스 자신**으로 변경한다. <br/>
이 메소드는 가장 먼저 super.clone을 호출한 후 필요한 필드를 전부 적절히 수정한다. 일반적으로 이 말은 그 **객체의 내부 '깊은 구조'에 숨어있는 모든 가변 객체를 복사하고, 복제본이 가진 객체 참조 모두가 복사된 객체들을 가리키게 함**을 뜻한다.<br/>
이러한 내부 복사는 주로 clone을 재귀적으로 호출해 구현하지만, 이 방식이 항상 최선인 것은 아니다. <br/>
**기본 타입 필드와 불변 객체 참조만 갖는 클래스라면 아무 필드도 수정할 필요가 없다.** 단, 일련번호나 고유 ID는 비록 기본 타입이나 불변일지라도 수정해줘야 한다.
 
<br/>
 
#### 💡 이 모든 작업이 꼭 필요한 걸까? - 복사 생성자와 복사 팩토리의 사용

> Cloneable을 이미 구현한 클래스를 확장한다면 어쩔 수 없이 clone을 잘 작동하도록 구현해야 한다. 그렇지 않은 상황에서는 `**복사 생성자`와 `복사 팩토리`라는 더 나은 객체 복사 방식을 제공할 수 있다.** 복사 생성자란 단순히 자신과 같은 클래스의 인스턴스를 인수로 받는 생성자를 말한다.

```java
//복사 생성자
public Yum(Yum yum) {...};
```

```java
//복사 팩토리
public static Yum new Instance(Yum yum) {...};
```

- `복사 생성자-복사 팩토리`가 `Cloneable/clone` 방식보다 나은 점
    - 언어 모순적이고 위험천만한 객체 생성 메커니즘을 사용하지 않음
    - 엉성하게 문서화된 규약에 기대지 않음
    - 정상적인 final 필드 용법과도 충돌하지 않음
    - 불필요한 checked 예외를 던지지 않음
    - 형변환 필요 없음
- `복사 생성자-복사 팩토리` 는 해당 클래스가 구현한 '인터페이스' 타입의 인스턴스를 인수로 받을 수 있음
    - 변환 생성자(conversion constructor)와 변환 팩토리(conversion factory)
        - 이들을 이용하면 클라이언트는 원본의 구현 타입에 얽매이지 않고, 복제본의 타입을 직접 선택할 수 있음
        - ex. HashSet 객체 s를 TreeSet 타입으로 복제할 수 있음 → `new TreeSet<>(s)`
 
<br/>
 
### 요약

> **새로운 인터페이스를 만들 때는 절대 Cloneable을 확장해서는 안되며, 새로운 클래스도 이를 구현해서는 안된다.**
fianl클래스라면 Cloneable을 구현해도 위험이 크지 않지만, 성능 최적화 관점에서 검토한 후 별다른 문제가 없을때만 드물게 허용해야 한다.
기본 원칙은 **'복제 기능은 생성자와 팩토리를 이용하는게 최고'** 라는 것이다.
단, **배열만은 clone 메소드 방식이 가장 깔끔**한, 이 규칙의 합당한 예외라고 할 수 있다.

<br/>
 