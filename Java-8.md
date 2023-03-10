
> [Package java.util.function](https://docs.oracle.com/javase/8/docs/api/java/util/function/package-summary.html)

Functional interfaces provide target types for lambda expressions and method references.

A functional interface is an interface that contains exactly one abstract method. It is also called Single Abstract Method (SAM) Interfaces. In Java, an interface is made functional by annotating it with @FunctionalInterface.

```java
@FunctionalInterface
class Adder {
  int add(int a, int b);
}

// Assignment context
Predicate<String> p = String::isEmpty;

// Method invocation context
stream.filter(e -> e.getSize() > 10)...

// Cast context
stream.map((ToIntFunction) e -> e.getSize())...
```

[@FunctionalInterface](https://docs.oracle.com/javase/8/docs/api/java/lang/FunctionalInterface.html)

----

#### Streams <sup>[stackabuse.com](https://stackabuse.com/java-8-stream-map-examples/)</sup>

A Stream is a sequence of objects that supports many different methods that can be combined to produce the desired result.

Consider Java stream as a pipeline that consists of a stream source followed by zero or more intermediate operations and a terminal operation. Stream is not a collection or a data structure where we can store data.

> Types of Streams

Streams can be sequential (created with `stream()`), or parallel (created with `parallelStream()`). Parallel streams can operate on multiple threads, while sequential streams can't.

> Different Operations on Streams

Stream provides various operations that can be chained together to produce results. Stream operations can be classified into two types.

 * Intermediate Operations: `Intermediate operations are used to perform actions on stream data and return another stream as output.`
 * Terminal Operations: `Terminal operations produce the result of the stream after all the intermediate operations are applied.`


Intermediate operations are used to perform actions on stream data and return another stream as output. Intermediate operations include the following methods:

 * map(op) - Returns a new stream in which the provided op function is applied to each of the elements in the original stream
    ```java
        final List<Integer> list = new ArrayList<>(Arrays.asList(1, 2, 3, 4, 5));

        final List<Integer> ans = list.stream()
                .map(value -> value * 10)
                .collect(Collectors.toList());

        System.out.println(Arrays.toString(ans.toArray())); //[10, 20, 30, 40, 50]
    ```

 * filter(cond) - Returns a new stream which only contains the elements from the original stream that satisfy the condition cond, specified by a predicate
 * sorted() - The sorted() method returns a stream with the elements of the stream sorted according to natural order or the provided Comparator.
    ```java
    final List<Integer> list = new ArrayList<>(Arrays.asList(5, 1, 3, 4, 2));
    
    System.out.println("Ascending Order");
    list.stream().sorted()
        .forEach(System.out::println);
    
    System.out.println("\nDescending Order");
    list.stream().sorted(Comparator.reverseOrder())
        .forEach(System.out::println);
    ```

Terminal operations produce the result of the stream after all the intermediate operations are applied.
Some of the terminal operations are:

 * collect() - Returns the result of the intermediate operations performed on the original stream
 * forEach() - A void method used to iterate through the stream
 * reduce() - Returns a single result produced from an entire sequence of elements in the original stream


```java
Stream.of(1, 2, 3, 4, 5)          // Stream source
    .filter(x -> x % 2 == 0)      // Intermediate operation
    .collect(Collectors.toList()) // Terminal operation
```

#### `Stream.max()`, `Stream.min()`

```java
List<Integer> list = Arrays.asList( 0, 1, 2, 5, 4, 5, 8, 1, 7, 4, 1, 9, 5, 0 );
System.out.println(list);

Integer maxVal = list.stream()
                    .max( (i,j) -> i.compareTo(j) ).get();
                    .min( (i,j) -> i.compareTo(j) ).get(); // 0
System.out.println(maxVal); //9
```

#### `Stream.Filter()`

The `filter()` method is an intermediate operation of the Stream interface that allows us to filter elements of a stream that match a given Predicate:

`Predicate` and `BiPredicate` are usually used to apply in a filter for a collection of objects. 
<br />Returns: `true` if the input arguments match the predicate, otherwise `false`

| @FunctionalInterface public interface [Predicate`<T>`](https://docs.oracle.com/javase/8/docs/api/java/util/function/Predicate.html) | @FunctionalInterface Interface [BiPredicate`<T,U>`](https://docs.oracle.com/javase/8/docs/api/java/util/function/BiPredicate.html) |
| :-- | :-- |
| Predicate is a functional interface in Java that accepts a single input and can return a boolean value. | BiPredicate is a functional interface in Java that accepts two inputs and can return a boolean value. |
| Represents a predicate (boolean-valued function) of one argument. | Represents a predicate (boolean-valued function) of two arguments. |
| `Predicate<Integer> isEven = (value) -> value % 2 == 0;`<br/>`Predicate<Integer> isNotZero = (value) -> value != 0;`  | `BiPredicate<Integer, Integer> isDivisible = (a, b) -> a % b == 0;` |

```java
Predicate<Integer> isEven = (value) -> {
        try {
            return value % 2 == 0;
        } catch (Exception e) {
            //handle exception
        }
        return false;
    };
```

```java
Predicate<Integer> isEven = (value) -> value % 2 == 0;
List<Integer> evenList = list.stream()
        .filter(isEven)
        .collect(Collectors.toList());
System.out.println(evenList); //[0, 2, 4, 8, 4, 0]
```

#### `Stream.map()`

Stream `map(Function mapper)` is an intermediate operation. These operations are always lazy. Intermediate operations are invoked on a Stream instance and after they finish their processing, they give a Stream instance as output.

```java
List<String> alpha = Arrays.asList("a", "b", "c", "d");
List<String> collect = alpha.stream()
        .map(String::toUpperCase)
        .collect(Collectors.toList());
                //.forEach( n -> System.out.println( n.toUpperCase() ) ); //.forEach( System.out::println );
System.out.println(collect); //[A, B, C, D]
```

#### Stream.distinct()

The distinct() method is a stateful method (keeps the state of previous elements in mind) and compares elements using the equals() method. If they are distinct/unique, they're returned back, which we can populate into another list.

```java
List<String> list = new ArrayList(Arrays.asList("A", "B", "C", "D", "A", "B", "C", "A", "F", "C"));

List<String> distinctElementList = list.stream()
        .distinct()
        .collect(Collectors.toList());
```

-----

#### Java: Finding Duplicate Elements and their occurrence count in a Stream](https://stackabuse.com/java-finding-duplicate-elements-in-a-stream/)

> `Collectors.toMap()`

Alternatively, you can also count the occurances of duplicate elements and keep that information in a map that contains the duplicate elements as keys and their frequency as values.

```java
Map<Integer, Long> map = list.stream()
        .collect(Collectors.toMap(Function.identity(), value -> 1, Integer::sum));
System.out.println(map);
```

> `Collectors.groupingBy(Function.identity(), Collectors.counting())`

In our case, the method receives two parameters - `Function.identity()`, that always returns its input arguments and `Collectors.counting()`, that counts the elements passed in the stream.

```java
Map<Integer, Long> map = list.stream()
        .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));
System.out.println(map);
```

> `Collections.frequency()`
Collections.frequency() is another method that comes from Java Collections class that counts the occurrences of a specified element in the input stream by traversing each element. It takes two parameters, the collection and the element whose frequency is to be determined.

Now, we'll filter() the stream for each element that has a frequency() larger than 1:

```java
Set<Integer> repeatedMoreThanOnce = list.stream()
        .filter(i -> Collections.frequency(list, i) > 1)
        .collect(Collectors.toSet());
```