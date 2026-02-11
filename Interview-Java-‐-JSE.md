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

<details><summary>🔹 Array vs List – Most Used Methods</summary>

Purpose | Arrays are **fixed-size**<br/>Arrays support primitives + objects | Lists are **dynamic**<br/>Lists support objects only
-- | -- | --
Size / Length | `arr.length` (property) | `list.size()` (method)
Access element | `arr[index]` | `list.get(index)`
Update element | `arr[index] = value` | `list.set(index, value)`
Search element | `Arrays.binarySearch(arr, key)`<br/>&nbsp;&nbsp;&nbsp;&nbsp;→ array must be sorted | list.indexOf(value)<br/>&nbsp;&nbsp;&nbsp;&nbsp;→ works on unsorted list
Sort | **Ascending sort**: `Arrays.sort(arr)`<br/>`Arrays.parallelSort(arr)`<br/>Descending sort: `Arrays.sort(arrObj, Comparator.reverseOrder())` | **Ascending sort**: `Collections.sort(list)`<br/>**Descending sort**: `
Convert to String | `Arrays.toString(arr)` | `list.toString()`
Compare equality | `Arrays.equals(arr1, arr2)` | `list1.equals(list2)`
Copy | `Arrays.copyOf(arr, newLength)`<br/>is internally used when ArrayList grows | `new ArrayList<>(list)`
Add element | ❌ Not possible | list.add(value)
Remove element | ❌ Not possible | list.remove(index / value)
Check empty | ❌ N/A | list.isEmpty()
Contains element | ❌ N/A | list.contains(value)
Iterate | for / enhanced for | for / enhanced for / iterator



<table>
  <tr>
    <th><code>Array{int[], Integer[]} → List</code><br/><code>Arrays.toString(arr)</code></th>
    <th><code>List → Array{int[], Integer[]}</code><br/><code>Object.toString()</code></th>
  </tr>

  <tr>
    <td>
	  <pre lang="java">
// Premitive Array
int[] arr = {10, 40, 30, 20};
// Arrays.binarySearch( sortedArr ) If it is not sorted, the results are undefined.
System.out.println("Convert to String:"+Arrays.toString(arr));
System.out.println("Index Position of Key → array must be sorted:"+Arrays.binarySearch(arr, 30)); // -2
Arrays.sort(arr);         // Java 1.2 → Single-threaded ascending
System.out.println("Convert to String:"+Arrays.toString(arr));
System.out.println("Index Position of Key → array must be sorted:"+Arrays.binarySearch(arr, 40));
//arr[1]; // → second smallest with ascending order
//arr[arr.length - 2]; // → second highest with ascending order
Arrays.parallelSort(arr); // Java 8 → multiple threads (ForkJoinPool)
// Arrays.sort(arr, Comparator.reverseOrder()); // ❌ compile error for int[]
//
//Correct way to print primitive array - Convert to String
System.out.println("int[] contents: " + Arrays.toString(arr));
//Enhanced for-loop (Java 5)
for (int i : arr) {
    System.out.println(i);
}
// ❌ Wrong way (very common mistake) use Manual loop
//List&lt;int[]&gt; listWorngWay = Arrays.asList(arr); // NOT what you want
// Java 8 Streams (BEST)
List&lt;Integer&gt; listBoxed =  Arrays.stream(arr) // (or) IntStream.of(arr)
								.boxed()
								.collect(Collectors.toList());
System.out.println("Premitive[] → Boxed → Wrapper → List&lt;Class-Object&gt;:"+ listBoxed);
//
Integer[] arrObj = {10, 40, 30, 20};
Arrays.parallelSort(arrObj, Comparator.reverseOrder()); // descending - Objects
List&lt;Integer&gt; listObj = Arrays.asList(arrObj);
System.out.println("Wrapper[] → List&lt;Class-Object&gt;:"+ listObj);
    </pre>
    </td>
    <td>
      <pre lang="java">
// List&lt;Integer&gt; → Integer[] (Wrapper Array)
List&lt;Integer&gt; list = 
	Arrays.asList(10, 40, 30, 20); // Using Arrays.asList() (Java 1.2) – fixed-size
	List.of(10, 40, 30, 20);     // Java 9+ : Create immutable lists
	new ArrayList&lt;&gt;(Arrays.asList(10, 40, 20)); //Using new ArrayList&lt;&gt;(...) – mutable (recommended)
	// (Java 8) Functional style
	Stream.of(10, 40, 30, 20).collect(Collectors.toList()); // Using Stream.of()
	IntStream.of(10, 40, 30, 20).boxed().collect(Collectors.toList());// Using IntStream + boxed()
//
Integer[] arrObj = 
	list.toArray(new Integer[0]); // Java 5+ new Array
	list.toArray(Integer[]::new); // Java 8+: Using method reference (Java 8)
System.out.println("Integer[] → Object.toString():"+arrObj.toString()); // prints memory reference
//Correct way to print array contents
System.out.println("Integer[] contents: " + Arrays.toString(arrObj));
//
// List&lt;Integer&gt; → int[] (Primitive Array)
//Java 8+: Convert List to primitive int[]
int[] arr = list.stream()
                .mapToInt(Integer::intValue)
                .toArray();
//Correct way to print array contents - Convert to String
System.out.println("int[] contents: " + Arrays.toString(arr));
      </pre>
    </td>
  </tr>
</table>

</details>

----

> What is the difference between Java Streams and Collections?

Think of Collections as containers for data, and Streams as pipelines for processing that data.
 * Collections are used to store a group of objects as a single unit.
    ```java
    List<String> names = new ArrayList<>();
    names.add("Alice");
    names.add("Bob");
    ```
    Here, names is a single collection object holding multiple String objects.
 * Streams are used to process data from a source, typically a collection, in a declarative and functional programming style.

----

🔥 Java 8 introduced functional programming via lambdas, streams, Optional, and a modern Date-Time API.  👇

<details><summary>🔹 Optional is a Container object. Example to avoid NullPointerException?</summary>

<table>
  <tr>
    <th>Optional : Container object</th>
    <th>Example</th>
  </tr>

<tr>
    <td>
      <pre lang="java">
public final class Optional&lt;T&gt; {
    private static final Optional&lt;?&gt; EMPTY = new Optional&lt;&gt;(null);
    private final T value;
    private Optional(T value) {
        this.value = value;
    }
    // static
    public static &lt;T&gt; Optional&lt;T&gt; of(T value) {
        return new Optional&lt;&gt;(Objects.requireNonNull(value));
    }
    public static &lt;T&gt; T requireNonNull(T obj) {
        if (obj == null) throw new NullPointerException();
        return obj;
    }
    public static &lt;T&gt; Optional&lt;T&gt; ofNullable(T value) {
        return value == null ? (Optional&lt;T&gt;) EMPTY
                             : new Optional&lt;&gt;(value);
    }
    // instance
    public boolean isPresent() {
        return value != null;
    }
    public T get() {
        if (value == null) {
            throw new NoSuchElementException("No value present");
        }
        return value;
    }
    public T orElse(T other) {
        return value != null ? value : other;
    }
    // @since Java 11+
    public boolean isEmpty() {
        return value == null;
    }
}
      </pre>
    </td>
    <td>
      <pre lang="java">
//A container object that may or may not contain a value.
Optional&lt;Integer&gt; opt = 
    Optional.of(10); // Runtime Object created
    Optional.ofNullable(null);
    Optional.empty();
opt = Optional.ofNullable(opt).orElse( Optional.of(10) );
System.err.println("Optional.of(a) :"+ opt);
System.err.println("Optional.empty():"+ opt.isEmpty());
System.err.println("Optional isPresent():"+ opt.isPresent());
// System.err.println("Optional isPresent() get():"+ opt.get()); // NoSuchElementException: No value present
//
if (!opt.isEmpty() && opt.isPresent()) {
    System.err.println("Correct way :" + opt.get());
} else {
    System.err.println("A container object does not contain a value.");
}
      </pre>
    </td>
    </tr>
</table>

</details>

Name | What / Why | Example
-- | -- | --
Lambda Expression | Write anonymous functions concisely<br/>reduces boilerplate | `(parameters) -> expression;`<br/>(or)<br/>`(parameters) -> { statements };`
Functional Interface | Single abstract method; enables lambdas | `@FunctionalInterface`<br/>`interface Comparator<T>`<br/>` -> compare(T o1, T o2):int`
**Default Method** | To add new methods to existing interfaces without breaking all the implementing classes.<br/>Before Java 8, adding a method to an interface meant: ❌ Every implementing class had to implement it<br/>Default methods solve this by providing a method body. | `default Comparator<T> thenComparing(Comparator<?> other)`<br/>`default Comparator<T> reversed()`<br/>Accessed via object / implementing class
**Static Methods in Interface** | To group utility/helper methods logically with the interface itself.<br/>Before Java 8: Utility methods were in separate `*Utils classes`<br/>Java 8: Utilities live inside the interface | `int sum = MathUtil.add(2, 3);`<br/>`static Comparator<T> comparing(Function<?, ?> keyExtractor)`<br/>Accessed only via interface name
**Stream API** | Functional data processing; readable & parallel | `list.stream().filter(x -> x > 5)`
Method Reference | Shorthand for lambda | `System.out::println`
Optional | Avoids NullPointerException | `Optional.ofNullable(emp).orElse(Collections.emptyList())`
forEach | Internal iteration | `list.forEach(System.out::println)`
Predicate | Boolean condition | `e -> e.getAge() > 30`
Function | Transform data | `e -> e.getName()`
Consumer | Performs action | `System.out::println`
Supplier | Supplies value without input | `() -> LocalDate.now()`
Parallel Stream | Multi-threaded processing | `list.parallelStream()`
**Date & Time API** | Immutable, thread-safe date handling | `LocalDate.now()`
Nashorn JavaScript Engine | Run JS code inside JVM | `jjs script.js`
Base64 API | Built-in Base64 encoding/decoding | `Base64.getEncoder().encodeToString(data)`
Improved Map APIs | Cleaner map operations | `map.putIfAbsent(k,v)`
Parallel Array Sorting | Faster sorting for large arrays | **`Arrays.parallelSort(arr)`**<br/>Java 8 → multiple threads (ForkJoinPool)
Stream Collectors Enhancements | More powerful collectors | `Collectors.joining()`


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
Predicate&lt;Integer&gt; greaterThan10 = n -&gt; n &gt; 10;
Function&lt;Integer, Integer&gt; doubleValue = n -&gt; n * 2;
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
List&lt;Integer&gt; numbersList = 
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
List&lt;Integer&gt; immutableList = List.of(5, 10, 15, 20, 7, 2); // Java 9+ 
immutableList.add(25);   // ❌ Runtime exception
//
List&lt;Integer&gt; mutableList = new ArrayList&lt;&gt;( immutableList );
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
String[] splitStr = str.split(&quot;,&quot;);
Stream&lt;String&gt; streamStrSplit 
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
List&lt;String&gt; list = null; // or maybe empty
Collection&lt;String&gt; safeList =
        Optional.ofNullable(list).orElse(Collections.emptyList());
safeList.stream().forEach(System.out::println);
//
Set&lt;Integer&gt; set = null; // or maybe empty
Collection&lt;Integer&gt; safeSet =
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
Map&lt;Integer, String&gt; map = Map.of(
        1, &quot;Apple&quot;,
        2, &quot;Banana&quot;,
        3, &quot;Cherry&quot;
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
Runnable lambda = () -&gt; System.out.println(&quot;Running...&quot;);
// Usage
Thread t3 = new Thread( lambda );
t3.srart();
//
// ### Runnable with stream (start threads)
List&amp;lt;Runnable&amp;gt; tasks = List.of(
        () -&gt; System.out.println(&quot;Task 1&quot;),
        () -&gt; System.out.println(&quot;Task 2&quot;)
);
tasks.stream()
     .forEach(r -&gt; new Thread(r).start());
      </pre>
    </td>
  </tr>
  <tr>
    <td>
      <pre lang="java">
class Task implements Callable&lt;Integer&gt; {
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

> `Predicate / Function / Consumer / Supplier` Built-in functional interfaces. ****Reusable lambdas****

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
// Predicate&lt;T&gt; 👉 Checks a condition, returns boolean 📌 Used for filtering
@FunctionalInterface
public interface Predicate&lt;T&gt; {
    boolean test(T t);
}
//
// Primitive version of Predicate&lt;Integer&gt;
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
// BiPredicate&lt;T, U&gt; : BiPredicate&lt;T, U&gt;
@FunctionalInterface
public interface BiPredicate&lt;T, U&gt; {
    boolean test(T t, U u);
}
      </pre>
    </td>
    <td>
      <pre lang="java">
Predicate&lt;Integer&gt; isEven = n -&gt; n % 2 == 0;
System.out.println(isEven.test(10)); // true
// -------------------------------------------------------------------------
// Using negate()
IntPredicate isOdd_Negate = isEven.negate();
System.out.println(&quot;IntPredicate.negate(): &quot;+isOdd_Negate.test(10));  // false
//
//Chaining with and(), or() for the same Primitive type.
IntPredicate isGreaterThan10 = n -&gt; n &gt; 10;
IntPredicate evenAndGreaterThan10 = isEven.and(isGreaterThan10);  // and()
System.out.println(&quot;IntPredicate.and(): &quot;+evenAndGreaterThan10.test(12)); // true
//
LongPredicate isOdd = n -&gt; n % 2 != 0;
System.out.println(&quot;LongPredicate: &quot;+isOdd.test(11)); // true
LongPredicate isOdd_Negate2 = isOdd.negate();
System.out.println(&quot;LongPredicate.negate(): &quot;+isOdd_Negate2.test(11)); // false
//
// -------------------------------------------------------------------------
BiPredicate&lt;Integer, Integer&gt; isGreater = (a, b) -&gt; a &gt; b;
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
//Function&lt;T, R&gt; 👉 Transforms input into output
@FunctionalInterface
public interface Function&lt;T, R&gt; {
	// &lt;T&gt; input and &lt;R&gt; result of the function.
	R apply(T t);
}
// Primitive specializations (more efficient 🚀)
@FunctionalInterface
public interface IntFunction&lt;R&gt; {
    R apply(int value);
}
@FunctionalInterface
public interface LongFunction&lt;R&gt; {
    R apply(long value);
}
@FunctionalInterface
public interface DoubleFunction&lt;R&gt; {
	R apply(double value);
}
//
// -------------------------------------------------------------------------
// Function that accepts two arguments and produces a result.
// T - first argument, U - second argument, R - result
@FunctionalInterface
public interface BiFunction&lt;T, U, R&gt; {
    R apply(T t, U u);
}
// 🧠 Used when result depends on two parameters
      </pre>
    </td>
    <td>
      <pre lang="java">
Function&lt;Integer, Integer&gt; sum = e -&gt; e + 2;
System.out.println(sum.apply(5)); // 7
// -------------------------------------------------------------------------
IntStream    ofInt    = IntStream.of(1, 2, 3);
IntStream    ofChar   = IntStream.of(&#39;Y&#39;, &#39;a&#39;, &#39;s&#39;, &#39;h&#39;);
LongStream   ofLong   = LongStream.of(1L, 2L);
DoubleStream ofDouble = DoubleStream.of(1.0, 2.0);
//
// AutoBox from primitive-type (int) to wrapper-class (Integer)
IntFunction&lt;Integer&gt; intAutoBoxFunction = i -&gt; (int) i;
System.out.println(&quot;AutoBoxFunction (int) :&quot;+ intAutoBoxFunction.apply(&#39;a&#39;) );
// widening primitive-type (char → int) then AutoBox (int → Integer)
IntFunction&lt;Character&gt; charWidenAutoBoxFunciton = c -&gt; (char) c;
System.out.println(&quot;Widening → AutoBoxFunction (char) :&quot;+ charWidenAutoBoxFunciton.apply(&#39;a&#39;) );
//
LongFunction&lt;Long&gt; longAutoBoxFunciton = c -&gt; (long) c;
System.out.println(&quot;AutoBoxFunction (long) :&quot;+ longAutoBoxFunciton.apply( 2L ) );
//
DoubleFunction&lt;Double&gt; doubleAutoBoxFunciton = d -&gt; (double) d;
System.out.println(&quot;AutoBoxFunction (double) :&quot;+ doubleAutoBoxFunciton.apply( 2.09000099d ) ); // 2.09000099
// A float: 32 bits and ~7 decimal digits precision [float f = 2.09000099f → as 7 decimal uses 2.090001106262207 ← closest float value]
System.out.println(&quot;Widening → AutoBoxFunction (float) :&quot;+ doubleAutoBoxFunciton.apply( 2.09000099f ) ); // 2.090001106262207
//
// -------------------------------------------------------------------------
BiFunction&lt;Integer, Integer, Integer&gt; sum = (a, b) -&gt; a + b;
System.out.println(&quot;BiFunction combine two values:&quot;+sum.apply(5, 3)); // 8
//🔥 Very common in streams / factories - build an object
BiFunction&lt;String, Integer, Employee&gt; employeeCreator = Employee::new;
Employee emp = employeeCreator.apply(&quot;Yash&quot;, 25);
System.out.println(&quot;BiFunction Emp:Obj:&quot;+ emp); // 8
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
public interface UnaryOperator&lt;T&gt; extends Function&lt;T, T&gt; {
}
      </pre>
    </td>
    <td>
      <pre lang="java">
//Function: type changes
Function&lt;String, Integer&gt; length = String::length;
System.out.println(&quot;Function: &quot;+ length.apply(&quot;Yash&quot;)); // 4
//UnaryOperator: type stays the same
UnaryOperator&lt;String&gt; toUpper = String::toUpperCase;
System.out.println(&quot;UnaryOperator: &quot;+toUpper.apply(&quot;Yash&quot;)); // YASH
//
// Increase salary by 10%
List&lt;Double&gt; salaries = List.of(500.0, 600.0, 700.0);
UnaryOperator&lt;Double&gt; giveRaise = salary -&gt; salary * 1.10;
List&lt;Double&gt; updatedSalaries = salaries.stream()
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
public interface BinaryOperator&lt;T&gt; extends BiFunction&lt;T,T,T&gt; {
}
      </pre>
    </td>
    <td>
      <pre lang="java">
BinaryOperator&lt;Integer&gt; max = Integer::max; 
//→ (a, b) -&gt; Math.max(a, b); → (a &gt;= b) ? a : b;
System.out.println(&quot;BinaryOperator Integer::max: &quot;+ max.apply(2, 5)); // 5
// 👉 Optional&lt;T&gt; reduce(BinaryOperator&lt;T&gt; accumulator);
int highest = numbers.stream()
        .reduce(max)
        .orElse(0);
System.out.println(&quot;Find maximum value: &quot;+ highest); // 9
//
BinaryOperator&lt;Integer&gt; sumOperator = Integer::sum; //(a, b) -&gt; a + b;
System.out.println(&quot;BinaryOperator Integer::sum: &quot;+ sumOperator.apply(2, 5)); // 7
// 👉 T reduce(T identity, BinaryOperator&lt;T&gt; accumulator);
List&lt;Integer&gt; numbers = List.of(1, 2, 3, 4, 9, 5);
int sumOfList = numbers.stream()
        .reduce(0, sumOperator);
System.out.println(&quot;Sum of integers: &quot;+ sumOfList); // 15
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
// Consumer&lt;T&gt; 👉 Consumes input, returns nothing
@FunctionalInterface
public interface Consumer&lt;T&gt; {
    void accept(T t);
}
//📌 Used for side-effects (logging, printing)
      </pre>
    </td>
    <td>
      <pre lang="java">
Consumer&lt;String&gt; print = s -&gt; System.out.println(s);
print.accept(&quot;Hello&quot;); // Hello
//
// Sending notification / email 📌 Real use: messaging, alerts, integrations
Consumer&lt;String&gt; sendEmail = email -&gt; emailService.send(email);
// emails stream
emails.forEach(sendEmail);
//
// Saving data to database (simulation) 📌 Real use: persistence layer, side effects
Consumer&lt;Order&gt; saveOrder = order -&gt; orderRepository.save(order);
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
public interface Supplier&lt;T&gt; {
    T get();
}
//📌 Used for lazy creation
      </pre>
    </td>
    <td>
      <pre lang="java">
Supplier&lt;Double&gt; random = () -&gt; Math.random();
System.out.println(random.get());
//
// Generate unique IDs: 📌 Real use: IDs, tokens, request tracing
Supplier&lt;UUID&gt; idSupplier = UUID::randomUUID;
UUID tokenId = idSupplier.get();
System.out.println(&quot;Supplier: &quot;+ tokenId); // ba30e69c-cd14-4e90-ad69-1242f5132988
//
// Lazy object creation (performance!) 📌 Real use: DB connections
Supplier&lt;Connection&gt; connectionSupplier = () -&gt; dataSource.getConnection();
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
@ToString(onlyExplicitlyIncluded = true)
class Employee {
    @ToString.Include
    String name;
    int age, experiance;
    @ToString.Include
    double salary;
    @ToString.Include
    String department;
    String designation, skils;
}
// Employee = name, age, experiance, salary, department, designation, skils
List&lt;Employee&gt; employees = List.of(
    new Employee("Alice", 28, 5, 55000, "IT", "Developer", "Java"),
    new Employee("Bob", 35, 10, 90000, "IT", "Senior Developer", "Java,Spring"),
    new Employee("Charlie", 30, 7, 70000, "HR", "HR Executive", "Recruitment"),
    new Employee("David", 40, 15, 120000, "Finance", "Manager", "Accounting"),
    new Employee("Eva", 26, 3, 48000, "HR", "HR Trainee", "Communication"),
    new Employee("Frank", 45, 20, 150000, "IT", "Architect", "Microservices"),
    new Employee("Grace", 32, 8, 85000, "Finance", "Senior Analyst", "Analysis"),
    new Employee("Henry", 29, 6, 70000, "IT", "Developer", "Java,SQL")
  );
//
employees = Optional.ofNullable(employees).orElse(new ArrayList());
      </pre>
Common
<pre lang="java">
Comparator&lt;Employee&gt; deptAndExp = 
        Comparator.comparing(Employee::getDepartment)
                  .thenComparing(Employee::getExperiance)
// → ascending (default),  → descending (reversed())
Comparator&lt;Employee&gt; deptAscExpDesc =
        Comparator.comparing(Employee::getDepartment)
            .thenComparing(Comparator.comparingInt(Employee::getExperiance).reversed());
// Department ↑ and Name (2nd letter) ↑
Comparator&lt;Employee&gt; deptAscNameSecondCharAsc =
        Comparator.comparing(Employee::getDepartment)
        .thenComparing(e -&gt; e.getName().length() &gt; 1 ? e.getName().charAt(1) : Character.MIN_VALUE)
// Name (case-insensitive) ↓ - null-safe (extra solid)
Comparator&lt;Employee&gt; nameIgnoreCaseNullSafe =
        Comparator.comparing(Employee::getName, String.CASE_INSENSITIVE_ORDER)
        .nullsLast()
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
List&lt;String&gt; combinedIds = participantsList.stream()
        .flatMap(p -&gt; Stream.of(p.getTeamLeaderId(), p.getBranchManagerId()))
        .filter(Objects::nonNull)
        .distinct()
        .collect(Collectors.toList());
      </pre>
    </td>
    <td>
→ <b>Stream.concat(list1, list2)</b>
      <pre lang="java">
List&lt;String&gt; teamLeaderIds = participantsList.stream()
        .map(p -&gt; p.getTeamLeaderId())      // Extract team leader IDs
        .filter(Objects::nonNull)          // Remove nulls
        .distinct()                        // Remove duplicates
        .collect(Collectors.toList());
List&lt;String&gt; branchManagerIds = participantsList.stream()
        .filter(p -&gt; p.getBranchManagerId() != null)  // Keep only non-null
        .map(p -&gt; p.getBranchManagerId())             // Extract branch manager IDs
        .distinct()                                   // Remove duplicates
        .collect(Collectors.toList());		
List&lt;String&gt; combined =
        Stream.concat(teamLeaderIds.stream(), branchManagerIds.stream())
            .distinct()
            .collect(Collectors.toList());
      </pre>
    </td>
  </tr>
</table>

----

> Collectors.toMap() - “Why use toMap with merge function?”:

To handle duplicate keys explicitly and control which value survives the collision.

<table>
  <tr>
    <th>Collectors.toMap() - Without Merge Function<br/>Method Signature: <code>toMap(keyMapper, valueMapper)</code></th>
    <th>Collectors.toMap() - With Merge Function<br/>Method Signature: <code>toMap(keyMapper, valueMapper, mergeFunction)</code></th>
  </tr>

  <tr>
    <td>
<ul> ✔ Use cases:
<li> → You are sure that key-value is unique. (No duplicate keys)
<li> → Database guarantees uniqueness (e.g., PK, unique constraint).<br/>Ex keys: Emp-Id, Order-Id
</ul>
      <pre lang="java">
Map&lt;String, Employee&gt; mapDepartment = employees.stream()
		.collect(Collectors.toMap(Employee::getDepartment, v -> v));
System.out.println("Department Map:"+mapDepartment);
      </pre>
⚠️ Fails if two employees belong to the same department.
      <pre lang="java">
Exception in thread "main" java.lang.IllegalStateException: Duplicate key IT 
(attempted merging values 
 Employee(name=Alice, department=IT, ...)
 and 
 Employee(name=Bob, department=IT, ...)
 )
  at Collectors.duplicateKeyException(Collectors.java:135)
  at Collectors.lambda$uniqKeysMapAccumulator$1(Collectors.java:182)
</pre>
❗ Risk: → If your <code>db-query</code>/<code>data mapped key</code> returns duplicates (even accidentally), the app will crash.
      <pre lang="java">
// DB Unique set of Key, Value not an issue
Map&lt;String, Participant&gt; orgMap = 
  participantRepo.findAllByClientIdIn( idsList )
  .stream()
  .collect(Collectors.toMap(Participant::getClientId, v -> v));
      </pre>
    </td>
    <td>
→ 1️⃣ Merge function: Keep first employee per department
      <pre lang="java">
BinaryOperator&lt;Employee&gt; keepFirstEmployeePerDepartment = (existingEmployee, newEmployee) -&gt; {
    System.err.println("Duplicate key=" + existingEmployee.getDepartment());
    return existingEmployee;
};
//
Map&lt;String, Employee&gt; employeeByDepartmentFirst = employees.stream()
        .collect(Collectors.toMap(
                Employee::getDepartment,
                employee -> employee,
                keepFirstEmployeePerDepartment
        ));
//
System.out.println("Department Map:" + employeeByDepartmentFirst);
      </pre>
→ 2️⃣ Merge function: Keep highest-salary employee per department
      <pre lang="java">
BinaryOperator&lt;Employee&gt; keepHighestSalaryEmployeePerDepartment = (existingEmployee, newEmployee) -&gt; {
    System.err.println(
            "Duplicate key:" + existingEmployee.getDepartment() +
            ", Salary:" + existingEmployee.getSalary() +
            ", Salary:" + newEmployee.getSalary()
    );
    return existingEmployee.getSalary() >= newEmployee.getSalary()
            ? existingEmployee
            : newEmployee;
};
//
Map&lt;String, Employee&gt; employeeByDepartmentMaxSalary = employees.stream()
        .collect(Collectors.toMap(
                Employee::getDepartment,
                employee -> employee,
                keepHighestSalaryEmployeePerDepartment
        ));
//
System.out.println("Department Map:" + employeeByDepartmentMaxSalary);
      </pre>
    </td>
  </tr>
</table>

---

> `Collectors.toMap()` vs `Collectors.groupingBy()`

 * **`Collectors.toMap()`** → One key maps to one value (fails on duplicate keys unless you handle them).
   * → returns **`Map<K, V>`**
 * **`Collectors.groupingBy()`** → One key maps to multiple values (List<V>), duplicates are expected.
   * → returns **`Map<K, List<V>>`**

<table>
  <tr>
    <th>Collectors.groupingBy()</th>
    <th>Collectors.groupingByConcurrent()</th>
  </tr>

  <tr>
    <td>
      <pre lang="java">
long startStream = System.nanoTime();
Map&lt;String, List&lt;Employee&gt;&gt; empByDepartment = 
        employees.stream()
	.collect(Collectors.groupingBy(Employee::getDepartment));
System.out.println("Map with Stream:"+ empByDepartment);
System.err.println("Stream time: " + (System.nanoTime() - startStream)
        / 1_000_000 + " ms"); // 9ms | 10ms | 13ms
      </pre>
    </td>
    <td>
      <pre lang="java">
long startParallelStream = System.nanoTime();
ConcurrentMap&lt;String, List&lt;Employee&gt;&gt; empByDepartmentParallel = 
        employees.parallelStream()
	.collect(Collectors.groupingByConcurrent(Employee::getDepartment));
System.out.println("ConcurrentMap with ParallelStream:"+ empByDepartmentParallel);
System.err.println("ParallelStream time: " + (System.nanoTime() - startParallelStream)
         / 1_000_000 + " ms"); // 5ms | 5ms | 9ms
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


👉 Refactor this code to functional style:

<table>
  <tr>
    <th>AtomicInteger<br/><code>mapToInt().sum()</code></th>
    <th><code>T reduce(T identity, BinaryOperator<T> accumulator)</code><br/><code><U> U reduce(U identity, BiFunction<U, ? super T, U> accumulator, BinaryOperator<U> combiner)</code></th>
  </tr>

  <tr>
    <td>
      <pre lang="java">
List&lt;Integer&gt; numbers = Arrays.asList(1, 2, 3, 4, 5);
AtomicInteger counter = new AtomicInteger();
numbers.parallelStream().forEach(n -&gt; {
	// Not thread-safe, potential race condition
	counter.addAndGet(n);
});
System.out.println("Counter:"+ counter);
      </pre>
<ul>Why is <code>mapToInt().sum()</code> better than reduce()?
<li>Specialized primitive stream
<li>Avoids boxing/unboxing
<li>Optimized internally
</ul>
      <pre lang="java">
numbers.parallelStream().mapToInt(Integer::intValue).sum(); // 👉 Output: 15
      </pre>
    </td>
    <td>
<ul>Why is reduce() preferred over forEach() in parallel streams?
<li>No shared mutable state
<li>Functional programming principle
<li>Better scalability, Safe parallel aggregation
</ul>
      <pre lang="java">
numbers.parallelStream().reduce(0, (a,b) -> a + b); // 👉 Output: 15
numbers.parallelStream().reduce(0, Integer::sum)    // 👉 Output: 15  Method Reference
//
🔎 How it works: ((((0 + 1) + 2) + 3) + 4) + 5 = 15
      </pre>
If we change addition to subtraction, will reduce work correctly in parallel?
<br/><ul> No, use single thread stream for accurate result
<li>Subtraction is not associative
<li>Parallel result may differ from sequential
<li>Dangerous in parallel streams
</ul>
      <pre lang="java">
numbers.parallelStream().reduce(0, (a,b) -> a - b); // 5 - Incorrect
//
numbers.stream().reduce(0, (a,b) -> a - b); // -15
      </pre>
    </td>
  </tr>
    <tr>
    <td>
      <pre lang="java">
numbers.parallelStream().mapToInt(Integer::intValue).max(); // 5
      </pre>
    </td>
    <td>
      <pre lang="java">
numbers.stream().reduce(Integer.MIN_VALUE, Integer::max); // 5
      </pre>
    </td>
  </tr>
</table>