## 8.1 가독성과 유연성을 개선하는 리팩토링
#### 8.1.1 코드 가독성 개선
> 가독성이 좋은 코드는 유지보수에 용이하다

#### 8.1.2 익명 클래스를 람다 표현식으로 리팩토링하기
```
//익명클래스사용
public static void main(String[] args) {
		Runnable r1 = new Runnable() {
			public void run() {
				System.out.println("Hello");	
			}
		};
```
```
//람다 표현식 사용
Runnable r2 = () -> System.out.println("Hello");	
```
***익명클래스를 람다표현식으로 바꿀때 주의할점**
1. 익명 클래스에서 사용한 this는 익명클래스 자신을 가리킨다. 람다에서의 this는 람다를 감싸는 클래스를 가리킨다.
2. 익명 클래스는 감싸고 있는 클래스의 변수를 가릴수 있다.
```
int a =10;
Runnable r1 = () -> {
     int a = 2;
     System.out.println(a);    // 익명클래스에서 사용되는 a변수가 이미 클래스 외부에 이미 선언되어있으므로 컴파일 에러!
};

Runnable r2 = new Runnable() {
    public void run() {
     int a = 2;
     System.out.println(a);    // 오류 X
    }
};
```
3.콘텍스트 오버로딩에 따른 모호함 발생 -> 이 경우, 람다표현식내에 명시적 형변환을 이용해서 해결 가능

#### 8.1.3 람다 표현식을 메서드 레퍼런스로 리팩토링하기
***메서드 레퍼런스는 람다표현식보다 가독성이 더 좋다**
```
//람다 표현식
...groupingBy(dish()->
                  if(dish.getCalories() <= 400) return CaloricLevel.DIET;
                  else if(dish.getCalories() <= 700) return CaloricLevel.NOMAL;  
                 ....

//메서드 레퍼런스 = 코드의 의도파악 용이
...groupingBy(dish()::getCalories);
```
***이외에도, comparing, maxBy와 같은 정적 헬퍼 메서드를 활용하거나, <br/>
summingInt등의 컬렉터 API를 활용하여 코드의 의도를 명확하게 만들수 있다.**


#### 8.1.4 명령형 데이터 처리를 스트림으로 리팩토링하기
***반복자를 이용한 컬렉션 처리 코드를 스트림 API로 바꾸는 것이 좋다. -> 코드 의도가 더 명확해짐**

#### 8.1.5 코드 유연성 개선
**동작파라미터화를 이용하여 변화하는 요구사항에 대응**
* 함수형 인터페이스 적용
* 조건부 연기 실행
```
//문제1.logger의 상태노출, 문제2.메세지 로깅할때마다 logger 객체상태 확인
if(logger.isLoggable(Log.FINER){
   logger.finer("Problem:"+getnerateDiagnostic();
}
```
```
//위의 문제1. 해결+ 불필요한 if 문 제거함. but, 로거 비활성시에도 매번 로깅메세지 평가
logger.log(Level.FINER, "Problem:"+getnerateDiagnostic());
```
```
//logger수준이 FINER일때만 메세지 생성
public void log(Level level, Supplier<String> msgSupplier)

logger.log(Level.FINER, ()->"Problem:"+getnerateDiagnostic());
```
* 실행 어라운드
같은 준비, 종료 과정을 반복적으로 수행할때, 실제 자원을 처리하는 코드만 동작 파라미터화 시킴
```
       //processFile 메서드가 BufferedReader를 이용해 다른 동작을 수행할 수 있도록 processFile의 동작을 파라미터화.
       public static String processFile(BufferedReaderProcessor p) throws IOException {
		try(BufferedReader br = new BufferedReader(new FileReader("lambdasinaction/chap3/data.txt"))){
			return p.process(br);
		}
	}
	public interface BufferedReaderProcessor{
		public String process(BufferedReader b) throws IOException;
	}

        // method we want to refactor to make more flexible
	String oneLine = processFile((BufferedReader b) -> b.readLine()); <- 람다 (한번에 한행)
	String twoLines = processFile((BufferedReader b) -> b.readLine() + b.readLine()); <-람다(한번에 두행 읽기)(유연성)
```

## 8.2 람다로 객체지향 디자인 패턴 리팩토링하기
#### 8.2.1 전략(패턴)
#### 8.2.2 템플릿 메서드(패턴)
#### 8.2.3 옵저버(패턴)
#### 8.2.4 의무 체인(패턴)
#### 8.2.5 팩토리(패턴)

## 8.3 람다 테스팅 
#### 8.3.1 보이는 람다 표현식의 동작 테스팅
람다는 익명함수이므로 단위 테스트시 테스트 코드 이름 호출 불가능 
> 람다를 필드에 저장해서 재사용 할수 있다 ??
> 람다표현식은 함수형 인터페이스의 인스턴스를 생성 > 생성된 인스턴스 동작으로 테스팅
#### 8.3.1 람다를 사용하는 메서드의 동작에 집중하라
람다의 목적 : 동작의 캡슐화 


## 8.4 디버깅
## 8.5 요약
* 
* 
* 
* 
* 
* 
