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


> Given a list of objects, how can you use Java Streams to extract two separate lists of distinct, non-null properties from those objects?

<table>
  <tr>
    <th>Combine inside a single stream (recommended)</th>
    <th>Combine two lists after collecting</th>
  </tr>

  <tr>
    <td>
→ <b>flatMap</b> merges them into a single stream<br/>
→ <b>Stream.of(list1, list2)</b> takes both IDs from each participant
      <pre lang="java">
List<String> combinedIds = participantsList.stream()
            .flatMap(p -> Stream.of(p.getTeamLeaderId(), p.getBranchManagerId()))
            .filter(Objects::nonNull)
            .distinct()
            .collect(Collectors.toList());
      </pre>
    </td>
    <td>
→ <b>Stream.concat(list1, list2)</b>
      <pre lang="java">
List<String> teamLeaderIds = participantsList.stream()
            .map(p -> p.getTeamLeaderId())      // Extract team leader IDs
            .filter(Objects::nonNull)          // Remove nulls
            .distinct()                        // Remove duplicates
            .collect(Collectors.toList());
List<String> branchManagerIds = participantsList.stream()
            .filter(p -> p.getBranchManagerId() != null)  // Keep only non-null
            .map(p -> p.getBranchManagerId())             // Extract branch manager IDs
            .distinct()                                   // Remove duplicates
            .collect(Collectors.toList());		
List<String> combined =
        Stream.concat(teamLeaderIds.stream(), branchManagerIds.stream())
                .distinct()
                .collect(Collectors.toList());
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
      </pre>
    </td>
  </tr>
</table>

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

> `Function vs Consumer vs Supplier vs Predicate`

<table>
  <tr>
    <th>@FunctionalInterface</th>
    <th>Examples</th>
  </tr>

  <tr>
    <td>
      <pre lang="java">
//Function<T, R> 👉 Transforms input into output
@FunctionalInterface
public interface Function<T, R> {
	// <T> input and <R> result of the function.
	R apply(T t);
}
//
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
      </pre>
    </td>
    <td>
      <pre lang="java">
Function<Integer, Integer> sum = e -> e + 2;
System.out.println(sum.apply(5)); // 7
//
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
      </pre>
    </td>
  </tr>
  <tr>
    <td>
      <pre lang="java">
// Predicate<T> 👉 Checks a condition, returns boolean 📌 Used for filtering
@FunctionalInterface
public interface Predicate<T> {
    boolean test(T t);
}
      </pre>
    </td>
    <td>
      <pre lang="java">
Predicate<Integer> isEven = n -> n % 2 == 0;
System.out.println(isEven.test(10)); // true
      </pre>
    </td>
  </tr>
    <tr>
    <td>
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
      </pre>
    </td>
  </tr>
      <tr>
    <td>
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
      </pre>
    </td>
  </tr>
</table>



----

> 

```java
//**Problem:** Given `"aabbbcccc"`, return `"a2b3c4"`. 
String str = "aabbbccccabcd";
String[] splitStr = str.split("");
Stream<String> streamStrSplit = Arrays.stream( splitStr );

String sortedString = streamStrSplit.sorted().collect(Collectors.joining(""));
System.out.println(sortedString); // aaabbbbcccccd

str = sortedString;

StringBuilder result = new StringBuilder();
int count = 1;

for (int i = 1; i <= str.length(); i++) {
    if (i < str.length() && str.charAt(i) == str.charAt(i - 1)) {
        count++;
    } else {
        result.append(str.charAt(i - 1)).append(count);
        count = 1;
    }
}
System.out.println(result); // a3b4c5d1
```
