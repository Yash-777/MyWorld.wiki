> [java.util.stream.Collectors](https://docs.oracle.com/javase/8/docs/api/java/util/stream/Collectors.html)

You can just use the Collectors.groupingBy() by passing the grouping logic as function parameter and you will get the 
splitted list with the key parameter mapping.
Note that using Optional is used to avoid the unwanted NPE when the provided list is null

```java
Optional.ofNullable(list)
            .orElseGet(ArrayList::new)
            .stream()
```

```java
@lombok.Data
@lombok.AllArgsConstructor
class Emp {
    String name; int age;
    String country, state, district;
}
public class Test4 {
    public static void main(String[] args) {
        List<Emp> empList = 
                Arrays.asList( 
                        (new Emp("A", 19, "IND", "TS", "HYD")),
                        (new Emp("B", 9, "IND", "TS", "KNR")),
                        (new Emp("AC", 21, "IND", "TS", "PDPL")),
                        (new Emp("Ay", 21, "IND", "AP", "VZG")),
                        (new Emp("C", 21, "IND", "AP", "KRNL")),
                        (new Emp("Cg", 21, "IND", "UP", "MP")),
                        (new Emp("yC", 21, "IND", "KL", "TRNPM")),
                        (new Emp("po", 21, "IND", "TN", "CN")),
                        (new Emp("yt", 21, "US", "NC", "NC"))
                        );
        
        Map<String, List<Emp>> res = empList.stream()
                .collect(Collectors.groupingBy(Emp::getCountry));
                //.collect(Collectors.groupingBy(i -> i.getCountry()));
        System.out.println(res);
        
        Map<String, Map<String, List<Emp>>> res2 = empList.stream()
                .collect( Collectors.groupingBy(Emp::getCountry, Collectors.groupingBy(Emp::getState) ) );
        System.out.println(res2);
    }
}
```

```bson
{US=[Emp(name=yt, age=21, country=US, state=NC, district=NC)], IND=[Emp(name=A, age=19, country=IND, state=TS, district=HYD), Emp(name=B, age=9, country=IND, state=TS, district=KNR), Emp(name=AC, age=21, country=IND, state=TS, district=PDPL), Emp(name=Ay, age=21, country=IND, state=AP, district=VZG), Emp(name=C, age=21, country=IND, state=AP, district=KRNL), Emp(name=Cg, age=21, country=IND, state=UP, district=MP), Emp(name=yC, age=21, country=IND, state=KL, district=TRNPM), Emp(name=po, age=21, country=IND, state=TN, district=CN)]}
{US={NC=[Emp(name=yt, age=21, country=US, state=NC, district=NC)]}, IND={KL=[Emp(name=yC, age=21, country=IND, state=KL, district=TRNPM)], TN=[Emp(name=po, age=21, country=IND, state=TN, district=CN)], UP=[Emp(name=Cg, age=21, country=IND, state=UP, district=MP)], AP=[Emp(name=Ay, age=21, country=IND, state=AP, district=VZG), Emp(name=C, age=21, country=IND, state=AP, district=KRNL)], TS=[Emp(name=A, age=19, country=IND, state=TS, district=HYD), Emp(name=B, age=9, country=IND, state=TS, district=KNR), Emp(name=AC, age=21, country=IND, state=TS, district=PDPL)]}}
```

> In Multiple Inheritance: two Interfaces are having the same <code>default print():void</code> 

<table>
  <tr>
    <th>Interface 1 <code>default print():void</code></th>
    <th>Interface 2 <code>default print():void</code></th>
  </tr>
<tr>
<td><pre><code>
interface I1 {
    static void i1() {
        System.out.println("I1 static function");
    }
    default void print() {
        System.out.println("I1 print");
    }
}
</code></pre></td>
<td>
<pre><code>
interface I2 {
    static void i2() {
        System.out.println("I2 static function");
    }
    default void print() {
        System.out.println("I2 print");
    }
}
</code></pre>
</td>
</tr>
<tr>
<td colspan="2">
<pre><code>
public class MultipleInheritance implements I1, I2 {
    public static void main(String[] args) {
        System.out.println("Main Thread start...");
        (new MultipleInheritance()).print();
    }
    @Override
    public void print() {
        I1.super.print(); // Calling print of I1 interface
    }
}
</code></pre>
</td>
</tr>
</table>

---


Here are the newly added features of Java 8:

Feature Name | Description
-- | --
Lambda expression | A function that can be shared or referred to as an object.
Functional Interfaces | Single abstract method interface.
Method References | Uses function as a parameter to invoke a method.
Default method | It provides an implementation of methods within interfaces enabling 'Interface evolution' facilities.
Stream API | Abstract layer that provides pipeline processing of the data.
Date Time API | New improved joda-time inspired APIs to overcome the drawbacks in previous versions
Optional | Wrapper class to check the null values and helps in further processing based on the value.
Nashorn, JavaScript Engine | An improvised version of JavaScript Engine that enables JavaScript executions in Java, to replace Rhino.

<details><summary>What is MetaSpace? How does it differ from PermGen?</summary>

---

![](https://s3.ap-south-1.amazonaws.com/myinterviewtrainer-domestic/public_assets/assets/000/000/183/original/Java_8_MetaSpace.jpg?1615976965)

 * PremGen: MetaData information of classes was stored in PremGen (Permanent-Generation) memory type before Java 8. PremGen is fixed in size and cannot be dynamically resized. It was a contiguous Java Heap Memory.

 * MetaSpace: Java 8 stores the MetaData of classes in native memory called 'MetaSpace'. It is not a contiguous Heap Memory and hence can be grown dynamically which helps to overcome the size constraints. This improves the garbage collection, auto-tuning, and de-allocation of metadata.

---

</details>

<details><summary>What are the core API classes for date and time in Java 8?</summary>

---

There are three main core API classes for date and time in Java 8 as given below:

 * LocalDate `LocalDate currentDate = LocalDate.now();`
 * LocalTime `LocalTime currentTime = LocalTime.now();`
 * LocalDateTime

---

</details>

<details><summary>What are the main components of a Stream?</summary>

---

Components of the stream are:

 * A data source
 * Set of Intermediate Operations to process the data source
 * Single Terminal Operation that produces the result

![image](https://user-images.githubusercontent.com/17373064/225425819-bb002305-a46b-484f-9ed3-7424d8b5d687.png)

---

</details>

-----

#### Method References <sup>[oracle tutorial](https://docs.oracle.com/javase/tutorial/java/javaOO/methodreferences.html)</sup>

You use [lambda expressions](https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html) to create anonymous methods. Sometimes, however, a lambda expression does nothing but call an existing method. In those cases, it's often clearer to refer to the existing method by name. Method references enable you to do this; they are compact, easy-to-read lambda expressions for methods that already have a name.

> There are four kinds of method references:

<!--StartFragment-->

Kind | Syntax | Examples
-- | -- | --
Reference to a static method | _`ContainingClass::staticMethodName`_ | Person::compareByAgeMethodReferencesExamples::appendStrings
Reference to an instance method of a particular object | _`containingObject::instanceMethodName`_ | myComparisonProvider::compareByNamemyApp::appendStrings2
Reference to an instance method of an arbitrary object of a particular type | _`ContainingType::methodName`_ | String::compareToIgnoreCaseString::concat
Reference to a constructor | _`ClassName::new`_ | HashSet::new

<br class="Apple-interchange-newline"><!--EndFragment-->


---

#### Lambda Expressions `(also called closures)`<sup>oracle article [part1](https://www.oracle.com/technical-resources/articles/java/architect-lambdas-part1.html), [part2](https://www.oracle.com/technical-resources/articles/java/architect-lambdas-part2.html)</sup>

Lambda expressions are a new and important feature included in Java SE 8. They provide a clear and concise way to represent one method interface using an expression.

`Lambda expression is an anonymous function that takes in parameters and returns a value. It is called an anonymous function because it doesn't require a name.`

> Why use Lambda Expression
 * To provide the implementation of Functional interface.
 * Less coding.

> Syntax. A lambda in Java essentially consists of three parts: a parenthesized set of parameters, an arrow, and then a body, which can either be a single expression or a block of Java code.

```java
(parameter1, parameter2, ...) -> expression
(argument-list) -> { body }  
```

Lambda expressions. Funda-men-tally, a lambda expression is just a shorter way of writing an implementation of a method for later execution. Thus, while we used to define a Runnable as shown in Listing 2, which uses the anonymous inner class syntax and clearly suffers from a “vertical problem” (meaning that the code takes too many lines to express the basic concept), the Java 8 lambda syntax allows us to write the code as shown in Listing 3.

[Comparator](https://github.com/Yash-777/openjdk-8/blob/master/jdk/src/share/classes/java/util/Comparator.java) and [Comparable](https://github.com/Yash-777/openjdk-8/blob/master/jdk/src/share/classes/java/lang/Comparable.java)

```java
//Listing 2
public class Lambdas {
  public static void main(String... args) {
    Runnable r = new Runnable() {
      public void run() {
        System.out.println("Howdy, world!");
      }
    };
    r.run();
  }
}
//Listing 3
public static void main(String... args) {
    Runnable r2 = () -> System.out.println("Howdy, world!");
    r2.run();
  }

// ----------------------------------------
// Sort with Inner Class
Collections.sort(personList, new Comparator<Person>() {
  public int compare(Person p1, Person p2) {
    return p1.getSurName().compareTo(p2.getSurName());
  }
});

(Person p1, Person p2) -> p1.getSurName().compareTo(p2.getSurName())


Comparator<Integer> comparator = (a, b) -> Integer.compare(a, b); // Integer.compare(a,b) internally Calls - a.compareTo(b)
//Comparable<Integer> comparable = (i,j) -> i.compareTo(j); // Comparable single sort sequence, Not allow inner class implementation
// Lambda expression's signature does not match the signature of the functional interface method compareTo(Integer)
Comparator<Integer> comparable = (i,j) -> i.compareTo(j);
```
`Functional interfaces`. The Runnable interface—like the Callable<T> interface, the Comparator<T> interface, and a whole host of other interfaces already defined within Java—is what Java 8 calls a functional interface: it is an interface that requires exactly one method to be implemented in order to satisfy the requirements of the interface. This is how the syntax achieves its brevity, because there is no ambiguity around which method of the interface the lambda is trying to define.

Example:
```java
interface Addable{  
    int add(int a,int b);  
}  
  
public class LambdaExpressionExample {  
    public static void main(String[] args) {  
          
        // Lambda expression without return keyword.  
        Addable ad1=(a,b)->(a+b);  
        System.out.println(ad1.add(10,20));  
          
        // Lambda expression with return keyword.    
        Addable ad2=(int a,int b)->{  
                            return (a+b);   
                            };  
        System.out.println(ad2.add(100,200));  
        
        List<Integer> list = Arrays.asList( 0, 1, 2, 5, 4, 5, 8, 1, 7, 4, 1, 9, 5, 0 );
        // Lambda Expression inside Foreach Loop
        list.forEach(  
                (n)->System.out.println(n)  
            ); 
            
        // Lambda Expression with Comparator
        List<Product> list=new ArrayList<Product>();  
        //Adding Products   class Product{ int id; String name; float price; }
        list.add(new Product(1,"HP Laptop",25000f));  
        list.add(new Product(3,"Keyboard",300f));  
        list.add(new Product(2,"Dell Mouse",150f));  
          
        System.out.println("Sorting on the basis of name...");  
  
        // implementing lambda expression  
        Collections.sort( list,(p1,p2)->{  
            return p1.name.compareTo(p2.name);  
        } );  
    }  
}
```


---

> [Package java.util.function](https://docs.oracle.com/javase/8/docs/api/java/util/function/package-summary.html)

#### [@FunctionalInterface](https://docs.oracle.com/javase/8/docs/api/java/lang/FunctionalInterface.html)

**A functional interface is an interface that contains exactly one abstract method**. It is also called Single Abstract Method (SAM) Interfaces. In Java, an interface is made functional by annotating it with `@FunctionalInterface`.

 * Since [default methods](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Method.html#isDefault--) have an implementation, they are not abstract.
 * If an interface declares an abstract method overriding one of the public methods of `java.lang.Object`, that also does not count toward the interface's abstract method count since any implementation of the interface will have an implementation from `java.lang.Object` or elsewhere.

It can have any number of default, static methods but can contain only one abstract method. It can contain any number of Object class methods.

```java
@FunctionalInterface  
interface sayable{  
    void say(String msg);   // abstract method  
    // It can contain any number of Object class methods.  
    int hashCode();  
    String toString();  
    boolean equals(Object obj);  
}  

@FunctionalInterface
public interface Comparator<T> {
    int compare(T o1, T o2);
    boolean equals(Object obj); //does not count toward the interface's abstract method

    default Comparator<T> reversed() {
        return Collections.reverseOrder(this);
    } // ...
    public static <T extends Comparable<? super T>> Comparator<T> reverseOrder() {
        return Collections.reverseOrder();
    }
}

public interface Comparable<T> {
    public int compareTo(T o);
}
```

> Invalid Functional Interface `compile-time error`
A functional interface can extends another interface only when it does not have any abstract method.

```java
interface sayable{  
    void say(String msg);   // abstract method  
}  
@FunctionalInterface  
interface Doable extends sayable{  
    // Invalid '@FunctionalInterface' annotation; Doable is not a functional interface  
    void doIt();  
}
```

**Note that instances of functional interfaces can be created with `lambda expressions`, `method references`, or `constructor references`.**  

However, the compiler will treat any interface meeting the definition of a functional interface as a functional interface regardless of whether or not a FunctionalInterface annotation is present on the interface declaration.


```java
// Assignment context
Predicate<String> p = String::isEmpty;

// Method invocation context
stream.filter(e -> e.getSize() > 10)...

// Cast context
stream.map((ToIntFunction) e -> e.getSize())...
```


----

#### Streams <sup>[stackabuse.com](https://stackabuse.com/java-8-stream-map-examples/)</sup> <sup>oracle article [part1](https://www.oracle.com/technical-resources/articles/java/ma14-java-se-8-streams.html), [part2](https://www.oracle.com/technical-resources/articles/java/architect-streams-pt2.html)</sup>


A Stream is a sequence of objects that supports many different methods that can be combined to produce the desired result.

Consider Java stream as a pipeline that consists of a stream source followed by zero or more intermediate operations and a terminal operation. Stream is not a collection or a data structure where we can store data.

> Types of Streams

Streams can be sequential (created with `stream()`), or parallel (created with `parallelStream()`). Parallel streams can operate on multiple threads, while sequential streams can't.

```java
List<Integer> list = Arrays.asList( 0, 1, 2, 5, 4, 5, 8, 1, 7, 4, 1, 9, 5, 0 );
System.out.println(list);

list.parallelStream().forEach(i -> System.out.print(" "+i));
System.out.println(); // 7 4 1 0 9 1 1 2 8 4 5 5 0 5
list.parallelStream().forEach(i -> System.out.print(" "+i));
System.out.println(); // 7 4 1 4 9 1 5 5 2 8 0 0 1 5
list.parallelStream().forEachOrdered(i -> System.out.print(" "+i));
System.out.println(); // 0 1 2 5 4 5 8 1 7 4 1 9 5 0


list.stream().forEach(i -> System.out.print(" "+i));
System.out.println(); // 0 1 2 5 4 5 8 1 7 4 1 9 5 0
list.stream().forEach(i -> System.out.print(" "+i));
System.out.println(); // 0 1 2 5 4 5 8 1 7 4 1 9 5 0
```
From the output, we can see that the `forEach()` method doesn't maintain the order of the stream, whereas the `forEachOrdered()` method maintains the order of the parallel-stream. `collect()` The `collect()` method performs a mutable reduction operation on the elements of the stream using a Collector.

> Parallel Stream

By default, all stream operations are sequential in Java unless explicitly specified as parallel. Parallel streams are created in Java in two ways.

 * Calling the `parallel()` method on a sequential stream.
 * Calling `parallelStream()` method on a collection.

Parallel streams are useful when we have many independent tasks that can be processed simultaneously to minimize the running time of the program.

```java
list.stream().parallel().forEach(i -> System.out.print(" "+i));
System.out.println(); // 7 4 1 4 9 1 5 5 2 8 0 0 1 5
```

The stream instance is converted to parallel stream by calling `stream.parallel()`. Since the `forEach()` method is called on a parallel stream, the output order will not be same as the input order because the elements are processed parallel.

> Different Operations on Streams

Stream provides various operations that can be chained together to produce results. Stream operations can be classified into two types.

 * **Intermediate Operations**: `Intermediate operations are used to perform actions on stream data and return another stream as output.`
 * **Terminal Operations**: `Terminal operations produce the result of the stream after all the intermediate operations are applied.`


**Intermediate operations** are used to perform actions on stream data and return another stream as output. Intermediate operations include the following methods:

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

<!--StartFragment-->

processElements Action | Aggregate Operation
-- | --
Obtain a source of objects | Stream<E> **stream**()
Filter objects that match a Predicate object | Stream<T> **filter**(Predicate<? super T> predicate)
Map objects to another value as specified by a Function object | <R> Stream<R> **map**(Function<? super T,? extends R> mapper)
Perform an action as specified by a Consumer object | void forEach(Consumer<? super T> action)

<!--EndFragment-->


**Terminal operations** produce the result of the stream after all the intermediate operations are applied.
Some of the terminal operations are:

 * collect() - Returns the result of the intermediate operations performed on the original stream
 * forEach() - A void method used to iterate through the stream
 * reduce() - Returns a single result produced from an entire sequence of elements in the original stream


```java
Stream.of(1, 2, 3, 4, 5)          // Stream source
    .filter(x -> x % 2 == 0)      // Intermediate operation
    .collect(Collectors.toList()) // Terminal operation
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

The most-common methods you will use to convert a stream to a specialized version are `mapToInt`, `mapToDouble`, and `mapToLong`.

#### `Stream.reduce()`, `Stream.count()`

The count() method returns the total number of elements in the stream, 5.

The `Stream.reduce(Integer identity, BinaryOperator<Integer> accumulator)` method performs a reduction on the elements of the stream and returns the value.

identity - the identity value for the accumulating function<br/>
accumulator - an associative, non-interfering, statelessfunction for combining two values

```java
Integer sum = integers.reduce(0, (a, b) -> a+b);
// or
Integer sum = integers.reduce(0, Integer::sum);
```
```java
List<Integer> list2 = new ArrayList<>(Arrays.asList(1, 2, 3, 4, 5, 6, 6));

//reduceClosureFunciton
int sum = 0;
for (int x : numbers) {
    sum += x; 
}
//We essentially “reduced” the list of numbers into one number. There are two parameters in this code: the initial value of the sum variable,
// in this case 0, and the operation for combining all the elements of the list, in this case +.
int reduceSum = list2.stream().reduce(0, (value, sum) -> sum += value);
System.out.println("reduce Sum: " + reduceSum);  // 27

int mapSum = list2.stream().mapToInt(i -> i).sum();
System.out.println("mapToInt Sum: " + mapSum);  // 27

long count = list2.stream().count();
System.out.println("Count: " + count); // 7
```

#### `Stream.max()`, `Stream.min()`

The `min()` and `max()` methods return an Optional that contains the minimum and maximum elements of the stream, respectively, according to the provided comparator.

```java
List<Integer> list = Arrays.asList( 0, 1, 2, 5, 4, 5, 8, 1, 7, 4, 1, 9, 5, 0 );
System.out.println(list);

Integer maxVal = list.stream().max( (i,j) -> i.compareTo(j) ).get();
System.out.println("Max value: "+maxVal); //9
Integer minVal = list.stream().min( (a, b) -> Integer.compare(a, b) ).get();
System.out.println("Min Value: "+minVal); //0

int maxValue = list.stream().reduce(1, Integer::max);
System.out.println("maxValue: "+maxValue);
int minValue = list.stream().reduce(1, Integer::min);
System.out.println("minValue: "+minValue);
```

#### `Stream.distinct()`

The distinct() method is a stateful method (keeps the state of previous elements in mind) and compares elements using the equals() method. If they are distinct/unique, they're returned back, which we can populate into another list.

```java
List<String> list = new ArrayList(Arrays.asList("A", "B", "C", "D", "A", "B", "C", "A", "F", "C"));

List<String> distinctElementList = list.stream()
        .distinct()
        .collect(Collectors.toList());
```

> numeric ranges

Finally, another useful form of numeric streams is numeric ranges. For example, you might want to generate all numbers between 1 and 100. Java SE 8 introduces two static methods available on `IntStream`, `DoubleStream`, and `LongStream` to help generate such ranges: `range and rangeClosed`.

```java
IntStream oddNumbers = 
    IntStream.rangeClosed(10, 30)
             .filter(n -> n % 2 == 1);
```

-----

#### Java: Finding [Duplicate Elements and their occurrence count in a Stream](https://stackabuse.com/java-finding-duplicate-elements-in-a-stream/)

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

<table>
  <tr>
    <th>Stream</th>
    <th>Stream in Detail <sup><a href="https://www.oracle.com/technical-resources/articles/java/ma14-java-se-8-streams.html" rel="nofollow">oracle article</a></sup></th>
  </tr>
  <tr>
<td><pre><code>
List<Integer> transactionsIds = 
    transactions.stream()
                .filter(t -> t.getType() == Transaction.GROCERY)
                .sorted(comparing(Transaction::getValue).reversed())
                .map(Transaction::getId)
                .collect(toList());
</code></pre></td>
<td>
<img src="https://user-images.githubusercontent.com/17373064/224510169-6b318147-4bb0-4cb3-a7b4-a180502d21b9.png" alt="image">
</td>
  </tr>
<tr>
<td><pre><code>
Files.lines(Paths.get("stuff.txt"))
            .map(line -> line.split("\\s+")) // Stream<String[]>
            .flatMap(Arrays::stream) // Stream<String>
            .distinct() // Stream<String>
            .forEach(System.out::println);
</code></pre></td>
<td>
<img src="https://user-images.githubusercontent.com/17373064/224544983-47448c70-5e9e-40fa-8016-a32f8ea51c72.png" alt="image">
</td>
  </tr>
<tr>
<td><pre><code>
Map<Currency, List<Transaction>> transactionsByCurrencies =
    transactions.stream().collect(groupingBy(
     Transaction::getCurrency));
</code></pre></td>
<td>
<img src="https://user-images.githubusercontent.com/17373064/224545029-312751b2-385b-46bc-9335-6a91d17a64d5.png" alt="image">
</td>
  </tr>
</table>

---

#### Java StringJoiner

Java added a new final class StringJoiner in java.util package. It is used to construct a sequence of characters separated by a delimiter. Now, you can create string by passing delimiters like comma(,), hyphen(-) etc. You can also pass prefix and suffix to the char sequence.

```java
StringJoiner joinNames = new StringJoiner(",", "[", "]");   // passing comma(,) and square-brackets as delimiter   
joinNames.add("Yash");
joinNames.add("Yash777");

StringJoiner joinNames2 = new StringJoiner(":", "[", "]");   // passing comma(,) and square-brackets as delimiter   
joinNames2.add("Yash7");
joinNames2.add("Yash777");

System.out.println(joinNames);  // [Yash,Yash777]
System.out.println(joinNames2); // [Yash7:Yash777]
		
StringJoiner merge = joinNames.merge(joinNames2);
System.out.println(merge); // [Yash,Yash777,Yash7:Yash777]
```

