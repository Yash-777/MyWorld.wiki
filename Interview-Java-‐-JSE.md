> Type casting: 
 * Primitive casting **`(primitive ↔ primitive)`**
    * Widening (int → double) : Automatic Converting smaller data type → larger data type. No data loss
    * Narrowing (double → int) : Manual (explicit cast required) as Converting larger data type → smaller data type. Possible data loss
    ```java
    byte → short → int → long → float → double
                ↑
              char
    ```
 * Reference type casting **`(Object → Object) | (reference ↔ reference)`**
    * Upcasting (Child → Parent) (automatic & safe)
    * Downcasting (Parent → Child)
> Type Conversion:
 * Boxing: Auto Converting a `primitive type → wrapper object`
 * Unboxing: Converting a wrapper object → primitive type

----


#### [`java.util.stream` API](https://docs.oracle.com/javase/8/docs/api/java/util/stream/Stream.html)

In Java, streams are a powerful API introduced in Java 8 that enable **functional-style operations** on sequences of elements, such as collections or arrays, **without modifying the original data source**.



 * **Stream** = single processing pipeline, Uses one thread.
 * **Parallel Stream** = multiple pipelines running at the same time using multiple threads (ForkJoinPool). JVM decides the number of threads based on available CPU cores

Stream Pipeline Stages:

<table>
  <tr>
    <th>Type of Stream<br/><code>stream() / parallelStream()<code> creates a stream from the collection</th>
    <th>Intermediate operations → lazy, return a Stream<br/><code>filter()</code> keeps only elements matching a predicate<br/><code>map()</code> transforms each element</th>
    <th>Terminal operations <br/>→ trigger execution, return result/value or void<br/><code>collect()</code> gathers the results into a collection</th>
  </tr>

  <tr>
    <td>
→ Provides data (collection, array, I/O, etc.) to create a stream.
      <pre lang="java">
myList       // Source
.stream()  // Sequential Stream
      </pre>
→ Execution mode can be modified by the <code>BaseStream.sequential() or BaseStream.parallel()</code> methods
      <pre lang="java">
.stream().parallel()
(or)
.parallelStream().sequential()
      </pre>
    </td>
    <td>
→ Take the stream of data from the pipeline (lazy - not executed immediately)<br/>
→ Perform intermediate processing (e.g., filter, map)<br/>
→ Return a new stream to the pipeline
      <pre lang="java">
 .filter(n -> n > 10)  // Intermediate operation
 .map(n -> n * 2)      // Intermediate operation
      </pre>
→ Predicate<T> - Boolean Values Function → used in filter(...)<br/>
→ Function<T, R> - function on apply transforms T → R → used in map(...)
      <pre lang="java">
Predicate<Integer> greaterThan10 = n -> n > 10;
Function<Integer, Integer> doubleValue = n -> n * 2;
  .filter(greaterThan10)
  .map(doubleValue)
      </pre>
    </td>
    <td>
→ Triggers execution<br/>
→ Produces the final result (print, collect, reduce)
      <pre lang="java">
.forEach(System.out::println);
  (or)
.forEach( (e) -> { System.out.println(e); } );
      </pre>
    </td>
  </tr>
</table>

<ul>Stream pipelines may execute either sequentially(one thread) or in parallel(multiple threads).
<li>→ Streams are created with an initial choice of sequential or parallel execution.
<ul>For example <li><code>Collection.stream()</code> creates a <i>sequential stream</i><li><code>Collection.parallelStream()</code> creates a <i>parallel one</i>.</ul>
<li>→ This choice of execution mode may be modified by the <code>BaseStream.sequential() or BaseStream.parallel()</code> methods, and may be queried with the <code>BaseStream.isParallel()</code> method.
</ul>

----

<table>
  <tr>
    <th><code>Arrays.asList() → Java 5+</code></th>
    <th><code>List.of() → Java 9+</code></th>
  </tr>
  <tr>
  <td>
      <pre lang="java">
// int[] or Integer[]
Integer[] numbersArr = {5, 10, 15, 20, 7, 2}; // {} syntax → array
// Collection
List<Integer> numbersList = 
	Arrays.asList(5, 10, 15, 20, 7, 2); // Java 5+ : Arrays.asList() → List
Integer[] numbersListArr = numbersList.toArray( new Integer[0] );
      </pre>
    </td>
    <td>
<ul> <code>List.of()</code> creates an immutable list with fixed elements and does not allow null values.
<li>✅ Immutable list (cannot be modified)
<li>❌ <code>add(), remove(), set()</code> → throw UnsupportedOperationException
<li>❌ Does not allow null values
</ul>
	  <pre lang="java">
List<Integer> immutableList = List.of(5, 10, 15, 20, 7, 2); // Java 9+ 
immutableList.add(25);   // ❌ Runtime exception
//
List<Integer> mutableList = new ArrayList<>( immutableList );
mutableList.add(25); // ✅ works
      </pre>
    </td>
  </tr>
</table>

<table>
  <tr>
    <th>Stream
	<ul>Stream<T> works with objects (wrapper / class types)
<li> <code>👉 Stream&lt;Character&gt;, Stream&lt;Integer&gt;, Stream&lt;String&gt;</code></ul></th>
    <th>Example</th>
  </tr>

  <tr>
    <td>
<b>Primitives</b> are handled by special streams:
<br/><code>IntStream / LongStream / DoubleStream</code>
<br/><br/><br/>
<code>Stream&lt;Integer&gt; → for wrapper classes</code>
    </td>
    <td>
      <pre lang="java">
//Primitive values
IntStream    ofInt    = IntStream.of(1, 2, 3);
IntStream    ofChar   = IntStream.of('Y', 'a', 's', 'h');
LongStream   ofLong   = LongStream.of(1L, 2L);
DoubleStream ofDouble = DoubleStream.of(1.0, 2.0);
      </pre>
    </td>
  </tr>
  <tr>
    <td>
<ul><b>Character / String</b> → Stream<br/>
<li><code>String (words)</code><br/>&nbsp;→ <code>Arrays.stream(str.split(",")) : Stream&lt;String&gt;</code>
<li><code>String (characters)</code> → <code>str.chars() : IntStream</code>
<li><code>String → Character</code><br/>&nbsp;→ <code>str.chars().mapToObj(c -> (char) c) : Stream&lt;Character&gt;</code>
<br/>&nbsp;<b><code>Convert primitive → object</code> using mapToObj()</b>
</ul>
<br/><code>String orElseStr = Optional.ofNullable(str).orElse("");</code>
<br/>This avoids <code>NullPointerException</code> cleanly 👍
    </td>
    <td>
      <pre lang="java"> 
String str = &quot;Yash&quot;;
//
// String → IntStream (mapToObj → convert each int to Character) → Stream&lt;Character&gt;
// Stream<Character> from char[] (str.toCharArray())
char[] charArray = str.toCharArray();
Stream&lt;Character&gt; stream =
        IntStream.range(0, charArray.length)
                 .mapToObj(i -&gt; charArray[i]);
// Cleaner & recommended (from String directly)
IntStream chars = str.chars();
Stream&lt;Character&gt; streamIntChars = chars.mapToObj(c -&gt; (char) c);
//
// String → Stream (using split)
String[] splitStr = str.split(&quot;,&quot;);
Stream&lt;String&gt; streamStrSplit = Arrays.stream( splitStr );
      </pre>
    </td>
  </tr>
  <tr>
    <td>
<ul><b>Array</b> → Stream<br/>
<ul>
<li>Array (Object)	  → <code>Arrays.stream(arr) : Stream&lt;T&gt;</code>
<li>Array (Primitive) → <code>Arrays.stream(intArr) : IntStream</code>
</ul>
    </td>
    <td>
      <pre lang="java">
String[] splitStr = str.split(",");
Stream<String> streamStrSplit 
	= Arrays.stream( splitStr );
	//or
	= Stream.of( splitStr );
//
int[] numbersArr = {5, 10, 15, 20, 7, 2}; // {} syntax → array
IntStream ofIntArr = Arrays.stream(numbersArr);
      </pre>
    </td>
  </tr>
  <tr>
    <td>
<ul><b>Collection</b> → Stream<br/>
<ul>
<li><code>list.stream() : Stream&lt;T&gt;</code>
<li><code>set.stream() : Stream&lt;T&gt;</code>
<li><code>queue.stream() : Stream&lt;T&gt;</code>
</ul>
    </td>
    <td>
      <pre lang="java">
List<String> list = null; // or maybe empty
Collection<String> safeList =
        Optional.ofNullable(list).orElse(Collections.emptyList());
safeList.stream().forEach(System.out::println);
//
Set<Integer> set = null; // or maybe empty
Collection<Integer> safeSet =
        Optional.ofNullable(set).orElse(Collections.emptySet());
safeSet.stream().forEach(System.out::println);
      </pre>
    </td>
  </tr>
  <tr>
    <td>
<ul><b>Map</b> → Stream<br/>
<ul>
<li>Map (entries) <code>map.entrySet().stream() : Stream&lt;Map.Entry&lt;K,V&gt;&gt;</code>
<li>Map (keys)    <code>map.keySet().stream() : Stream&lt;K&gt;</code>
<li>Map (values)  <code>map.values().stream() : Stream&lt;V&gt;</code>
</ul>
      <pre lang="java">
Map<Integer, String> map = Map.of(
        1, "Apple",
        2, "Banana",
        3, "Cherry"
);
      </pre>
    </td>
    <td>
      <pre lang="java">
//✅ Map entries → Stream<Map.Entry<K, V>>
map.entrySet()
   .stream()
   .forEach(e ->
        System.out.println(e.getKey() + " = " + e.getValue()));
//✅ Map keys → Stream<K>
map.keySet()
   .stream()
   .forEach(System.out::println);
//✅ Map values → Stream<V>
map.values()
   .stream()
   .forEach(System.out::println);
      </pre>
    </td>
  </tr>
</table>

----

Runnable: `class` vs `anonymous class` vs `lambda`.

<table>
  <tr>
    <th>Using a concrete class (Task)</th>
    <th>Using an anonymous inner class</th>
    <th>Using a lambda expression</th>
  </tr>

  <tr>
    <td>
We create a <b>separate class that implements `Runnable` and override `run()`</b>. An object of this class is passed to `Thread`. This approach is verbose but reusable and suitable when the logic is complex or used in multiple places.
      <pre lang="java">
public class Task implements Runnable {
  @Override public void run() {
    System.out.println("Running...")
  }
}
// Usage
Thread t = new Thread( new Task() );
t.start()
      </pre>
    </td>
	<td>
We <b>implement `Runnable` inline without creating a named class</b>. This reduces the number of classes but still has boilerplate code. Commonly used before Java 8 for one-time implementations.
      <pre lang="java">
Runnable anonymusFun = new Runnable() {
  @Override public void run() {
	System.out.println("Running...")
  }
};
// Usage
Thread t2 = new Thread( anonymusFun );
t2.start();
      </pre>
    </td>
    <td>
<b>Since `Runnable` is a functional interface (only one abstract method), we can use a lambda</b>. It is the most concise, readable, and preferred approach in Java 8+ for simple tasks.
      <pre lang="java">
Runnable lambda = () -> System.out.println("Running...");
// Usage
Thread t3 = new Thread( lambda );
t3.srart();
//
// ### Runnable with stream (start threads)
List&lt;Runnable&gt; tasks = List.of(
        () -> System.out.println("Task 1"),
        () -> System.out.println("Task 2")
);
tasks.stream()
     .forEach(r -> new Thread(r).start());
      </pre>
    </td>
  </tr>
  <tr>
    <td>
      <pre lang="java">
class Task implements Callable<Integer> {
    public Integer call() throws Exception {
        return 100;
    }
}
// Usage
ExecutorService ex = Executors.newSingleThreadExecutor();
Future&lt;Integer&gt; f = ex.submit( new Task() );
System.out.println(f.get());
ex.shutdown();
      </pre>
    </td>
	<td>
      <pre lang="java">
Callable&lt;Integer&gt; callableTask = new Callable&lt;Integer&gt;() {
    public Integer call() {
        return 200;
    }
}
// Usage
ExecutorService ex = Executors.newSingleThreadExecutor();
Future&lt;Integer&gt; f = ex.submit( callableTask );
System.out.println(f.get());
ex.shutdown();
      </pre>
    </td>
    <td>
      <pre lang="java">
Callable&lt;Integer&gt; callableTask = () -&gt; 300;
// Usage
ExecutorService ex = Executors.newSingleThreadExecutor();
Future&lt;Integer&gt; f = ex.submit( callableTask );
System.out.println(f.get());
ex.shutdown();
//
// ### Callable with stream (submit tasks)
List&lt;Callable&lt;Integer&gt;&gt; tasks = List.of(
        () -&gt; 10,
        () -&gt; 20,
        () -&gt; 30
);
ExecutorService ex = Executors.newFixedThreadPool(3);
List&lt;Future&lt;Integer&gt;&gt; results =
        tasks.stream()
             .map(ex::submit)
             .toList();
for (Future&lt;Integer&gt; f : results) {
    System.out.println(f.get());
}
ex.shutdown();
      </pre>
    </td>
  </tr>
  <tr>
    <td>
      <pre lang="java">
class Task implements Supplier<Integer> {
    public Integer get() {
        return 100;
    }
}
//
CompletableFuture&lt;Integer&gt; cf =
        CompletableFuture.supplyAsync(new Task());
//
System.out.println(cf.join());
      </pre>
    </td>
	<td>
      <pre lang="java">
Supplier taskSupplier = new Supplier<Integer>() {
            public Integer get() {
                return 200;
            }
        };
//
CompletableFuture&lt;Integer&gt; cf = 
    CompletableFuture.supplyAsync( taskSupplier );
System.out.println(cf.join());
      </pre>
    </td>
    <td>
      <pre lang="java">
Supplier taskSupplier = () -&gt; 300;
//
CompletableFuture&lt;Integer&gt; cf = 
    CompletableFuture.supplyAsync( taskSupplier );
System.out.println(cf.join());
//
// ### CompletableFuture with Stream (launch async tasks)
Function&lt;Integer, Supplier&lt;Integer&gt;&gt; taskSupplier = n -&gt; () -&gt; n * 2;
List&lt;CompletableFuture&lt;Integer&gt;&gt; futures =
        List.of(10, 20, 30).stream()
            //.map(n -&gt; CompletableFuture.supplyAsync( () -&gt; n * 2 ))
            .map(n -&gt; CompletableFuture.supplyAsync( taskSupplier.apply(n) ))
            .toList();
List&lt;Integer&gt; results =
        futures.stream()
               .map(CompletableFuture::join)
               .toList();
System.out.println(results); // [20, 40, 60]
      </pre>
    </td>
  </tr>
</table>

<details>
<summary>Task with <code>Runnable → Callable → CompletableFuture → parallelStream</code></summary>

Aspect | Runnable<br/>`──► fire-and-forget (no result)` | Callable<br/>`──► background task (returns result)` | CompletableFuture<br/>`──► async + chaining + non-blocking` | parallelStream<br/>`──► data-parallel processing`
-- | -- | -- | -- | --
Purpose | Run task | Run task + result | Async workflow | Parallel data processing
Returns value | ❌ | ✅ | ✅ | ✅
Exception handling | ❌ | ✅ (checked) | ✅ (exceptionally / handle) | ⚠️ Limited
Blocking | ❌ | ✅ get() | ❌ optional join() | ❌ (terminal op blocks)
Chaining | ❌ | ❌ | ✅ (thenApply, thenCompose) | ❌
Thread control | Manual | ExecutorService | Custom Executor | ForkJoinPool
Best for | Fire-and-forget | Background task | Microservices / async I/O | CPU-bound collections
Avoid when | Need result | Need chaining | Simple tasks | I/O or blocking calls


Using CompletableFuture (BEST choice) 🏆 : Complex async workflow `REST / DB / I/O calls`

```java
CompletableFuture<User> userFuture =
        CompletableFuture.supplyAsync(() -> userClient.getUser(orderId));

CompletableFuture<Inventory> inventoryFuture =
        CompletableFuture.supplyAsync(() -> inventoryClient.getInventory(orderId));

CompletableFuture<Price> priceFuture =
        CompletableFuture.supplyAsync(() -> pricingClient.getPrice(orderId));

CompletableFuture<OrderResponse> orderFuture =
        CompletableFuture.allOf(userFuture, inventoryFuture, priceFuture)
            .thenApply(v -> new OrderResponse(
                    userFuture.join(),
                    inventoryFuture.join(),
                    priceFuture.join()
            ));

OrderResponse response = orderFuture.join();
```

</details>

----


What is a Lambda Expression?

<table>
  <tr>
    <th>Statement</th>
    <th>Syntax</th>
  </tr>

  <tr>
    <td>
<ul>
<li>A lambda expression is a short, <b>anonymous function that represents an implementation of a functional interface.</b>
<li>A lambda can <b>only be used with a functional interface</b>.
<li>Introduced in Java 8, lambdas let you write less boilerplate code.
</ul>
    </td>
    <td>
      <pre lang="java">
(parameters) -> expression
(or)
(parameters) -> { statements }
      </pre>
    </td>
  </tr>
</table>

----

**Functional interface** : An interface with exactly one abstract method.

> `Predicate vs Function vs Consumer vs Supplier`

<table>
  <tr>
    <th>@FunctionalInterface</th>
    <th>Examples 👇</th>
  </tr>

  <tr>
    <td>
<ul><code>Predicate&lt;T&gt;</code> is used in <code>filter()</code> to test a condition and decide whether an element should be kept or removed.
<li> → 👉 used in <code>filter()</code> → returns boolean
</ul>
      <pre lang="java">
// Predicate<T> 👉 Checks a condition, returns boolean 📌 Used for filtering
@FunctionalInterface
public interface Predicate<T> {
    boolean test(T t);
}
//
// Primitive version of Predicate<Integer>
@FunctionalInterface
public interface IntPredicate {
    boolean test(int value);
}
@FunctionalInterface
public interface LongPredicate {
    boolean test(long value);
}
@FunctionalInterface
public interface DoublePredicate {
    boolean test(double value);
}
//
// -------------------------------------------------------------------------
// BiPredicate<T, U> : BiPredicate<T, U>
@FunctionalInterface
public interface BiPredicate<T, U> {
    boolean test(T t, U u);
}
      </pre>
    </td>
    <td>
      <pre lang="java">
Predicate<Integer> isEven = n -> n % 2 == 0;
System.out.println(isEven.test(10)); // true
// -------------------------------------------------------------------------
// Using negate()
IntPredicate isOdd_Negate = isEven.negate();
System.out.println("IntPredicate.negate(): "+isOdd_Negate.test(10));  // false
//
//Chaining with and(), or() for the same Primitive type.
IntPredicate isGreaterThan10 = n -> n > 10;
IntPredicate evenAndGreaterThan10 = isEven.and(isGreaterThan10);  // and()
System.out.println("IntPredicate.and(): "+evenAndGreaterThan10.test(12)); // true
//
LongPredicate isOdd = n -> n % 2 != 0;
System.out.println("LongPredicate: "+isOdd.test(11)); // true
LongPredicate isOdd_Negate2 = isOdd.negate();
System.out.println("LongPredicate.negate(): "+isOdd_Negate2.test(11)); // false
//
// -------------------------------------------------------------------------
BiPredicate<Integer, Integer> isGreater = (a, b) -> a > b;
System.out.println("Validation Logic:"+isGreater.test(10, 5)); // true
      </pre>
    </td>
  </tr>
  <tr>
    <td>
<ul><code>Function&lt;T, R&gt;</code> is used in <code>map()</code> to transform an element of type T into a result of type R.
<li> → 👉 used in <code>map (type change)</code> → “Transform something” → result
<li> → changes type (If input type ≠ output type → <code>Function</code>)
</ul>
      <pre lang="java">
//Function<T, R> 👉 Transforms input into output
@FunctionalInterface
public interface Function<T, R> {
	// <T> input and <R> result of the function.
	R apply(T t);
}
// Primitive specializations (more efficient 🚀)
@FunctionalInterface
public interface IntFunction<R> {
    R apply(int value);
}
@FunctionalInterface
public interface LongFunction<R> {
    R apply(long value);
}
@FunctionalInterface
public interface DoubleFunction<R> {
	R apply(double value);
}
//
// -------------------------------------------------------------------------
// Function that accepts two arguments and produces a result.
// T - first argument, U - second argument, R - result
@FunctionalInterface
public interface BiFunction<T, U, R> {
    R apply(T t, U u);
}
// 🧠 Used when result depends on two parameters
      </pre>
    </td>
    <td>
      <pre lang="java">
Function<Integer, Integer> sum = e -> e + 2;
System.out.println(sum.apply(5)); // 7
// -------------------------------------------------------------------------
IntStream    ofInt    = IntStream.of(1, 2, 3);
IntStream    ofChar   = IntStream.of('Y', 'a', 's', 'h');
LongStream   ofLong   = LongStream.of(1L, 2L);
DoubleStream ofDouble = DoubleStream.of(1.0, 2.0);
//
// AutoBox from primitive-type (int) to wrapper-class (Integer)
IntFunction<Integer> intAutoBoxFunction = i -> (int) i;
System.out.println("AutoBoxFunction (int) :"+ intAutoBoxFunction.apply('a') );
// widening primitive-type (char → int) then AutoBox (int → Integer)
IntFunction<Character> charWidenAutoBoxFunciton = c -> (char) c;
System.out.println("Widening → AutoBoxFunction (char) :"+ charWidenAutoBoxFunciton.apply('a') );
//
LongFunction<Long> longAutoBoxFunciton = c -> (long) c;
System.out.println("AutoBoxFunction (long) :"+ longAutoBoxFunciton.apply( 2L ) );
//
DoubleFunction<Double> doubleAutoBoxFunciton = d -> (double) d;
System.out.println("AutoBoxFunction (double) :"+ doubleAutoBoxFunciton.apply( 2.09000099d ) ); // 2.09000099
// A float: 32 bits and ~7 decimal digits precision [float f = 2.09000099f → as 7 decimal uses 2.090001106262207 ← closest float value]
System.out.println("Widening → AutoBoxFunction (float) :"+ doubleAutoBoxFunciton.apply( 2.09000099f ) ); // 2.090001106262207
//
// -------------------------------------------------------------------------
BiFunction<Integer, Integer, Integer> sum = (a, b) -> a + b;
System.out.println("BiFunction combine two values:"+sum.apply(5, 3)); // 8
//🔥 Very common in streams / factories - build an object
BiFunction<String, Integer, Employee> employeeCreator = Employee::new;
Employee emp = employeeCreator.apply("Yash", 25);
System.out.println("BiFunction Emp:Obj:"+ emp); // 8
      </pre>
    </td>
  </tr>
  <tr>
    <td>
<ul><code>UnaryOperator&lt;T&gt;</code> is used in <code>map()</code> to modify an element while keeping the same input and output type.
<li> → 👉 used in <code>map (same type)</code>
<li> → same type (If input type == output type → <code>UnaryOperator</code>)
</ul>
      <pre lang="java">
@FunctionalInterface
public interface UnaryOperator<T> extends Function<T, T> {
}
      </pre>
    </td>
    <td>
      <pre lang="java">
//Function: type changes
Function<String, Integer> length = String::length;
System.out.println("Function: "+ length.apply("Yash")); // 4
//UnaryOperator: type stays the same
UnaryOperator<String> toUpper = String::toUpperCase;
System.out.println("UnaryOperator: "+toUpper.apply("Yash")); // YASH
//
// Increase salary by 10%
List<Double> salaries = List.of(500.0, 600.0, 700.0);
UnaryOperator<Double> giveRaise = salary -> salary * 1.10;
List<Double> updatedSalaries = salaries.stream()
        .map(giveRaise)
        .toList(); //  [550.0, 660.0, 770.0000000000001]
System.out.println("UnaryOperator: "+ updatedSalaries);
      </pre>
    </td>
  </tr>
  <tr>
    <td>
<ul><code>BinaryOperator&lt;T&gt;</code> is used in <code>reduce()</code> to combine two values of the same type into a single result.
<li> → 👉 used in <code>reduce()</code> → combines values
</ul>
      <pre lang="java">
// BinaryOperator in reduce()
@FunctionalInterface
public interface BinaryOperator<T> extends BiFunction<T,T,T> {
}
      </pre>
    </td>
    <td>
      <pre lang="java">
BinaryOperator<Integer> max = Integer::max; 
//→ (a, b) -> Math.max(a, b); → (a >= b) ? a : b;
System.out.println("BinaryOperator Integer::max: "+ max.apply(2, 5)); // 5
// 👉 Optional<T> reduce(BinaryOperator<T> accumulator);
int highest = numbers.stream()
        .reduce(max)
        .orElse(0);
System.out.println("Find maximum value: "+ highest); // 9
//
BinaryOperator<Integer> sumOperator = Integer::sum; //(a, b) -> a + b;
System.out.println("BinaryOperator Integer::sum: "+ sumOperator.apply(2, 5)); // 7
// 👉 T reduce(T identity, BinaryOperator<T> accumulator);
List<Integer> numbers = List.of(1, 2, 3, 4, 9, 5);
int sumOfList = numbers.stream()
        .reduce(0, sumOperator);
System.out.println("Sum of integers: "+ sumOfList); // 15
      </pre>
    </td>
  </tr>
    <tr>
    <td>
<ul><code>Consumer&lt;T&gt;</code> is used in <code>forEach()</code> to perform an action on an element without returning any result.
<li> → 👉 used in <code>forEach()</code> → “do something, <code>returns nothing</code>”
<li> → Consumes data, performs action, returns nothing <br/> Ex: (Worker: logs, saves, sends)
</ul>
      <pre lang="java">
// Consumer<T> 👉 Consumes input, returns nothing
@FunctionalInterface
public interface Consumer<T> {
    void accept(T t);
}
//📌 Used for side-effects (logging, printing)
      </pre>
    </td>
    <td>
      <pre lang="java">
Consumer<String> print = s -> System.out.println(s);
print.accept("Hello"); // Hello
//
// Sending notification / email 📌 Real use: messaging, alerts, integrations
Consumer<String> sendEmail = email -> emailService.send(email);
// emails stream
emails.forEach(sendEmail);
//
// Saving data to database (simulation) 📌 Real use: persistence layer, side effects
Consumer<Order> saveOrder = order -> orderRepository.save(order);
// orders stream
orders.forEach(saveOrder);
      </pre>
    </td>
  </tr>
<tr>
    <td>
<ul><code>Supplier&lt;T&gt;</code> is used to provide or generate values without taking any input.
<li> → 👉 used in <code>generate() / orElseGet()</code> → “give me something, <code>takes nothing</code>”
<li> → Supplies data, takes no input <br/> Ex: (Factory: creates, fetches, generates)
</ul>
      <pre lang="java">
// Supplier<T> 👉 Supplies a value, no input
@FunctionalInterface
public interface Supplier<T> {
    T get();
}
//📌 Used for lazy creation
      </pre>
    </td>
    <td>
      <pre lang="java">
Supplier<Double> random = () -> Math.random();
System.out.println(random.get());
//
// Generate unique IDs: 📌 Real use: IDs, tokens, request tracing
Supplier<UUID> idSupplier = UUID::randomUUID;
UUID tokenId = idSupplier.get();
System.out.println("Supplier: "+ tokenId); // ba30e69c-cd14-4e90-ad69-1242f5132988
//
// Lazy object creation (performance!) 📌 Real use: DB connections
Supplier<Connection> connectionSupplier = () -> dataSource.getConnection();
Connection conn = connectionSupplier.get();
      </pre>
    </td>
  </tr>
</table>

----

#### `Comparator<T>` is heavily used in streams for `sorting`, `min`, `max`.

<table>
  <tr>
    <th>Dummy Employee Data</th>
    <th><code>sorted().skip(1), min(), max()</code></th>
  </tr>

  <tr>
    <td>
      <pre lang="java">
@Data @AllArgsConstructor
class Employee {
    String name;
    int age, experiance;
    double salary;
    String department, designation, skils;
}
//
List&lt;Employee&gt; employees = List.of(
  new Employee(&quot;Alice&quot;, 28, 5, 55000, &quot;IT&quot;, &quot;Developer&quot;, &quot;Java&quot;),
  new Employee(&quot;Bob&quot;, 35, 10, 90000, &quot;IT&quot;, &quot;Senior Developer&quot;, &quot;Java,Spring&quot;),
  new Employee(&quot;Charlie&quot;, 30, 7, 70000, &quot;HR&quot;, &quot;HR Executive&quot;, &quot;Recruitment&quot;),
  new Employee(&quot;David&quot;, 40, 15, 120000, &quot;Finance&quot;, &quot;Manager&quot;, &quot;Accounting&quot;),
  new Employee(&quot;Eva&quot;, 26, 3, 48000, &quot;HR&quot;, &quot;HR Trainee&quot;, &quot;Communication&quot;),
  new Employee(&quot;Frank&quot;, 45, 20, 150000, &quot;IT&quot;, &quot;Architect&quot;, &quot;Microservices&quot;),
  new Employee(&quot;Grace&quot;, 32, 8, 85000, &quot;Finance&quot;, &quot;Senior Analyst&quot;, &quot;Analysis&quot;),
  new Employee(&quot;Henry&quot;, 29, 6, 70000, &quot;IT&quot;, &quot;Developer&quot;, &quot;Java,SQL&quot;)
  );
//
employees = Optional.ofNullable(employees).orElse(new ArrayList());
      </pre>
    </td>
    <td>
      <pre lang="java">
Comparator&lt;Employee&gt; salaryCompare = Comparator.comparingDouble(Employee::getSalary);
//
// Max salary → Frank (150000, IT), Min salary → Eva (48000, HR)
Employee optMaxSal = employees.stream().max(salaryCompare).orElse(null);
System.out.println(&quot;Max salary:&quot;+ optMaxSal );
System.out.println(&quot;Min salary:&quot;+ employees.stream().min(salaryCompare).get() );
//
//sorted in reverse: Second highest → David (120000, Finance)
Employee secondHighestSal = employees.stream()
        .sorted(Comparator.comparingDouble(Employee::getSalary).reversed())
        .skip(1)
        .findFirst().orElse(null);
System.out.println(&quot;Second highest:&quot;+ secondHighestSal );
//
List&lt;Employee&gt; orderedWithExperiance = employees.stream()
        .sorted(Comparator.comparingDouble(Employee::getExperiance))
        .collect(Collectors.toList());
System.out.println(&quot;Order based on Experiance:&quot;+ orderedWithExperiance );
//
// Group By Department
Map&lt;String, List&lt;Employee&gt;&gt; departmentMap = 
        employees.stream().collect(
            Collectors.groupingBy( Employee::getDepartment )
                );
System.out.println(&quot;Group By Department:&quot;+ departmentMap);
// DepartmentWiseHighestSal
Map&lt;String, Optional&lt;Employee&gt;&gt; departmentWiseHighestSal = 
        employees.stream().collect(
            Collectors.groupingBy(
                Employee::getDepartment, 
                Collectors.maxBy(salaryCompare)
                )
            );
System.out.println(&quot;DepartmentWiseHighestSal:&quot;+ departmentWiseHighestSal);
      </pre>
    </td>
  </tr>
</table>


----


<details><summary>Problem: <code>Given `"aabbbcccc"`, return `"a2b3c4"`</code></summary> 

> Finding [Duplicate Elements and their occurrence count in a Stream](https://stackabuse.com/java-finding-duplicate-elements-in-a-stream/)

<table>
  <tr>
    <th>Java for loop</th>
    <th>Streams <code>Collectors.groupingBy(), Function.identity(), Collectors.counting()</th>
  </tr>

  <tr>
    <td>
      <pre lang="java">
String str = &quot;aabbbccccabcd&quot;;
String[] splitStr = str.split(&quot;&quot;);
Stream&lt;String&gt; streamStrSplit = Arrays.stream( splitStr );
//
String sortedString = streamStrSplit.sorted().collect(Collectors.joining(&quot;&quot;));
System.out.println(sortedString); // aaabbbbcccccd
//
str = sortedString;
//
StringBuilder result = new StringBuilder();
int count = 1;
//
for (int i = 1; i &lt;= str.length(); i++) {
    if (i &lt; str.length() &amp;&amp; str.charAt(i) == str.charAt(i - 1)) {
        count++;
    } else {
        result.append(str.charAt(i - 1)).append(count);
        count = 1;
    }
}
System.out.println(result); // a3b4c5d1
      </pre>
    </td>
    <td>
      <pre lang="java">
String strDup = &quot;daabbbccccabcd&quot;;
//
String[] splitStr = strDup.split(&quot;&quot;);
Stream&lt;String&gt; streamStrSplit = Arrays.stream( splitStr );
//
IntStream charStream = strDup.chars();
IntFunction&lt;String&gt; objConversionExp = 
            c -&gt; String.valueOf( (char) c); // int to char to String
Stream&lt;String&gt; streamIntChars = charStream.mapToObj( objConversionExp);
//
Map&lt;String, Integer&gt; map = streamStrSplit
        .collect( Collectors.toMap(
                Function.identity(),
                value -&gt; 1,
                Integer::sum
            ));
System.out.println(map); // {a=3, b=4, c=5, d=2}
//
Map&lt;String, Long&gt; map2 = streamIntChars
            .collect( Collectors.groupingBy(
                    Function.identity(),
                    LinkedHashMap::new,      // keeps order
                    Collectors.counting()
            ));
System.out.println(map2); // {d=2, a=3, b=4, c=5}
//
String resultMapString = map.entrySet().stream()
   .map(e -&gt; e.getKey() + e.getValue())
   .collect(Collectors.joining());
System.out.println(resultMapString); // a3b4c5d2
      </pre>
    </td>
  </tr>
</table>

</details>
