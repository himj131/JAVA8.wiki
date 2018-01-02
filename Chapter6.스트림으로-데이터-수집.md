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
<pre><code>Comparator<Dish> dishCaloriesComparator = 
		Comparator.comparing(Dish::getCalories);
		
Optional<Dish> mostCaloriesDish =
		 menu.stream()
		     .collect(maxBy(dishCaloriesComparator));</code></pre>

#### 6.2.2 요약 연산
1. Collector 클래스는 Collectors.summingInt라는 특별한 요약 팩토리 메서드제공
2. summingInt 는 객체를 int로 매핑하는 함수를 인수로 받음
3. summingInt의 인수로 전달된 함수는 객체를 int로 매핑한 컬렉터를 반환
4. summingInt가 collect 메서드로 전달되면 요약작업 수행
5. 예제코드
`메뉴 리스트의 총 칼로리를 계산함 <br/>int totalCalories = menu.stream().collect(summingInt(Dish::getCalories));`


### 6.3 그룹화
### 6.4 분할
### 6.5 Collector 인터페이스
### 6.6 커스텀 컬렉터를 구현해서 성능 개선하기 
### 6.7 요약
* collect 는 스트림의 요소를 요약 결과로 누적하는 다양한 방법(컬렉터라 불리는)을 인수로 갖는 최종 연산이다.
* 스트림의 요소를 하나의 값으로 리듀스하고 요약하는 컬렉터뿐 아니라 최솟값, 최댓값, 평균값을 계산하는 컬렉터 등이 미리 정의되어 있다.
* 미리 정의된 컬렉터인 groupingBy로 스트림의 요소를 그룹화하거나, partitioningBy로 스트림의 요소를 분할할 수 있다.
* 컬렉터는 다수준의 그룹화, 분할, 리듀싱 연산에 적합하게 설계되어 있다. 
* Collector 인터페이스에 정의된 메서드를 구현해서 커스텀 컬렉터를 개발할 수 있다.
# 