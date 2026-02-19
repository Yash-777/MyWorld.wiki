
Java 8 ships with several new features but the most significant are the following:

Feature Name | Description
-- | --
**Lambda expression** | A function that can be shared or referred to as an object.<br/>_a new language feature allowing treating actions as objects_
**Functional Interfaces** | Single abstract method interface.<br/>_an interface with maximum one abstract method, implementation can be provided using a Lambda Expression_
**Method References** | Uses function as a parameter to invoke a method.<br/>_enable defining Lambda Expressions by referring to methods directly using their names_
**Default method** | It provides an implementation of methods within interfaces enabling 'Interface evolution' facilities.<br/>_give us the ability to add full implementations in interfaces besides abstract methods_
**Stream API** | Abstract layer that provides pipeline processing of the data.<br/>_a special iterator class that allows processing collections of objects in a functional manner_
Date Time API | New improved joda-time inspired APIs to overcome the drawbacks in previous versions<br/>_an improved, immutable JodaTime-inspired Date API_
**Optional** | Wrapper class to check the null values and helps in further processing based on the value.<br />_special wrapper class used for expressing optionality_
**Nashorn, JavaScript Engine** | An improvised version of JavaScript Engine that enables JavaScript executions in Java, to replace Rhino.<br/>Java-based engine for executing and evaluating JavaScript code <sup>[Example](https://stackoverflow.com/a/49171551/5081877)</sup>
StringJoiner | `StringJoiner joinNames = new StringJoiner(",", "[", "]"); `

<details><summary>Java 8 new features</summary>

#### [Functional Interface](http://www.baeldung.com/java-8-functional-interfaces#Functional)
All functional interfaces are recommended to have an informative **`@FunctionalInterface`** annotation.<br />

> _**Any Interface with single abstract method is called Functional Interface. Since there is only one abstract method, there is no confusion in applying the lambda expression to that method.**_

A functional interface SAM(Single Abstract Method)
 * default methods do not count
 * not matching a public method of java.lang.Object

Where its implementation may be treated as lambda expressions.


```java
@FunctionalInterface
public interface BiFunction<T, U, R> {
    R apply(T t, U u);
    default <V> BiFunction<T, U, V> andThen(Function<? super R, ? extends V> after) {
      Objects.requireNonNull(after);
      return (T t, U u) -> after.apply(apply(t, u));
    }
}
```

Functional interfaces, which are gathered in the [java.util.function](https://docs.oracle.com/javase/8/docs/api/java/util/function/package-summary.html) package, satisfy most developers’ needs in providing target types for lambda expressions and method references. Each of these interfaces is general and abstract, making them easy to adapt to almost any lambda expression.
There are a lot of functional interfaces in the java.util.function package, the more common ones include but not limited to:

 * Function – it takes one argument and returns a result
 * Consumer – it takes one argument and returns no result (represents a side effect)
 * Supplier – it takes not argument and returns a result
 * Predicate – it takes one argument and returns a boolean
 * BiFunction – it takes two arguments and returns a result
 * BinaryOperator – it is similar to a BiFunction, taking two arguments and returning a result. The two arguments and the result are all of the same types
 * UnaryOperator – it is similar to a Function, taking a single argument and returning a result of the same type

```java
class Method_References {
    main() {
        BiFunction<Integer, Integer, Integer> adder = Method_References::add;
        Integer apply = adder.apply(10, 20);
          System.out.println("Apply : "+ apply);
    }
    public static int add(int a, int b){
        return a+b;
    }
}
``` 

#### Method References
Method references help to point to methods by their names. A method reference is described using **`::`** (double colon) symbol. A method reference can be used to point the following types of methods −

 * _**Static methods**_ (Containing-Class::staticMethodName)
<br />**`System.out::println`** method is a static method reference to `println method` of out object of System class.
 
```java
Class System {
    static PrintStream out;
}
Class PrintStream {
    println();
}

public static void staticCalls() {
    Random random = new Random();
    random.ints().limit(10).forEach(System.out::println);
    
    // Static Reference @FunctionalInterface « <arg1, arg2, return>
    BiFunction<Integer, Integer, Integer> args2WithRetunVal = LambdaExpression::add;
    Integer applyArgs = args2WithRetunVal.apply(10, 20);
    System.out.println("Accepts two arguments and produces a result : "+ applyArgs);
    
    Function<Integer, Integer> args1WithRetunVal = LambdaExpression::add10;
    Integer applyArgument = args1WithRetunVal.apply(10);
    System.out.println("Accepts one argument and produces a result : "+ applyArgument);

    Consumer<Integer> args1WithNoReturnVal = LambdaExpression::printVlaue;
    args1WithNoReturnVal.accept(10);
}
```

 * **Instance methods** (containingObject::instanceMethodName)

```java
// Instance Reference
Consumer<Integer> args1WithNoReturnVal_OBJ = new LambdaExpression()::printVlaue_obj;
args1WithNoReturnVal_OBJ.accept(20);
```

 * **Constructors using new operator** (TreeSet::new)

```java
Stream<Integer> intStream = Stream.of(1,2,3,4);
Integer[] intArray = intStream.toArray(Integer[]::new);
```

Reference Class:
```java
public class LambdaExpression {
    public static int add(int a, int b){
        return a+b;
    }
    public static int add10(int a){
        return a+10;
    }
    public static void printVlaue(int a){
        System.out.println("accepts a single input argument and returns no result."+ a);
    }
    public void printVlaue_obj(int a){
        System.out.println("OBJ « accepts a single input argument and returns no result."+ a);
    }
}
```

#### Lambda Expressions

Java 8 provide support for lambda expressions only with functional interfaces. Functional Interface is also a new feature introduced in Java 8. Any Interface with single abstract method is called Functional Interface. Since there is only one abstract method, there is no confusion in applying the lambda expression to that method.

> [Note](https://docs.oracle.com/javase/tutorial/java/javaOO/arguments.html#Parameter Types): If you want to pass a method into a method, then use a lambda expression or a method reference.

Syntax:
```javascript
(parameters) -> expression
    (or) 
(parameters) -> { statements; }
```

 * [Java SE 8: Lambda Quick Start](http://www.oracle.com/webfolder/technetwork/tutorials/obe/java/Lambda-QuickStart/index.html)
 * [The Java<sup>™</sup> Tutorials : Lambda Expressions](https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html)

<img alt="alt text" src="https://vinta-cms.s3.amazonaws.com/media/filer_public/ac/a5/aca5b611-fcb7-4391-945a-fe83e3a38ba1/arrow.png" height="180" />

 * [JavaScript's Lambda and Arrow Functions](https://www.vinta.com.br/blog/2015/javascript-lambda-and-arrow-functions/)
 * [Lambda means "function used as data"](https://gist.github.com/ericelliott/414be9be82128443f6df)

Example : 
```java
@FunctionalInterface
public interface Runnable {
    public abstract void run();
}

// Anonymous InnerClass
Runnable r = new Runnable() {
    public void run() {
        System.out.println("Anonymous InnerClass");
    }
};
Thread t = new Thread(r);
t.start();

// Runnable using Lambda expression.
Runnable r2 = () -> System.out.println("Runnable using Lambda expression.");
Thread t2 = new Thread( r2 );
t2.start();

// Iterating over collection elements.
List<String> stringList = new ArrayList<String>();
stringList.add("Yash");
stringList.add("M");

for (String string : stringList) {
    System.out.println("Contents of List : "+string);
}

stringList.stream().forEach( (string) -> { System.out.println("Contents : "+string); } );
```

[Lambda Expression and Objects](https://www.nagarro.com/en/perspectives/post/26/lambda-expressions-in-java-8-why-and-how-to-use-them)

In Java, any lambda expression is an object as is an instance of a functional interface. We can assign a lambda expression to any variable and pass it like any other object. See the example below on how a lambda expression is assigned to a variable, and how it is invoked.

```java
@FunctionalInterface 
interface TaskComparator {
    public boolean compareTasks (int al, int a2); 
}
public class TaskComparatcrImpL {
    public static void main (String[] args) {
        TaskComparator myTasComparator = (int al, int a2) -> {return al > a2;};
        
        boolean result = myTasComparator.compareTasks(5, 2);
        System.out.println ( result );
        
        boolean result2 = myTasComparator.compareTasks(5, 10);
        System.out.println ( result2 );
    }
}
```

#### Stream API

> **_The Streams API will internally decompose your query to leverage the multiple cores on your computer._**

To summarize what we’ve learned so far, working with streams, in general, involves three things: 

 * A datasource (such as a collection) on which to perform a query
 * A chain of intermediate operations, which form a stream pipeline
 * One terminal operation, which executes the stream pipeline and produces a result 

```java
String lastItem = Stream.of(str.split("-")).reduce((first,last)->last).get();

Collections.sort(names, (s1, s2) -> s1.compareTo(s2));
Collections.sort( empList, Comparator.comparing( Employee::getCreationTime )
                                     .thenComparing( Employee::getName ));
```

Example: [Lesson: Aggregate Operations](https://docs.oracle.com/javase/tutorial/collections/streams/index.html)

```java
public class Person {
    public enum Sex {
        MALE, FEMALE
    }

    String name;
    LocalDate birthday;
    Sex gender, emailAddress;
}
```
**Pipelines and Streams** « A pipeline is a sequence of aggregate operations. The following example prints the male members contained in the collection roster with a pipeline that consists of the aggregate operations filter and forEach:

```java
roster
    .stream()
    .filter(e -> e.getGender() == Person.Sex.MALE)
    .forEach(e -> System.out.println(e.getName()));
```
Compare this example to the following that prints the male members contained in the collection roster with a for-each loop:

```java
for (Person p : roster) {
    if (p.getGender() == Person.Sex.MALE) {
        System.out.println(p.getName());
    }
}
```

parallelism – there is an overhead in the added complexity of identifying and breaking out the units of work and then coordinating the parallel processing. Then there is also the issue of latency in reading the data – the savings found in using parallel cores for processing is to try to keep each CPU core busy all the time – which requires reading data as and when is needed without delay. 

Spliterator interface
A new interface added to java.util is the Spliterator, which as the name implies, is a new special kind of Iterator that can traverse a Collection
<br />
Spliterator itself does not provide the parallel processing behaviour. Instead, the Spliterator is there to support parallel traversal of the suitably partitioned parts of a Collection.

```java
List<String> stringList = new ArrayList<String>();
        stringList.add("Yash");
        stringList.add("M");

Stream<String> stream = stringList.stream();
stream.forEach( (string) -> { System.out.println("Contents : "+string); } );

// Exception in thread "main" java.lang.IllegalStateException: stream has already been operated upon or closed
Spliterator<String> splitIttr = stringList.spliterator();
System.out.println("Spliterator Char : "+ splitIttr.characteristics());
```

java.util.Collections « java.util.Spliterator « Example:

```java
public interface Iterable<T> {
    default void forEach(Consumer<? super T> action) {
        Objects.requireNonNull(action);
        for (T t : this) {
            action.accept(t);
        }
    }
    default Spliterator<T> spliterator() {
        return Spliterators.spliteratorUnknownSize(iterator(), 0);
    }
}

public interface Collection<E> extends Iterable<E> {

    @Override
    default Spliterator<E> spliterator() {
        return Spliterators.spliterator(this, 0);
    }
}

public interface List<E> extends Collection<E> {
    @snice1.8
    replaceAll(UnaryOperator<E> operator) {}
    sort(Comparator<? super E> c) {}
    
    @Override
    default Spliterator<E> spliterator() {
        return Spliterators.spliterator(this, Spliterator.ORDERED);
    }
}

public class ArrayList<E> extends AbstractList<E>
                          implements List<E>, RandomAccess, Cloneable, java.io.Serializable {
    @Override
    public Spliterator<E> spliterator() {
        return new ArrayListSpliterator<>(this, 0, -1, 0);
    }

    /** Index-based split-by-two, lazily initialized Spliterator */
    static final class ArrayListSpliterator<E> implements Spliterator<E> {
     //...
    }
}
```

```java
List<String> listItems = Arrays.asList("Lambdas", "Default Method", "Stream API", "Date API", "Lambdas");

System.out.println("Functional interface Predicate.");
Predicate<String> startsWith = names -> names.startsWith("D");

listItems.stream()
    .filter( endsWith )
    .forEach( System.out::println ); // .collect(Collectors.toList());
```

#### Nashorn is a JavaScript engine developed in the Java programming language by Oracle. It is based on the Da Vinci Machine and has been released with Java 8.

[Example](https://stackoverflow.com/a/49171551/5081877)

```java
ScriptEngineManager manager = new ScriptEngineManager();
ScriptEngine engine = manager.getEngineByName("JavaScript");

// Script Variables « expose java objects as variable to script.
engine.put("strJS", str);

engine.eval("print('Script Variables « expose java objects as variable to script.', strJS)");
```

#### [Date and Time APIs](https://www.nagarro.com/de/perspectives/post/28/java-8-new-date-and-time-api) : [Joda](https://github.com/js-joda/js-joda)

 * LocalDate – Day, month, year
 * LocalTime – Time of day only
 * LocalDateTime – Both date and time
 * ZonedDateTime - timezone specific
 * Duration is a time-based amount of time, such as '34.5 seconds'.
 * Period is a date-based amount of time in the ISO-8601 calendar system, such as '2 years, 3 months and 4 days'.

```java
// Preior to Java8
Date startDate = Calendar.getInstance().getTime();
System.out.println("Calendar : "+ startDate ); // Thu Apr 26 15:42:03 IST 2018

LocalTime java8 = LocalTime.now();
System.out.println("Java 8 : "+ java8); // 15:42:04.080
```
 
Instant and Duration: Example for [method execution time](https://stackoverflow.com/a/34086460/5081877).
```java
Instant start = Instant.now();
//...
Thread.sleep(5000);
//...
Instant end = Instant.now();
System.out.println(Duration.between(start, end));
```

-----

Examples:

```java
Integer[] intArray = {1, 2, 3, 4, 5, 6, 7, 8 };
List<Integer> listOfIntegers =
    new ArrayList<>(Arrays.asList(intArray));
    System.out.println("Sum of integers: " +
        listOfIntegers
            .stream()
            .reduce(Integer::sum).get());
```

[Figure 1](http://www.oracle.com/technetwork/articles/java/ma14-java-se-8-streams-2177646.html) illustrates the Java SE 8 code. First, we obtain a stream from the list of transactions (the data) using the stream() method available on List. Next, several operations (filter, sorted, map, collect) are chained together to form a pipeline, which can be seen as forming a query on the data.

![http://www.oracle.com/ocom/groups/public/@otn/documents/digitalasset/2179048.jpg](http://www.oracle.com/ocom/groups/public/@otn/documents/digitalasset/2179048.jpg)

##### Getting Started with Streams

Let’s start with a bit of theory. What’s the definition of a stream? A short definition is “a sequence of elements from a source that supports aggregate operations.” Let’s break it down: 

 * Sequence of elements: A stream provides an interface to a sequenced set of values of a specific element type. However, streams don’t actually store elements; they are computed on demand.
Source: Streams consume from a data-providing source such as collections, arrays, or I/O resources.
 * Aggregate operations: Streams support SQL-like operations and common operations from functional programing languages, such as filter, map, reduce, find, match, sorted, and so on. 
Furthermore, stream operations have two fundamental characteristics that make them very different from collection operations:

 * Pipelining: Many stream operations return a stream themselves. This allows operations to be chained to form a larger pipeline. This enables certain optimizations, such as laziness and short-circuiting, which we explore later.
 * Internal iteration: In contrast to collections, which are iterated explicitly (external iteration), stream operations do the iteration behind the scenes for you. 

![http://www.oracle.com/ocom/groups/public/@otn/documents/digitalasset/2179051.jpg](http://www.oracle.com/ocom/groups/public/@otn/documents/digitalasset/2179051.jpg)

---

</details>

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
<td><pre lang="java">
interface I1 {
    static void i1() {
        System.out.println("I1 static function");
    }
    default void print() {
        System.out.println("I1 print");
    }
}
</pre></td>
<td><pre lang="java">
interface I2 {
    static void i2() {
        System.out.println("I2 static function");
    }
    default void print() {
        System.out.println("I2 print");
    }
}
</pre></td>
</tr>
<tr>
<td colspan="2"><pre lang="java">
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
</pre></td>
</tr>
</table>

---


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
interface Addable{ // @FunctionalInterface - as its having Single abstract method
	int add(int a, int b);
	//int deleted(a); Leads to error in Lambda expression, as two abstract methods
}
  
public class LambdaExpressionExample {  
    public static void main(String[] args) {  
          
        // Lambda expression without return keyword.  
        Addable ad1=(a,b) -> (a+b);  // The target type of this expression must be a functional interface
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

<table>
  <tr>
    <th>With out Annotation</th>
    <th>With Annotation - <code>@interface FunctionalInterface {}</code></th>
  </tr>
<tr>
<td><pre lang="java">
interface Addable { // @FunctionalInterface - as its having Single abstract method
  int add(int a, int b);
  //int deleted(a); Leads to error in Lambda expression, as two abstract methods
<br/>
  // It can contain any number of Object class methods.
  boolean equals(Object obj); // public boolean equals(Object obj) { return (this == obj); }
  // Invalid : protected native Object clone() → Protected & Creates and returns a copy of this object.
  //public final native void notify(); → Cannot override the final method from Object
}
</pre></td>
<td><pre lang="java">
@FunctionalInterface
interface Sayable {
  void say(String msg); // abstract method
<br/>
  // It can contain any number of Object class methods.
  int hashCode(); // public native int hashCode();
  String toString(); // public String toString() { return getClass().getName() + "@" + Integer.toHexString(hashCode()); }
}
</pre></td>
</tr>
<tr>
<td colspan="2">
Invalid Functional Interface <code>compile-time error</code> <b>A functional interface can extends another interface only when it does not have any abstract method.</b>
<pre lang="java">
@FunctionalInterface  
interface Saydoit extends Sayable { // Including it is having two abstract methods
    // Invalid '@FunctionalInterface' annotation; Saydoit is not a functional interface
    void doIt();
}
</pre></td>
</tr>
</table>

Sorting Techniques (`Comparable-CompareTo(obj)`, `Comparator-comapre(obj1, obj2)` )

<table>
  <tr>
    <th>Comparable - With out Annotation</th>
    <th>Comparator - With Annotation - <code>@interface FunctionalInterface {}</code></th>
  </tr>

<tr>
<td>
<pre lang="java">
package java.lang;
// @since 1.2 - Single sort sequence
public interface Comparable&lt;T&gt; {
    public int compareTo(T o); // single abstract method
}
</pre></td>
<td><pre lang="java">
@FunctionalInterface // java 8
public interface Comparator&lt;T&gt; {
  int compare(T o1, T o2);
<br/>
  boolean equals(Object obj); //does not count toward the interface&#39;s abstract method
}
</pre>
<hr/>
<details close> <summary>Methods added as part of Java-8</summary>

<pre lang="java">
  public static &lt;T extends Comparable&lt;? super T&gt;&gt; Comparator&lt;T&gt; reverseOrder() {
    return Collections.reverseOrder();
  }
  public static &lt;T extends Comparable&lt;? super T&gt;&gt; Comparator&lt;T&gt; naturalOrder() {
    return (Comparator&lt;T&gt;) Comparators.NaturalOrderComparator.INSTANCE;
  }
  //... comparing(), comparingInt(), comparingLong(), comparingDouble()
  public static &lt;T, U&gt; Comparator&lt;T&gt; comparing(
          Function&lt;? super T, ? extends U&gt; keyExtractor,
          Comparator&lt;? super U&gt; keyComparator) {
      Objects.requireNonNull(keyExtractor);
      Objects.requireNonNull(keyComparator);
      return (Comparator&lt;T&gt; &amp; Serializable)
          (c1, c2) -&gt; keyComparator.compare(keyExtractor.apply(c1),
                                            keyExtractor.apply(c2));
  }
  default Comparator&lt;T&gt; reversed() {
    return Collections.reverseOrder(this);
  }
  default Comparator&lt;T&gt; thenComparing(Comparator&lt;? super T&gt; other) {
    Objects.requireNonNull(other);
    return (Comparator&lt;T&gt; &amp; Serializable) (c1, c2) -&gt; {
        int res = compare(c1, c2);
        return (res != 0) ? res : other.compare(c1, c2);
    };
  }
</pre>

</details>
</td>
</tr>
<tr>
<td><pre lang="java">
List&lt;String&gt; list = Arrays.asList("Banana", "Apple", "Mango", "Cherry");
//String already implements Comparable&lt;String&gt; - compareTo provided
Collections.sort(list, (s1, s2) -&gt; s1.compareTo(s2));
System.out.println("Comparable&lt;String&gt; with lambda: " + list);
  // [Apple, Banana, Cherry, Mango]
<br/>
//Integer already implements Comparable&lt;Integer&gt; - compareTo provided
List&lt;Integer&gt; ascendingComparable = listBoxed.stream()
     .sorted((s1, s2) -&gt; s1.compareTo(s2))  // ascending
     .collect(Collectors.toList());
System.out.println("ascendingComparable  : " + ascendingComparable);
<br/>
List&lt;Integer&gt; descendingComparable = listBoxed.stream()
     .sorted((s1, s2) -&gt; s2.compareTo(s1))  // ✅ reversed: s2 vs s1
     .collect(Collectors.toList());
System.out.println("descendingComparable : " + descendingComparable);
</pre></td>
<td>
<pre lang="java">
// Premitive Array [Auto-Box to Wrapper class]
int[] arr = {10, 40, 10, 30, 30, 20}; // {} syntax → array
// ❌ Wrong way (very common mistake) use Manual loop
//List&lt;int[]&gt; listWorngWay = Arrays.asList(arr); // NOT what you want
List&lt;Integer&gt; listBoxed =  Arrays.stream(arr) // (or) IntStream.of(arr)
		.boxed().collect(Collectors.toList());
</pre>
<hr/>
<pre lang="java">
// Using Comparator.naturalOrder() / reverseOrder()
List&lt;Integer&gt; ascending = listBoxed.stream()
     //.sorted((a, b) -&gt; a - b)             // arithmetic ascending  ⚠️ overflow risk
     .sorted(Comparator.naturalOrder())      // ✅ safe ascending
     .collect(Collectors.toList());
System.out.println("ascending  : " + ascending);
<br/>
List&lt;Integer&gt; descending = listBoxed.stream()
     //.sorted((a, b) -&gt; b - a)             // arithmetic descending ⚠️ overflow risk
     .sorted(Comparator.reverseOrder())      // ✅ safe descending
     .collect(Collectors.toList());
System.out.println("descending : " + descending);
</pre></td>
</tr>
<tr>
<td><pre lang="java">
@Data @AllArgsConstructor @NoArgsConstructor
class Student /* implements Comparable<Student> */ {
    String name;
    int age;
//    @Override
//    // Before Java 8: only a single sort sequence possible via Comparable
//    // From  Java 8 : multiple sort sequences via Comparator (lambda / method ref)
//    public int compareTo(Student s) {
//        return this.name.compareTo(s.name); // default sort: by name ascending
//    }
    @Override
    public String toString() {
        return name + "-" + age;  // Amit-19
    }
}
<br/>
//─── Student sorts ──────────────────────
List&lt;Student&gt; students = Arrays.asList(
        new Student("Ravi", 25),
        new Student("Amit", 19),
        new Student("Zara", 20),
        new Student("Amit", 25), // same name as "Amit" → age breaks the tie
        new Student("Zara", 18)  // same name as "Zara" → age breaks the tie
);
//// Uses Student.compareTo → sorts by name ascending (Comparable)
//Collections.sort(students); // Comparable.compareTo( a )
System.out.println("Collections.sort (name asc) : " + students);
<br/>
//char at index is a primitive char — NOT a class, so no .compareTo() on it ❌
//s2.name.charAt(1).compareTo(s1.name.charAt(1)) → compile error
//Use Character.compare(c1, c2) or compare full String instead ✅
List&lt;Student&gt; byNameDesc = students.stream()
     .sorted((s1, s2) -&gt; s2.name.compareTo(s1.name)) // String Comparable, desc
     .collect(Collectors.toList());
System.out.println("Name desc (lambda)           : " + byNameDesc);
// [Zara-20, Zara-18, Ravi-25, Amit-19, Amit-25]
<br/>
//int age is a primitive — NOT a class, so no .compareTo() on it ❌
//s2.age.compareTo(s1.age) → compile error
//Use Integer.compare(a, b) ✅
List&lt;Student&gt; byAgeDesc = students.stream()
     .sorted((s1, s2) -&gt; Integer.compare(s2.age, s1.age)) // int primitive → Integer.compare
     .collect(Collectors.toList());
System.out.println("Age  desc (lambda)           : " + byAgeDesc);
// [Ravi-25, Amit-25, Zara-20, Amit-19, Zara-18]
</pre></td>
<td><pre lang="java">
//Comparator.comparing — name ascending
List&lt;Student&gt; cc3 = students.stream()
     .sorted(Comparator.comparing(s -&gt; s.name))
     .collect(Collectors.toList());
System.out.println("Name asc  (Comparator)       : " + cc3);
// [Amit-19, Amit-25, Ravi-25, Zara-20, Zara-18]
<br/>
//Comparator.comparing — name descending  ✅ added
//cast needed because .reversed() loses type inference on raw lambda
List&lt;Student&gt; cc3Desc = students.stream()
     //.sorted(Comparator.comparing(s -&gt; s.name).reversed()) // ❌ Cannot infer type argument(s)
     .sorted(Comparator.comparing((Student s) -&gt; s.name).reversed())
     .collect(Collectors.toList());
System.out.println("Name desc (Comparator)       : " + cc3Desc);
// [Zara-20, Zara-18, Ravi-25, Amit-19, Amit-25]
<br/>
// 1️⃣ Multi-key sort: age asc, then name asc  ✅ added (thenComparing)
List&lt;Student&gt; multiSort = students.stream()
     .sorted(Comparator.comparing((Student s) -&gt; s.name)
                       .thenComparing(s -&gt; s.age))
     .collect(Collectors.toList());
System.out.println("Age asc + Name asc (multi)   : " + multiSort);
// [Amit-19, Amit-25, Ravi-25, Zara-18, Zara-20]
<br/>
//2️⃣ name asc → age desc
List&lt;Student&gt; nameAscAgeDesc = students.stream()
     .sorted(Comparator.comparing((Student s) -&gt; s.name)
                       .thenComparing(Comparator.comparing((Student s) -&gt; s.age).reversed()))
     .collect(Collectors.toList());
System.out.println("name asc  + age desc : " + nameAscAgeDesc);
// [Amit-25, Amit-19, Ravi-25, Zara-20, Zara-18]
<br/>
//3️⃣ name desc → age asc
List&lt;Student&gt; nameDescAgeAsc = students.stream()
     .sorted(Comparator.comparing((Student s) -&gt; s.name).reversed()
                       .thenComparing(s -&gt; s.age))
     .collect(Collectors.toList());
System.out.println("name desc + age asc  : " + nameDescAgeAsc);
// [Zara-18, Zara-20, Ravi-25, Amit-19, Amit-25]
<br/>
//4️⃣ name desc → age desc
List&lt;Student&gt; nameDescAgeDesc = students.stream()
     .sorted(Comparator.comparing((Student s) -&gt; s.name).reversed()
                       .thenComparing(Comparator.comparing((Student s) -&gt; s.age).reversed()))
     .collect(Collectors.toList());
System.out.println("name desc + age desc : " + nameDescAgeDesc);
// [Zara-20, Zara-18, Ravi-25, Amit-25, Amit-19]
</pre></td>
</tr>
</table>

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

<table>
  <tr>
    <th><code>Collectors.toMap(Function.identity(), value -> 1L, Long::sum)</code> : <code>Map<Integer, Long></code></th>
    <th><code>Collectors.groupingBy(Function.identity(), Collectors.counting())</code> : <code>Map<Integer, Long></code></th>
  </tr>

  <tr>
    <td>
Alternatively, you can also count the occurrence's of duplicate elements and keep that information in a map that contains the duplicate elements as keys and their frequency as values.
      <pre lang="java">
// Premitive Array [Auto-Box to Wrapper class]
int[] arr = {10, 40, 10, 30, 30, 20}; // {} syntax → array
// ❌ Wrong way (very common mistake) use Manual loop
//List&lt;int[]&gt; listWorngWay = Arrays.asList(arr); // NOT what you want
<br/>
IntStream ofIntArr = Arrays.stream(arr); // (or) IntStream.of(arr)
<br/>
Map&lt;Integer, Long&gt; map = Arrays.stream(arr).boxed()
		//.collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));
		.collect(Collectors.toMap(Function.identity(), value -&gt; 1L, Long::sum));
		//.collect(Collectors.toMap(Function.identity(), value -&gt; 1, Integer::sum)); // Map&lt;Integer, Integer&gt;
      </pre>
    </td>
    <td>
In our case, the method receives two parameters - <code>Function.identity()</code>, that always returns its input arguments and <code>Collectors.counting()</code>, that counts the elements passed in the stream.
      <pre lang="java">
List&lt;Integer&gt; listBoxed =  Arrays.stream(arr) // (or) IntStream.of(arr)
		.boxed()
		.collect(Collectors.toList());
<br/>
Map&lt;Integer, Long&gt; map = listBoxed.stream()
	.collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));
	//.collect(Collectors.toMap(Function.identity(), value -&gt; 1L, Long::sum));
<br/>
System.out.println("map → "+map); // map → {20=1, 40=1, 10=2, 30=2}
      </pre>
    </td>
  </tr>
</table>

> `Collections.frequency()`
Collections.frequency() is another method that comes from Java Collections class that counts the occurrences of a specified element in the input stream by traversing each element. It takes two parameters, the collection and the element whose frequency is to be determined.

Now, we'll `filter()` the stream for each element that has a frequency() larger than 1:

<table>
  <tr>
    <th><code>Collections.frequency(Collection<?> c, Object o)</code></th>
    <th>Set Interface - <code>add(key):boolean</code></th>
  </tr>
<tr>
<td><pre lang="java">
Set&lt;Integer&gt; repeatedMoreThanOnceSet = listBoxed.stream()
        .filter(i -&gt; Collections.frequency(listBoxed, i) &gt; 1) // new Stream → [10, 10, 30, 30]
        .collect(Collectors.toSet()); // Set interface avoid duplicates
System.out.println("repeatedMoreThanOnceSet → "+repeatedMoreThanOnceSet);
<br/>
List&lt;Integer&gt; repeatedMoreThanOnceList = listBoxed.stream()
        .filter(i -&gt; Collections.frequency(listBoxed, i) &gt; 1) // new Stream → [10, 10, 30, 30]
        .distinct() // avoid duplicates: new Stream → [10, 30]
        .collect(Collectors.toList());
System.out.println("repeatedMoreThanOnceList → "+repeatedMoreThanOnceList);
</pre></td>
<td><pre lang="java">
Set&lt;Integer&gt; seen = new HashSet&lt;&gt;();
System.out.println("seen:"+ seen.add(777)); // true  : element to be added to this set
System.out.println("seen:"+ seen.add(777)); // false : element is already in set
List&lt;Integer&gt; duplicates = listBoxed.stream()
        .filter(n -&gt; !seen.add(n)) // new Stream → [10, 30]
        .collect(Collectors.toList());
System.out.println("duplicates → "+duplicates);
<hr/>
Set&lt;Integer&gt; seen = new HashSet&lt;&gt;();
Set&lt;Integer&gt; duplicates = new HashSet&lt;&gt;();
Arrays.stream(arr)
        .forEach(n -&gt; {
            if (!seen.add(n)) {
                duplicates.add(n);
            }
        });
System.out.println("duplicates → "+duplicates);
</pre></td>
</tr>
</table>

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

