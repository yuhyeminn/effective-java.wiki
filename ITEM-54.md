# 아이템 54. null이 아닌, 빈 컬렉션이나 배열을 반환하라
 
<br/>
 
**💡 컬렉션이나 배열 같은 컨테이너가 비었을 때 null을 반환하는 메소드를 사용할 때면 클라이언트는 null을 처리하는 코드를 작성해야 한다.**

```java
private final List<Cheese> cheesesInStock = ...;

/**
 * @return 매장 안의 모든 치즈 목록을 반환한다.
 * 단, 재고가 하나도 없다면 null을 반환한다.
 */
public List<Cheese> getCheeses() {
    return cheesesInStock.isEmpty() ? null
        : new ArrayList<>(cheesesInStock);
}
```

```java
List<Cheese> cheeses = shop.getCheeses();
if (cheeses != null && cheeses.contains(Cheese.STILTON))
    System.out.println("좋았어, 바로 그거야.");
```

- 클라이언트가 null 상황을 처리하는 방어코드를 작성하지 않으면 오류를 발생할 수 있음
- null을 반환하려면 반환하는 쪽에서도 특별히 취급해줘야 해서 코드가 더 복잡해짐
 
<br/>
 
**💡 빈 컨테이너를 할당하는 데도 비용이 드니 null을 반환하는 쪽이 낫다는 주장도 있다.**

but, 이는 두 가지 면에서 틀린 주장이다.

1. 성능 분석 결과 컨테이너 할당이 성능 저하의 주범이라고 확인되지 않은 한, 이정도의 성능 차이는 신경쓸 수준이 아니다.
2. 빈 컬렉션과 배열은 굳이 새로 할당하지 않고도 반환할 수 있다.
 
<br/>
 
→ 가능성은 적지만, 빈 컬렉션 할당이 성능을 떨어뜨린다면 **빈 '불변' 객체를 반환하면 된다.**

```java
public List<Cheese> getCheese() {
    return cheeseInStock.isEmpty() ? Collections.emptyList()
        : new ArrayList<>(cheesesInStock);
}
```

- 집합이 필요하면 Collections.emptySet, 맵이 필요하면 Collections.emptyMap을 사용하면 됨
- 최적화에 해당하니 꼭 필요할 때만 사용할 것
 
<br/>
 
**💡 배열을 쓸 때에도 null이 아닌 길이가 0인 배열을 반환하자.**

보통은 단순히 정확한 길이의 배열을 반환하기만 하면 된다. 

```java
public Cheese[] getCheeses() {
    return cheesesInStock.toArray(new Cheese[0]);
}
```

- toArray 메소드에 건넨 길이 0짜리 배열은 원하는 반환 타입을 알려주는 역할을 함
- 이 방식이 성능을 떨어뜨릴 것 같다면 길이 0짜리 배열을 미리 선언해두고 매번 그 배열을 반환하면 됨
    - 단순히 성능 개선 목적으로 toArray에 넘기는 배열을 미리 할당하는 건 오히려 성능을 떨어뜨릴 수 있기에 추천하지 않음
        
        ```java
        return cheesesInStock.toArray(new Cheese[cheesesInStock.size()]);
        ```
        
 
<br/>
 
### 요약

> null이 아닌, 빈 배열이나 컬렉션을 반환하라. null을 반환하는 API는 사용하기 어렵고 오류 처리 코드도 늘어난다. 그렇다고 성능이 좋은 것도 아니다.
>
 
<br/>
 