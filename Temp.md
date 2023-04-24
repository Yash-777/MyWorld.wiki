#### Threads

 * `execute(Runnable task):void` crates new thread but not blocks main thread or caller thread as this method return void.
 * `submit(Callable<?>):Future<?>`, `submit(Runnable):Future<?>` crates new thread and blocks main thread when you are using `future.get()`.

```java
public interface Runnable { | public interface Callable<Object> {
    public void run();      |     public Object call() throws Exception;
}                           | }

ExecutorService executor = Executors.newFixedThreadPool(4);
  Future<?> f1r = executor.submit( new RunnableTask(5) );
  // Waits until pool-thread complete, return null upon successful completion.
  System.out.println("F1R : "+ f1r.get());

  Future<Integer> f1c = executor.submit( new CallableTask(5) );
  // Waits until pool-thread complete, returns the result.
  System.out.println("F1C : "+ f1c.get());

executor.shutdown();
```


#### Java 8

#### Stream API

> **_The Streams API will internally decompose your query to leverage the multiple cores on your computer._**

To summarize what we’ve learned so far, working with streams, in general, involves three things: 

 * A datasource (such as a collection) on which to perform a query
 * A chain of intermediate operations, which form a stream pipeline
 * One terminal operation, which executes the stream pipeline and produces a result 

> Intermediate Operation: map(predicate), filter(funciton), sorted(comparator)

Comparator <sup>[Comparable vs comparator](https://stackoverflow.com/a/31244596/5081877), [java8 lambda](https://stackoverflow.com/a/46075163/5081877)</sup>
```java
Collections.sort(names, (s1, s2) -> s1.compareTo(s2));
Collections.sort( empList, Comparator.comparing( Employee::getCreationTime )
                                     .thenComparing( Employee::getName ));

Comparator<Emp> byName = Comparator.comparing(Emp::getName);
List<Emp> collect = list.stream().sorted( byName ).collect(Collectors.toList());

list.steam().collect(
    Collectors.maxBy( Comparator.comparingDouble( Emp::getSal ))
    );
```

```java
String str    = "Hello World";
int strLength = str.length();
IntFunction<String> reverseMapper = (i) -> Character.toString( ( str.charAt( strLength -1 - i) ) );

String reverseString = IntStream.range(0, strLength) // for (int i = 0; i < strLength ; i++) { ... }
		.mapToObj( reverseMapper )                 // array[ lastElement ]
		.collect(Collectors.joining())             // Joining stream of elements together into a String.
		.toString();                               // This object (which is already a string!) is itself returned.

int[] arr2 = {5, 6, 7, 2, 8, 0};
List<Integer> arr2List = Arrays.stream( arr2 )
		               .mapToObj( i -> i )  // int to Integer (AutoBoxing)
		               .collect(Collectors.toList());

StringJoiner joinNames = new StringJoiner(",", "[", "]");   // passing comma(,) and square-brackets as delimiter   
joinNames.add("Yash");
joinNames.add("Yash777");
```

```java
Stream.of(1, 2, 3, 4, 5)          // Stream source
    .filter(x -> x % 2 == 0)      // Intermediate operation  .map(String::toUpperCase)
    .collect(Collectors.toList()) // Terminal operation      .forEach( n -> System.out.println( n.toUpperCase() ) ); .forEach( System.out::println );

Predicate<Integer>            isEven      = (value) -> value % 2 == 0;
BiPredicate<Integer, Integer> isDivisible = (a, b) -> a % b == 0;


List<Integer> list2 = new ArrayList<>(Arrays.asList(1, 2, 3, 4, 5, 6, 6));
int reduceSum = list2.stream()
                     .reduce(0, (value, sum) -> sum += value); // 27
int mapSum = list2.stream()
                  .mapToInt(i -> i).sum(); // 27
long count = list2.stream()
                  .count(); // 7

```

```java
Optional.ofNullable(list)
            .orElseGet(ArrayList::new)
            .stream()

Map<Integer, Long> mapRepeatedCount = list.stream()
                                          .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));

Map<String, List<Emp>> res = empList.stream()
                                    .collect(Collectors.groupingBy(Emp::getCountry));
        
Map<String, Map<String, List<Emp>>> res2 = empList.stream()
                                                  .collect( Collectors.groupingBy(Emp::getCountry, Collectors.groupingBy(Emp::getState) ) );

Map<Integer, String> result = map.entrySet().stream()
    //.sorted(Map.Entry.comparingByKey()) //.sorted(Map.Entry.comparingByValue())
    .sorted(Map.Entry.comparingByValue(Comparator.reverseOrder()))  // HashMap
    //.sorted(Map.Entry.<String, Integer>comparingByValue().reversed()) //LinkedHashMap
    
    //.collect(Collectors.toMap(Map.Entry::getKey, Map.Entry::getValue, (oldValue, newValue) -> oldValue, LinkedHashMap::new)); // sorted stream map
    .collect(Collectors.toMap(k -> k.getKey(), e -> (String) e.getValue())); // Normal Map
```