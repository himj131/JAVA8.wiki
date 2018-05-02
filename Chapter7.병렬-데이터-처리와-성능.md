### 7.1 병렬 스트림
* 병렬 스트림이란 ?
> 병렬 스트림이란, 각각의 스레드에서 처리할 수 있도록 스트림 요소를 여러 청크로 분할한 스트림이다. <br/>
> 컬렉션에 parallelStream을 호출하면 병렬스트림이 생성된다. 

#### 7.1.1 순차 스트림을 병렬 스트림으로 변환하기
순차 스트림에 parallel 메서드를 호출하면 기존의 함수형 리듀싱 연산이 병렬로 처리된다.

```java
public static long parallelSum(long n){
   return Stream.iterate(1L, i -> i + 1)
                .limit(n)
                .parallel()  // <--- 스트림을 병렬 스트림으로 변환
                .reduce(0L, Long::sum)
```
순차 스트림에 parallel을 호출해도 스트림 자체에는 아무 변화도 X. <br/>
parallel을 호출하면 이후 연산이 병렬로 수행해야 함을 의미하는 불린 플래그가 설정된다.
반대로 sequential 로 병렬 스트림을 순차 스트림으로 바꿀수 있다. (parallel과 sequential중 최종적으로 호출된 메서드가 전체 파이프 라인에 영향을 준다)

#### 7.1.2 스트림 성능 측정
1. 성능측정 메서드는 함수와 long을 인수로 받는다 
2. 주어진 long값을 이용해서 메서드로 전달된 함수를 10번 반복 수행하면서 시간을 밀리초 단위로 측정하고 그중 가장 짧은 시간을 반환한다.

**for 루프는 저수준으로 작동하며 기본값을 박싱하거나 언박싱할 필요가 없으므로 수행 속도가 빠르다.**<br/>
**따라서 박싱이나 언박싱 과정이 필요하거나 독립적인 청크로 분할하기 어려울 경우 병렬실행보다 순차 실행이 더 효율적이다.**
> 위와같은 문제는 **더 특화된 메서드 사용** 을 통해 해결 할 수 있다. <br/>
> **LongStream.rangeClosed** : 기본형 long을 직접 사용하므로 박싱과 언박싱 오버헤드 문제가 해결됨과 동시에 쉽게 청크로 분할할 수 있는 숫자 범위가 생성된다.

#### 7.1.3 병렬 스트림의 올바른 사용법
**병렬 스트림을 사용하기전 공유된 상태를 바꾸는 알고리즘의 사용을 주의하자**
```java
public static long sideEffectSum(long n) {
        Accumulator accumulator = new Accumulator();
        LongStream.rangeClosed(1, n).forEach(accumulator::add);
        return accumulator.total;
    }
```
```java
 public static class Accumulator {
        private long total = 0;  //<-- 공유하는 total값을 초기화

        public void add(long value) {
            total += value;
        }
    }
```

#### 7.1.4 병렬 스트림 효과적으로 사용하기
* 순차 스트림과 병렬 스트림중 어떤것이 좋을지 모르겠다면 적절한 벤치마크로 직접 성능을 측정하자
* 자동박싱과 언박싱은 성능을 크게 저하시키는 요소이다. 되도록이면 기본형 특화 스트림을 사용하자
* 요소의 순서에 의존하는 연산은 병렬 스트림에서 수행하기엔 비용이 비싸다
* 스트림에서 수행하는 전체 파이프라인 연산 비용을 고려하자 (하나의 요소를 처리하는데 드는 비용이 높을수록 병렬 스트림으로 성능을 개선할 수 있는 가능성이 있음을 의미한다)
* 소량의 데이터는 병렬 스트림으로 효과를 얻을 수 없다
* 스트림을 구성하는 자료구조를 확인하자 (ArrayList를 LinkedList보다 더 효율적으로 분할할수 있다)
* 스트림의 특성과 파이프라인의 중간 연산이 스트림의 특성을 어떻게 바꾸는지 주의하자(필터연산의 경우 스트림길이를 예측할수 없어 효율성을 알수없다)
* 최종연산의 병합과정(combiner 메서드등)의 비용이 비쌀경우 병렬스트림의 효용이 떨어질수 있다

### 7.2 포크/조인 프레임워크
병렬화 할수 있는 작업을 재귀적으로 작은 단위로 분할 -> 서브태스크의 각 결과를 합쳐서 전체결과 생성
**포크/조인 프레임워크에서는 서브태스크를 스레드풀(ForkJoinPool)의 작업자 스레드에 분산 할당하는 ExecutorService인터페이스를 구현한다.**

#### 7.2.1 RecursiveTask 활용
1. 스레드풀을 이용하려면 RecursiveTask<R>의 서브클래스를 만들어야 한다. 
2. RecursiveTask를 정의하기 위해서는 추상메서드 compute를 구현해야한다. 
> compute는 태스크를 서브태스크로 분할하는 로직과 더이상 분할할 수 없을 때 개별 서브태스크의 결과를 생산할 알고리즘을 정의한다.
3. 예제 : 포크/조인 프레임워크를 사용하여 범위의 숫자를 더하기
```java
public class ForkJoinSumCalculator extends RecursiveTask<Long> {  //RecursiveTask 상속으로 사용할 태스크 생성

    public static final long THRESHOLD = 10_000;  //분할 최소 기준값 

    private final long[] numbers;
    private final int start;
    private final int end;

    public ForkJoinSumCalculator(long[] numbers) {
        this(numbers, 0, numbers.length);
    }

    private ForkJoinSumCalculator(long[] numbers, int start, int end) {
        this.numbers = numbers;
        this.start = start;
        this.end = end;
    }

    @Override
    protected Long compute() {
        int length = end - start;   //더할 배열의 길이
        if (length <= THRESHOLD) {
            return computeSequentially();  //분할 최소 기준값보다 작으면 순차적으로 결과 계산
        }
        
        //절반 더하는 서브태스크 생성
        ForkJoinSumCalculator leftTask = new ForkJoinSumCalculator(numbers, start, start + length/2); 
        leftTask.fork();  //ForkJoinPool의 다른 스레드로 새로 생성한 태스크를 비동기로 실행
        //나머지 절반 더하는 서브태스크 생성 
        ForkJoinSumCalculator rightTask = new ForkJoinSumCalculator(numbers, start + length/2, end);
        Long rightResult = rightTask.compute(); // 두번째 서브태스크를 동기실행.  추가분할 있을 수 있다.
        Long leftResult = leftTask.join(); //첫번째 서브태스크의 결과를 읽거나, 아직 결과 없을 경우 대기
        return leftResult + rightResult; // 두 서브태스크의 결과를 조합
    }
    
    // 더 분할할 수 없을대 서브태스크의 결과를 계산하는 단순 알고리즘
    private long computeSequentially() {
        long sum = 0;
        for (int i = start; i < end; i++) {
            sum += numbers[i];
        }
        return sum;
    }

    public static long forkJoinSum(long n) {
        long[] numbers = LongStream.rangeClosed(1, n).toArray();
        ForkJoinTask<Long> task = new ForkJoinSumCalculator(numbers);
        return FORK_JOIN_POOL.invoke(task);
    }
}
```
> (참고) 일반적으로  애플리케이션에서는 둘 이상의 ForkJoinPool을 사용하지 않는다.

* ForkJoinSumCaculator 실행
> * ForkJoinSumCaculator 를 ForkJoinPool로 전달하면 풀의 스레드가 ForkJoinSumCaculator의 compute 메서드를 실행하면서 작업을 수행<br/>
> * comute 메서드는 태스크의 크기가 충분히 작아졌는지 확인하며, 아직 태스크의 크기가 크다고 판단되면 숫자배열을 반으로 분할해서 두개의 새로운 ForkJoinSumCaculator로 할당
> * 다시 ForkJoinPool이 새로 생성된 ForkJoinSumCaculator를 실행<br/>
> * 태스크를 충분히 쪼갠뒤 각 서브태스크는 순차적으로 처리되며 이진트리의 태스크를 루트에서 역순으로 방문하여, 그 부분결과를 합쳐 최종결과를 계산 


#### 7.2.2 포크/조인 프레임워크를 제대로 사용하는 방법
* Join메서드를 태스크에 호출하면 태스크가 생산하는 결과가 준비될 때까지 호출자를 블록 시킨다. 따라서 두 서브태스크가 모두 시작된 다음에 join을 호출해야한다.
* RecursiveTask내에서는 ForkJoinPool의 invoke메서드를 사용하지 말아야한다. (대신 compute나 fork 메서드 직접호출)
* 서브태스크에 fork메서드를 호출해서 ForkJoinPool의 일정을 조절할 수 있다 ?!?!?
* 포크/조인 프레임워크를 이용하는 병렬 계산은 디버깅하기 어렵다. (fork라 불리는 다른 스레드에서 compute를 호출하기때문)
* 포크/조인 프레임워크가 순차처리보다 빠르지 않을 수 있다. 또한 컴파일러 최적화는 병렬 버전보다는 순차버전에 집중될 수도 있다. 

#### 7.2.3 작업 훔치기(work stealing)
**ForkJoinPool의 모든 스레드를 거의 공정하게 분할하는 기법**
> 각각의 스레드는 자신에게 할당된 태스크를 포함하는 이중연결리스트를 참조하면서 작업이 끝날때마다 큐의 헤드에서 다른 태스크를 가져와서 작업을 처리함 <br/>
> 즉, 하나의 스레드 작업이 끝날경우 다른 스레드 큐의 꼬리에서 작업을 훔쳐와 대신 작업함. 이 과정을 재귀적으로 반복.


### 7.3 Spliterator
> Spliterator는 '분할할 수 있는 반복자' 란 의미이다. <br/>
> **병렬작업에 특화된 itertaor**
* Sprilterator 인터페이스
```java
  public interface Splitorator<T>{  // T : Spliterator에서 탐색하는 요소 형식 <br/>
    boolean tryAdvance(Consumer<? super T> action);  //tryAdvance :요소를 하나씩 소비하며 탐색할 요소가 남으면 참을 반환한다.
    Spliterator<T> trySplit();      // 반환한 요소를 분할해서 두번째 Splitorator 생성 
    long estimateSize();            // estimateSize : 탐색해야 할 요소 수 정보를 제공
    int characteristics();          // Spliterator 자체의 특성 집합을 포함하는 int를 반환한다
  }
```

#### 7.3.1 분할 과정
> 1. 첫번째 Splitorator에 trySplit을 호출하면 두번째 Splitorator가 생성됨
> 2. 첫 단계의 두 Splitorator 에서 trySplit을 호출하면 네개의 Splitorator가 생성됨
> 3. trySplit의 결과가 null이 될때(==자료구조를 더이상 분할할수 없을때)까지 위 과정 반복
> 4. 호출한 모든 trySplit 결과가 null이면 재귀 분할 종료

* Spliterator 특성 <br/>
= characteristics 메서드 
> characteristics 메서드는 Spliterator 자체의 특성 집합을 포함하는 int를 반환한다. (이 특성을가지고 Spliterator를 최적화시킴) <br/>
> 예) ORDERED, SIZED, NONNULL, DISTINCT 등

#### 7.3.2 커스텀 Spliterator 구현하기
**(함수형으로 단어 개수 계산하기)**
```java
public static int countWordsIteratively(String s) {
        int counter = 0;
        boolean lastSpace = true;
        for (char c : s.toCharArray()) {     //문자열의 모든 문자를 하나씩 탐색
            if (Character.isWhitespace(c)) {
                lastSpace = true;
            } else {
                if (lastSpace)     //공백문자를 만나면 단어 개수 증가 시킨다.
                counter++;
                lastSpace = Character.isWhitespace(c);
            }
        }
        return counter;
    }
```
**(함수형으로 단어 개수 계산 메서드 재구현하기)** <br/>
1. 스트림은 int, long, double 기본형만 제공하므로 Stream<Character>을 사용해야한다.
```java
Stream<Character> stream = IntStream.range(0, SENTENTCE.length())
                                    .mapToObj(SENTENTCE::charAt);
```

2. 단어수를 계산하는 int변수와 마지막 문자의 공백여부를 기억하는 boolean변수 가 필요하다. 그리고 이들 변수를 캡슐화하는 클래스도 필요하다.
```java
 private static class WordCounter {
        private final int counter;
        private final boolean lastSpace;

        public WordCounter(int counter, boolean lastSpace) {
            this.counter = counter;
            this.lastSpace = lastSpace;
        }

        public WordCounter accumulate(Character c) {  //문자열의 문자를 하나씩 탐색
            if (Character.isWhitespace(c)) {
                return lastSpace ? this : new WordCounter(counter, true);
            } else {
                return lastSpace ? new WordCounter(counter+1, false) : this;   //공백문자 만났을때 단어 개수 증가
            }
        }

        public WordCounter combine(WordCounter wordCounter) {    // 두 WordCounter의 counter값을 더한다.
            return new WordCounter(counter + wordCounter.counter, wordCounter.lastSpace);
        }

        public int getCounter() {
            return counter;
        }
    }
```
**(WordCounter 병렬로 수행하기)**
```java
private static class WordCounterSpliterator implements Spliterator<Character> {

        private final String string;
        private int currentChar = 0;

        private WordCounterSpliterator(String string) {
            this.string = string;
        }

        @Override
        public boolean tryAdvance(Consumer<? super Character> action) {
            action.accept(string.charAt(currentChar++));
            return currentChar < string.length();         // 모든 문자를 반복 탐색
        }

        @Override
        public Spliterator<Character> trySplit() {
            int currentSize = string.length() - currentChar;
            if (currentSize < 10) {
                return null;                              // 순차처리 가능하도록 충분히 작아지면 null을 반환
            }
            for (int splitPos = currentSize / 2 + currentChar; 
                     splitPos < string.length(); splitPos++) {  // 분할할게 남았다면.. 파싱할 문자열의 중간을 분한 위치로 설정
                if (Character.isWhitespace(string.charAt(splitPos))) {   //단어 중간이 잘리지 않도록 다음 공백이 나올때까지 분할 위치를 뒤로 이동
                    Spliterator<Character> spliterator =                 // 처음부터 분할 위치까지 문자열을 파싱할 새로운  WordCounterSpliterator 를 생성 
                         new WordCounterSpliterator(string.substring(currentChar, splitPos));
                    currentChar = splitPos;                          // 이 WordCounterSpliterator의 시작위치를 분할 위치로 설정
                    return spliterator;
                }
            }
            return null;
        }

        @Override
        public long estimateSize() {
            return string.length() - currentChar;
        }

        @Override
        public int characteristics() {
            return ORDERED + SIZED + SUBSIZED + NONNULL + IMMUTABLE;
        }
    }
}
```

**(wordCounterSpliterator 활용)**
```java
 Spliterator<Character> spliterator = new WordCounterSpliterator(s);lastSpace
        Stream<Character> stream = StreamSupport.stream(spliterator, true);
```

### 7.4 요약
* 내부 반복을 이용하면 명시적으로는 다른 스레드를 사용하지 않고도 스트림을 병렬로 처리할 수 있다.
* 간단하게 스트림을 병렬로 처리 할 수 있지만 항상 병렬 처리가 빠른 것은 아니다. 병렬 소프트웨어 동작 방법과 성능은 직관적이지 않을때가 많으므로 병렬 처리를 사용했을 때 성능을 직접 측정해야 한다.
* 병렬 스트림으로 데이터 집합을 병렬 실행할 때 특히 처리해야 할 데이터가 아주 많거나 각 요소를 처리하는 데 오랜 시간이 걸릴때 성능을 높일 수 있다.
* 가능하면 기본형 특화 스트림을 사용하는 등 올바른 자료구조 선택이 어떤 연산을 병렬로 처리하는 것보다 성능적으로 더 큰 영향을 미칠 수 있다.
* 포크/조인 프레임워크에서는 병렬화할 수 있는 태스크를 작은 태스크로 분할한 다음에 분할된 태스크를 각각의 스레드로 실행하며 서브태스크 각각의 결과를 합쳐서 최종 결과를 생산한다.
* Spliterator는 탐색하려는 데이터를 포함하는 스트림을 어떻게 병렬화할 것인지 정의한다.