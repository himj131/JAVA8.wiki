## 8.1 가독성과 유연성을 개선하는 리팩토링
#### 8.1.1 코드 가독성 개선
> 가독성이 좋은 코드는 유지보수에 용이하다

#### 8.1.2 익명 클래스를 람다 표현식으로 리팩토링하기
```java
//익명클래스사용
public static void main(String[] args) {
		Runnable r1 = new Runnable() {
			public void run() {
				System.out.println("Hello");	
			}
		};
```
```java
//람다 표현식 사용
Runnable r2 = () -> System.out.println("Hello");	
```
***익명클래스를 람다표현식으로 바꿀때 주의할점**
1. 익명 클래스에서 사용한 this는 익명클래스 자신을 가리킨다. 람다에서의 this는 람다를 감싸는 클래스를 가리킨다.
2. 익명 클래스는 감싸고 있는 클래스의 변수를 가릴수 있다.
```java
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
```java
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
```java
//문제1.logger의 상태노출, 문제2.메세지 로깅할때마다 logger 객체상태 확인
if(logger.isLoggable(Log.FINER){
   logger.finer("Problem:"+getnerateDiagnostic();
}
```
```java
//위의 문제1. 해결+ 불필요한 if 문 제거함. but, 로거 비활성시에도 매번 로깅메세지 평가
logger.log(Level.FINER, "Problem:"+getnerateDiagnostic());
```
```java
//logger수준이 FINER일때만 메세지 생성
public void log(Level level, Supplier<String> msgSupplier)

logger.log(Level.FINER, ()->"Problem:"+getnerateDiagnostic());
```
* 실행 어라운드
같은 준비, 종료 과정을 반복적으로 수행할때, 실제 자원을 처리하는 코드만 동작 파라미터화 시킴
```java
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
**람다표현식으로 기존의 불필요한 디자인패턴을 제거하거나 간결하게 재구현 해보기**

#### 8.2.1 전략(패턴)
> 전략패턴 : 한 유형의 알고리즘을 보유한 상태에서 런타임에 적절한 알고리즘을 선택하는 기법 <br/>

```java
 public static void main(String[] args) {
        // old school
        Validator v1 = new Validator(new IsNumeric());
        System.out.println(v1.validate("aaaa"));
        Validator v2 = new Validator(new IsAllLowerCase ());
        System.out.println(v2.validate("bbbb"));
    }

interface ValidationStrategy {
        public boolean execute(String s);
    }
    
    //소문자 검증
    static private class IsAllLowerCase implements ValidationStrategy {
        public boolean execute(String s){
            return s.matches("[a-z]+");
        }
    }
    
    //숫자 검증
    static private class IsNumeric implements ValidationStrategy {
        public boolean execute(String s){
            return s.matches("\\d+");
        }
    }

    static private class Validator{
        private final ValidationStrategy strategy;
        public Validator(ValidationStrategy v){
            this.strategy = v;
        }
        public boolean validate(String s){
            return strategy.execute(s); }
    }
```
\> 람다식으로 변형 : 새로운 클래스를 구현할 필요없이 람다 표현식을 직접 전달 <br/>
\> 람다표현식은 '전략'을 캡슐화 한다. 즉 전략 디자인 패턴을 람다표현식으로 대체시킬수 있다.

```java
    // with lambdas
    Validator v3 = new Validator((String s) -> s.matches("\\d+"));
    System.out.println(v3.validate("aaaa"));
    Validator v4 = new Validator((String s) -> s.matches("[a-z]+"));
    System.out.println(v4.validate("bbbb"));
```

#### 8.2.2 템플릿 메서드(패턴)
> 템플릿 패턴 : 한 알고리즘에 대해 이를 조금 수정하여 적용해야 할때 사용하는 패턴<br/>
```java
 abstract class OnlineBanking {
    public void processCustomer(int id){
        Customer c = Database.getCustomerWithId(id);
        makeCustomerHappy(c);
    }
    abstract void makeCustomerHappy(Customer c);


    // dummy Customer class
    static private class Customer {}
    // dummy Datbase class
    static private class Database{
        static Customer getCustomerWithId(int id){ return new Customer();}
    }
 }
```
```java
    // makeCoutomerHappy의 메서드 시그너처와 일치하도록 두번째인수추가.
    public void processCustomer(int id, Consumer<Customer> makeCustomerHappy){
        Customer c = Database.getCustomerWithId(id);
        makeCustomerHappy.accept(c);
    }
    //onlineBanking  클래스의 상속없이 람다표현식을 파라미터로 전달해 다양한 동작 추가
    public static void main(String[] args) {
        new OnlineBankingLambda().processCustomer(1337, (Customer c) -> System.out.println("Hello!"));
    }
```

#### 8.2.3 옵저버(패턴)
> 옵저버 패턴 : 어떤 이벤트가 발생했을 때 한 객체(subject)가 다른 객체리스트(observer)에 자동으로 알림을 보내야 할때 사용하는 디자인 패턴
```java
interface Observer{
        void inform(String tweet);
    }

    interface Subject{
        void registerObserver(Observer o);
        void notifyObservers(String tweet);
    }
     
    // 포함하는 키워드 내용에 따른 다양한 Observer 정의
    static private class NYTimes implements Observer{
        @Override
        public void inform(String tweet) {
            if(tweet != null && tweet.contains("money")){
                System.out.println("Breaking news in NY!" + tweet);
            }
        }
    }

    static private class Guardian implements Observer{
        @Override
        public void inform(String tweet) {
            if(tweet != null && tweet.contains("queen")){
                System.out.println("Yet another news in London... " + tweet);
            }
        }
    }

    static private class LeMonde implements Observer{
        @Override
        public void inform(String tweet) {
            if(tweet != null && tweet.contains("wine")){
                System.out.println("Today cheese, wine and news! " + tweet);
            }
        }
    }
    // 옵저버 등록 >> 각 옵저버에 알림
    static private class Feed implements Subject{
        private final List<Observer> observers = new ArrayList<>();
        public void registerObserver(Observer o) {
            this.observers.add(o);
        }
        public void notifyObservers(String tweet) {
            observers.forEach(o -> o.inform(tweet));
        }
    } 
```
\> 람다식으로 변형 : 새로운 클래스(다양한 Observer)를 구현할 필요없이 람다 표현식을 직접 전달한다. <br/>
\> 옵저버가 상태값을 갖거나, 복잡하다면 람다표현식보다는 기존 클래스 구현방식을 이용한다.
```java
    feedLambda.registerObserver((String tweet) -> {
        if(tweet != null && tweet.contains("money")){
            System.out.println("Breaking news in NY! " + tweet); }
    });
    feedLambda.registerObserver((String tweet) -> {
        if(tweet != null && tweet.contains("queen")){
            System.out.println("Yet another news in London... " + tweet); }
    });
    feedLambda.notifyObservers("Money money money, give me money!");  //첫번째 옵저버가 실행됌.
```
#### 8.2.4 의무 체인(패턴)
> 의무체인 패턴 : 작업처리 객체의 체인을 만들때 사용
```java
static private abstract class ProcessingObject<T> {
        protected ProcessingObject<T> successor;

        public void setSuccessor(ProcessingObject<T> successor) {
            this.successor = successor;
        }

        public T handle(T input) {
            T r = handleWork(input);
            if (successor != null) {
                return successor.handle(r);
            }
            return r;
        }

        abstract protected T handleWork(T input);
    }

    static private class HeaderTextProcessing
            extends ProcessingObject<String> {
        public String handleWork(String text) {
            return "From Raoul, Mario and Alan: " + text;
        }
    }

    static private class SpellCheckerProcessing
            extends ProcessingObject<String> {
        public String handleWork(String text) {
            return text.replaceAll("labda", "lambda");
        }
    }

        ProcessingObject<String> p1 = new HeaderTextProcessing();
        ProcessingObject<String> p2 = new SpellCheckerProcessing();
        p1.setSuccessor(p2);    // 두 작업처리 객체 연결
        String result1 = p1.handle("Aren't labdas really sexy?!!");
        System.out.println(result1);
```

\> 람다표현식, UnaryOperator<String>(단항연산), andThen 메서드를 이용해 간단히 표현 가능
```java
       UnaryOperator<String> headerProcessing =
                (String text) -> "From Raoul, Mario and Alan: " + text;
        UnaryOperator<String> spellCheckerProcessing =
                (String text) -> text.replaceAll("labda", "lambda");
        Function<String, String> pipeline = headerProcessing.andThen(spellCheckerProcessing);
        String result2 = pipeline.apply("Aren't labdas really sexy?!!");
        System.out.println(result2);
```
#### 8.2.5 팩토리(패턴)
> 팩토리 패턴 : 인스턴스화 로직을 클라이언트에 노출하지 않고 객체를 만들때 사용하는 패턴
```java
    static private class ProductFactory {
        public static Product createProduct(String name){
            switch(name){
                case "loan": return new Loan();
                case "stock": return new Stock();
                case "bond": return new Bond();
                default: throw new RuntimeException("No such product " + name);
            }
        }
  // 생성자와 설정을 외부로 노출하지 않고 단순하게 생성할수 있다.
  Product p1 = ProductFactory.createProduct("loan");
```
\> 메서드레퍼런스를 이용해서 다양한 상품을 인스턴스화 할수 있다.
```java
   // 상품명을 생성자로 연결하는 Map을 만들어서 코드를 재구현
   final static private Map<String, Supplier<Product>> map = new HashMap<>();
    static {
        map.put("loan", Loan::new);
        map.put("stock", Stock::new);
        map.put("bond", Bond::new);
    }
       // 다양한 상품 인스턴스화 
       public static Product createProductLambda(String name){
            Supplier<Product> p = map.get(name);
            if(p != null) return p.get();
            throw new RuntimeException("No such product " + name);
        }
```
## 8.3 람다 테스팅 
#### 8.3.1 보이는 람다 표현식의 동작 테스팅
람다는 익명함수이므로 단위 테스트시 테스트 코드 이름 호출 불가능 
> 람다를 필드에 저장해서 재사용 할수 있다 ?? <br/>
> 람다표현식은 함수형 인터페이스의 인스턴스를 생성 > 생성된 인스턴스 동작으로 테스팅

#### 8.3.2 람다를 사용하는 메서드의 동작에 집중하라
람다의 목적 : 동작의 캡슐화<br/>
> 람다 표현식 자체 테스트보다는, 람다를 사용하는 메서드의 동작이 잘 작동하는지 대신 테스트 한다.

#### 8.3.3 복잡한 람다를 개별 메서드로 분할하기
복잡한 람다표현식 테스트시, 람다표현식을 메서드 레퍼런스로 바꾸어 테스트한다.

#### 8.3.4 고차원 함수 테스팅
고차원함수(함수를 인수로 받거나 다른함수를 반환하는 메서드)의 경우 메서드가 람다로인수를 받을때 다른람다를 이용하여 메서드의 동작을 테스트한다.
```java
// filter메서드 테스트시 프레디케이트를 이용
@Test
public void testFilter() throws Exception{
   List<Integer> numbers = Arrays.asList(1,2,3,4);
   List<Integer> even = filter(numbers , i-> i%2 ==0 );  
   assertEquals(Arrays.asList(2,4), even);
}
```

## 8.4 디버깅
#### 8.4.1 스택 트레이스 확인
> 프로그램이 메서드를 호출할 때마다 프로그렘에서의 호출위치, 호출할때의 인수값, 호출된 메서드의 지역변수 등을 포함한 호출 정보가 생성되고 이들 정보가 스택 프레임에 담긴다.

***람다와 스택 트레이스**
> \* 메서드 레퍼런스를 사용해도 스택 트레이스에는 메서드명이 나타나지 않는다. <br/>
> \* 대신 컴파일러가 람다를 참조하는 이름을 만들어내 표현한다.(예) at Debugging$$Lamda$5...등)<br/>
> \* 메서드 레퍼런스를 사용하는 클래스와 같은곳에 선언되어 있는 메서드를 참조할 때는 메서드 레퍼런스 이름이 스택트레이스에 나타난다.

#### 8.4.2 정보 로깅
* **peek : 스트림의 각요소를 소비한 것처럼 동작실행. 확인한 요소는 파이프라인의 다음연산으로 전달** <br/>
파이프 라인의 각각의 연산(map, filter등)뒤에 **_.peek(실행로직)_** 를 사용하여 값이나 상태를 확인가능.

## 8.5 요약
* 람다 표현식으로가독성이 좋고 더 유연한 코드를 만들 수 있다.
* 익명 클래스는 람다 표현식으로 바꾸는 것이 좋다. 하지만 이때 this, 변수 섀도등 미묘하게 의미상 다른 내용이 있음을 주의하자. 메서드 레퍼런스로 람다 표현식보다 더 가독성이 좋은 코드를 구현할 수 있다.
* 반복적으로 컬렉션을 처리하는 루틴은 스트림 API로 대체할 수 있을지 고려하는 것이 좋다.
* 람다 표현식으로 전략, 템플릿 메서드, 옵저버, 의무 체인, 팩토리 등의 객체지향 디자인 패턴에서 발생하는 불필요한 코드를 제거할 수 있다.
* 람다 표현식도 단위 테스트를 수행할 수 있다. 하지만 람다 표현식 자체를 테스트하는 것보다는 람다 표현식이 사용되는 메서드이 동작을 테스트하는 것이 바람직하다.
* 복잡한 람다 표현식은 일반 메서드로 재구현할 수 있다.
* 람다 표현식을 사용하면 스택 트레이스를 이해하기 어려워진다.
* 스트림 파이프라인에서 요소를 처리할 때 peek 메서드로 중간값을 확인할 수 있다.
