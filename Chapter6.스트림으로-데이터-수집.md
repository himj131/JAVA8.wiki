#### **목표 : collect를 이용해 다양한 요소누적 방식(Collector 인터페이스에 정의됨)을 인수로 받아 최종결과로 도출하는 리듀싱연산을 수행하기**

### 6.1 컬렉터란 무엇인가?
>collect : 컬렉터 인터페이스의 구현을 전달하는 메서드 <br/>
>collector : 인터페이스, 다양한 요소누적 방식이 정의되어 있다.

**Collector 인터페이스 구현은 스트림의 요소를 어떤 식으로 도출할지 지정한다.**
> toList  : '각 요소를 리스트로 만들어라' <br/>
> groupingBy : '각 키버킷에 대응하는 요소 리스트를 값으로 포함하는 '맵'으로 만들어라' <br/>

**컬렉터 역할 : 고급 리듀싱 기능의 수행**<br/>
   > 리듀싱 연산을 이용해서 스트림의 각 요소를 방문하면서 컬렉터가 작업을 처리 <br/>
   > 명령형 프로그래밍에서 직접 구현해야 했던 작업 자동화 가능 <br/>

**미리 정의된 컬렉터 종류** <br/>
> Collectors클래스에서 제공하는 팩토리 메서드는 다음과 같은 세가지 기능이 있다. <br/>
> * 스트림요소를 하나의 값으로 리듀스하고 요약
> * 요소 그룹화 
> * 요소 분할

### 6.2 리듀싱과 요약
#### 6.2.1 스트림값에서 최댓값과 최솟값 검색
```
Comparator<Dish> dishCaloriesComparator = 
		Comparator.comparing(Dish::getCalories);
		
Optional<Dish> mostCaloriesDish =
		 menu.stream()
		     .collect(maxBy(dishCaloriesComparator));
```

#### 6.2.2 요약 연산
* Collector 클래스는 Collectors.summingInt라는 특별한 요약 팩토리 메서드제공
* summingInt 는 객체를 int로 매핑하는 함수를 인수로 받음
* summingInt의 인수로 전달된 함수는 객체를 int로 매핑한 컬렉터를 반환
* summingInt가 collect 메서드로 전달되면 요약작업 수행
* 예제코드
```
//메뉴 리스트의 총 칼로리를 계산함
int totalCalories = menu.stream().collect(summingInt(Dish::getCalories));
```

#### 6.2.3 문자열 연결
* joining : 스트림의 각 객체에 toString 메서드를 호출해서 추출한 모든 문자열을 하나의 문자열로 연결해서 반환
```
//메뉴의 모든 요리명 연결 
String shortMenu = menu.stream().map(Dish::getName).collect(joining());
String shortMenu = menu.stream().map(Dish::getName).collect(joining(",")); // 구분자로 구분가능
```

#### 6.2.4 범용 리듀싱 요약 연산 
* reducing: 모든 특화된 컬렉터 대신 사용가능
```
//세개의 인수 사용(시작값, 정수로의 변환함수, 두값을 하나로 더하는 BinaryOperator)
int totalCalories = menu.stream().collect(reducing(
                                   0, Dish::getCalories, (i,j) -> i+j);
```

* 컬렉션 프레임워크의 유연성: 같은 연산도 다양한 방식으로 수행가능 > _가독성과 성능_ 을 고려하여 사용하자 !!!

### 6.3 그룹화
단순한 속성 접근자 대신 더 복잡한 분류 기준이 필요한 상황에서는 메서드 레퍼런스를 분류함수로 사용불가하며 
대신 람다 표현식으로 필요한 로직을 구현 해야한다.

#### 6.3.1 다수준 그룹화
```
   private static Map<Dish.Type, Map<CaloricLevel, List<Dish>>> groupDishedByTypeAndCaloricLevel() {
        return menu.stream().collect(
                groupingBy(Dish::getType,  // 요리 종류별
                        groupingBy((Dish dish) -> {  // 칼로리별
                            if (dish.getCalories() <= 400) return CaloricLevel.DIET;
                            else if (dish.getCalories() <= 700) return CaloricLevel.NORMAL;
                            else return CaloricLevel.FAT;
                        } )
                )
        );
    }
```
#### 6.3.2 서브그룹으로 데이터 수집
* 컬렉터 결과를 다른 형식에 적용하기 <br/>
**collectingAndThen : 적용할 컬렉터와 변환 함수를 인수로 받아 다른 컬렉터를 반환**
```
private static Map<Dish.Type, Dish> mostCaloricDishesByTypeWithoutOprionals() {
         menu.stream().collect( groupingBy(Dish::getType, //분류함수(종류에따라 서브스크림 그룹화)
                       collectingAndThen( // 이부분이하는 위에서 그룹화된 서브스크림에 적용된다.
                                maxBy(comparinging(Dish:getCalories)), //감싸인 컬렉터, groupingBy에 대응하는 세값
                       Optional::get)); //변환함수
    }
```
* groupingBy와 함께 사용하는 다른 컬렉터 예제 <br/>
> 1. 그룹으로 분류된 모든 요소에 리듀싱 작업을 수행할때는 팩토리 메서드 groupingBy의 두번째 인수로 전달할 컬렉터 사용
> 2. mapping : 입력 요소를 누적하기전 다양한 형식의 객체를 주어진 형식의 컬렉터에 맞게 편환시켜줌.\

### 6.4 분할
**분할함수**라 불리는 프레디케이트를 분류 함수로 사용하는 특수한 그룹화 기능으로, 불린을 반환하므로 맵의 키 형식은 Boolean이다.

#### 6.4.1 분할의 장점
분할 함수가 반환하는 참, 거짓 두가지 요소의 스트림 리스트를 모두 유지한다.

#### 6.4.2 숫자를 소수와 비소수로 분할하기
1. 소수/비소수 판단 프레디케이트 구현
```
public static boolean isPrime(int candidate) {
        return IntStream.range(2, candidate) // 2부터 candidate미만 사이의 자연수 생성
                        .noneMatch(i -> candidate % i == 0);
    }
```
2. 소수의 대상을 주어진 수의 제곱근 이하의 수로 제한
```
public static boolean isPrime(int candidate) {
        double candidateRoot = Math.sqrt((double) candidate);
        return IntStream.rangeClosed(2, candidate)
                        .noneMatch(i -> candidate % i == 0);
    }
```
3.isPrime메서드를 프레디케이트로 이용, partitioningBy컬렉터로 리듀스해서 소수/비소수 분류하기
```
public static Map<Boolean, List<Integer>> partitionPrimes(int n) {
        return IntStream.rangeClosed(2, n).boxed()
                .collect(partitioningBy(candidate -> isPrime(candidate)));
    }
```
### 6.5 Collector 인터페이스

### 6.6 커스텀 컬렉터를 구현해서 성능 개선하기 
### 6.7 요약
* collect 는 스트림의 요소를 요약 결과로 누적하는 다양한 방법(컬렉터라 불리는)을 인수로 갖는 최종 연산이다.
* 스트림의 요소를 하나의 값으로 리듀스하고 요약하는 컬렉터뿐 아니라 최솟값, 최댓값, 평균값을 계산하는 컬렉터 등이 미리 정의되어 있다.
* 미리 정의된 컬렉터인 groupingBy로 스트림의 요소를 그룹화하거나, partitioningBy로 스트림의 요소를 분할할 수 있다.
* 컬렉터는 다수준의 그룹화, 분할, 리듀싱 연산에 적합하게 설계되어 있다. 
* Collector 인터페이스에 정의된 메서드를 구현해서 커스텀 컬렉터를 개발할 수 있다.
# 