CHAPTER5. 스트림 활용

5.1 필터링과 슬라이싱
5.1.1 프레디케이트로 필터링
filter메서드는 프레디케이트를 인수로 받아서 프레디케이트와 일치하는 모든 요소를 포함하는 스트림을 반환한다.
List<Dish> vegetaianMenu= menu.stream()
					.filter(Dish::isVegetaian)
					.collect(toList());

5.1.2 고유 요소 필터링
distinct 메서드 지원
List<Integer> nums = Arrays.asList(1,2,1,3,3,2,4);
nums.stream()
	.filter(i -> i %2 ==0)
	.distinct()
	.forEach(System.out::println);

5.1.3 스트림 축소
limit(n) : 주어진 사이즈 이하의 크기를 갖는 새로운 스트림 반환

5.1.4 요소 건너뛰기
skip(n) : n 개만큼 빈 스트림 반환
List<Dish> dishes = menu.stram()
.filter(d -> d.getClories() > 300)
.skip(2)
.collect(toList()); 
>>> 300칼로리 이상요리중 첫 두개건너뜀.

5.2 매핑
5.2.1 스트림의 각 요소에 함수 적용하기
map 메서드 : 함수를 인수로 받아 적용한 결과가 새로운 요소로 매핑된다.

List<String> dishNames = menu.stream()
					.map(Dish::getName)	  >> Stream<String>반환
					.collect(toList());
5.2.2 스트림 평면화
flatmap 메서드 : 스트림의 각 값을 다른 스트림으로 만든 다음에 모든 스트림을 하나의 스트림으로 연결
List<String> unique = words.stream()
				.map(w->w.split(“”)			Stream<String[]>
				.flatMap(Arrays::stream) 		Stream<String>
				.distinct()				Stream<String>
				.collect(Collectors.toList());		List<String>

5.3 검색과 매칭
5.3.1 프레디케이트가 적어도한 요소와 일치 하는지 확인
anyMatch : 최소 하나 , 최종연산(boolean 반환)

5.3.2프레디케이트가 모든 요소와 일치하는지 검사
allMatch : 스트림의 모든 요소가 주어진 프레디케이트와 일치하는지 검사
noneMatch :  주어진 프레디케이트와 일치하는 요소가 없는지 확인

*allMatch, anyMatch, noneMatch >> 쇼트 서킷 기법 (자바의 &&, || 와 유사)

5.3.3 요소 검색
findAny : 현재 스트림에서 임의의 요소 반환

Optional<Dish> dish = menu.stream()
				.filter(Dish::isVegetarian)
				.findAny();
>> 채식요리 선택
※ findAny 는 아무 요소도 반환하지 않을수 있다. null은 쉽게 에러유발 할수 있으므로
자바8에서는 Optional<T> 를 이용해 null과 관련된 버그를 피하고 있다.
(참고) 
isPresent() : Optional이 값을 포함하면  true반환
isPresent(consumer<T> block) : 값이 있으면 블록 실행.

5.3.4 첫번째 요소 찾기
findFirst() : 순서 가 중요할때 (순서가 상관 없다면 findAny() 사용)

5.4 리듀싱
스트림 요소를 조합, 처리해서 값으로 도출하는 작업

5.4.1 요소의 합

<기본식>
int sum = 0;
for(int x : numbers){
	sum += x;
}
-sum변수 초기값0과 + 연산 사용

<람다 사용>
int sum = numbers.stream().reduce(0, (a,b) -> a+b);
-초기값 0, 두 요소를 조합해 새로운 값을 만드는 BinaryOperator<T>, 람다표현식 사용
*초기값 받지 않는 reduce도 있다.
이 경우에는 스트림에 아무요소도 없을수 있으니, Optional<Integer>을 반환한다. 
*곱셈에 적용 :int product = numbers.stream().reduce(1, (a,b) -> a*b); 
*메서드 레퍼런스 사용 : int sum = numbers.stream().reduce(0, Integer::sum);

5.4.2최댓값과 최솟값
초기값 과 스트림 두요소를 합쳐 하나의 값으로 사용하는 람다 필요.
최대값: Optional<Integer> max = number.stream().reduce(Integer::max);
최소값 : Optional<Integer> max = number.stream().reduce(Integer::min);
== Optional<Integer> max = number.stream().reduce((x,y) -> x<y? x:y);

스트림 연산 : 상태없음과 상태 있음
스트림에서 사용되는 각각의 연산들중  sum이나 max와 같은 연산은 누적할 내부상태가 필요. 이러한 연산을 내부 상태를 갖는 연산이라고 간주한다. sorted나 distinct와 같은 연산은
과거의 이력이 필요한 연산으로 모든 요소가 버퍼에 추가 되어있어야한다. 역시
내부상태를 갖는 연산이다.

5.6숫자형 스트림
int calories = menu.stream()
			.map(Dish::getCalories)
			.reduce(0, Integer::sum);  >> 박싱비용 (내부 sum을 위해 언박싱필요)

>>> 숫자 스트림을 효율적으로 처리할수 있는 스트림 필요!!!

5.6.1 기본형 특화 스트림
-스트림 API 는 박싱 비용을 피할수 있도록 int 요소에 특화된 IntStream, double요소에 특화된 DoubleStream, long요소에 특화된 LongStream 제공
-이러한 특화 스트림은 오직 박싱과 관련된 효율성만 제공.
<숫자스트림으로 매핑>
스트림 ⇨ 특화 스트림 : mapToInt, mapToDouble, mapToLong 메서드 사용
예)	stream을 intStream 으로 반환하여 바로 sum!
 int cal = menu.stream()
			.mapToInt(Dish::getCalories) <<< IntStream (Stream<Integer>X)
			.sum();
<객체 스트림으로 복원하기>
특화 스트림 ⇨ 스트림 : boxes 메서드 이용
IntStream intst = menu.stream().mapToint(Dish:getCalories);
Stream<Integer> stream= intStream.boxed();

<기본값: OptionalInt>
기본값이 0, 최대값을 구하는데 스트림에 요소가 없는 상황과 실제 최대값이 0 인경우 구분?
Optional 을 Integer, String 등의 레퍼런스 형식으로 파라미터화할 수 있다. 또한,
OptionalInt, OptionalDouble, OptionalLong 세가지 기본형 특화스트림 버전도 제공
예제)
OptionalInt maxCalories = menu.stream()
				.mapToInt(Dish::getCalories)
				.max();
int max = maxCalories.orElse(1) >> 값이 없을때 최대값 명시

5.6.2 숫자 범위
range() : 시작, 종료값 제외
rangeClosed(): 시작,종료값 포함

5.6.3숫자 스트림 활용 : 피타고라스 수
1)세 수 표현하기
2)좋은 필터링 조합
3)집합 생성
4)b값 생성
5)a값 생성
6)코드 실행
7)개선

5.7 스트림 만들기
일련의 값, 배열, 파일, 함수등을 이용한 다양한 방식으로 스트림 만들기

5.7.1 값으로 스트림 만들기
예 ) Stream<String> stream = Stream.of(“JAva8”, “Lam”, “In”, “Act”);
*스트림 비우기 : Stream<String> emptyStream = Stream.empty();

5.7.2 배열로 스트림 만들기
예)int[] number= {2,3,5,7,11,13}
int sum = Arrays.stream(numbers).sum(); 
5.7.3 파일로 스트림 만들기
예) long uniqueWord =0 ;
	try(Stream<String>lines =
		Files.lines(Paths.get(“data.txt”), Charset.defaultCharset())){
	uniqueWord = lines.flatMap(line -> Arrays.stream(line.split(“ “)))
				.distinct();
				.count();
	}catch(IOException e){
		예외처리;
}

5.7.4 함수로 무한 스트림 만들기
1.Stream.iterate  - 각 과정에서 새로운 값을 생성하면서도 기존 상태를 바꾸지 X (immutable)
2.Stream.generate 
* generate 는 iterate와 달리 생산된 각 값을 연속적으로 계산하지 않는다.
  Supplier<T>를 인수로 받아서 새로운 값을 생산한다.


