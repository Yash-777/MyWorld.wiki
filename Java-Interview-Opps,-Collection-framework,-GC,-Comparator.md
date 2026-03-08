```java
/** Number of CPUS, to place bounds on some sizings */
static final int NCPU = Runtime.getRuntime().availableProcessors();
```

 * [Object Oriented Programming Concepts](https://www.youtube.com/watch?v=5SWKbS87p98)

----

**ClassNotFoundException** and **NoClassDefFoundError** `both indicate a missing class at runtime`, but they occur in different scenarios and have different root causes and handling requirements. 
 * **ClassNotFoundException** happens when your code explicitly tries to load a class by name and fails because it is missing at runtime.
 * **NoClassDefFoundError** happens when your code compiled successfully because the class was present, but the JVM cannot find the class's definition during execution.

----

<details><summary><code>if-else</code> vs <code>switch</code>, <code>Ternary Operator</code></summary>

<table>
  <tr>
    <th><code>🔹 if - else</code><br/><code>🔹 Ternary Operator</code></th>
    <th><code>🔹 switch</code></th>
  </tr>
<tr>
<td><pre lang="java">
🔹 if - else
 * Evaluates boolean expression — any condition
 * Handles ranges, complex conditions, multiple types
 * Goes top to bottom — first match wins
 * else is optional
 
int marks = 75;
<br/>
// multiple condition expressions
if (marks &gt;= 90) {
    System.out.println("Grade A");
} else if (marks &gt;= 75) {
    System.out.println("Grade B");
} else if (marks &gt;= 60) {
    System.out.println("Grade C");
} else {
    System.out.println("Fail");
}
<br/>
// complex conditions — switch cannot do this ✅
if (age > 18 && country.equals("India") && !isBanned) {
    System.out.println("Eligible");
}
<br/>
// null check — switch throws NPE on null ✅
if (name != null && name.equals("John")) { }
<br/>
// range check — switch cannot do this ✅
if (salary &gt;= 50000 && salary &lt;= 100000) { }
</pre>
<pre lang="java">
🔹 One-line Conditional (Ternary Operator)
<br/>
// condition ? true : false
int age = 20;
String result = age &gt;= 18 ? "Adult" : "Minor";   // ✅ one line
<br/>
// nested ternary — avoid, hard to read ⚠️
String grade = marks &gt;= 90 ? "A" : marks &gt;= 75 ? "B" : marks &gt;= 60 ? "C" : "Fail";
<br/>
// common uses
int max    = a > b ? a : b;
String msg = user != null ? user.getName() : "Guest";
return isValid ? process() : throwError();
</pre>
</td>
<td><pre lang="java">
🔹 switch
 * Evaluates single variable against constants
 * Cleaner than multiple if-else for fixed values
 * Works with int, char, String, enum — not boolean, long, float
 * Fall-through — without break continues to next case
<br/>
// Traditional switch — fall-through risk ⚠️
int day = 3;
switch (day) {
    case 1:
        System.out.println("Monday");
        break;          // ⚠️ forget break — falls to next case
    case 2:
        System.out.println("Tuesday");
        break;
    default:
        System.out.println("Other");
}
<br/>
// switch with enum — Best Use Case ✅
// String constants -> String status = "ACTIVE";
enum Status { PENDING, ACTIVE, INACTIVE, BLOCKED }
Status status = Status.ACTIVE;
switch (status) {
    case PENDING:
        System.out.println("Awaiting approval");
        break;
    case ACTIVE:
        System.out.println("User is active");
        break;
    case INACTIVE:
        System.out.println("User inactive");
        break;
    case BLOCKED:
        System.out.println("User blocked");
        break;
}
</pre></td>
</tr>
</table>

</details>

----

<details><summary><b>Encapsulation</b> is the process of binding (wrapping) data members and member functions into a single unit.</summary>

**Encapsulation** <sup>[@SeleniumExpress](https://www.youtube.com/shorts/ACmi5D_s7_k)</sup>

<table>
  <tr>
    <th>🔒Encapsulation</th>
    <th>💊 Diagram 👇</th>
  </tr>
<tr>
<td><pre lang="java">
Encapsulation is the process of binding (wrapping) data members and member functions into a single unit.
<br/>
Example: A class in Object-Oriented Programming (OOP).
 * Data members should not be directly accessible from outside the class.
 * They are usually declared as private to ❌ restrict direct access.
 * Access to these data members is provided through public methods such as getter and setter methods (or other controlled methods).
<br/>
Simple Explanation: Encapsulation helps in data hiding and protects data from unauthorized access by allowing controlled interaction through methods.
</pre></td>
<td><pre lang="java">
🔐 Concept in One Line: Encapsulation = Data + Methods packed together like medicine inside a capsule with controlled access.
<br/>
Class (The Container): `Data Members (Variables)` & `Member Functions (Methods)` 👉 Both are packed into one single unit.
👉 Class   = Capsule 💊
👉 Data    = Medicine inside
👉 Methods = Safe way to use it
</pre>
<img width="800" height="300" alt="image" src="https://github.com/user-attachments/assets/12c17c0a-0f0d-43da-aa32-c635b8244bfa" />
</td>
</tr>
</table>

</details>

<details><summary><b>Polymorphism means <code>"one name, many forms."</code></b> (<code>Method overloading</code>, <code>Method overriding</code>)</summary>
<br/><hr/>
The ability of a reference variable to change its behavior according to the object instance it is holding. The overridden methods behave differently based on the actual object being referenced. <i>Polymorphism allows you to define one interface and have multiple implementations.</i>

There are two types of Polymorphism in Java:
 * **Compile-time polymorphism → Method overloading (decided at compile time).**
 * **Runtime polymorphism → Method overriding (decided at runtime).**

<table>
  <tr>
    <th>Compile-time Polymorphism (Static binding)<br/><code>Method overloading</code></th>
    <th>Runtime Polymorphism (Dynamic binding)<br/><code>Method overriding</code></th>
  </tr>
<tr>
<td><pre lang="java">
 * Same class, same method name, different parameters (type/count/order)
 * Resolved at compile time (Static binding)
 * Return type can be different but alone cannot differentiate overloading
 * Access modifier can be anything — no restriction
 * null → compiler picks most specific type; if tie → compile error
 * @Override annotation not applicable
 * Can be done in same class or child class (child overloading parent method)
 * final, static, private methods all can be overloaded ✅
</pre></td>
<td><pre lang="java">
 * Parent → Child, same method name + same parameters + same return type
 * Resolved at runtime based on object type (Dynamic binding)
 * Animal ref = new Dog() → ref.instanceSound() calls Dog's method
 * @Override annotation recommended — catches mistakes at compile time
 * Return type can be covariant (child can narrow return type — Animal → Dog) ✅
 * Access modifier can only be widened, never narrowed
      private → default → protected → public
              (widening direction →)
 * private methods cannot be overridden — they are invisible to child class
 * final methods cannot be overridden ❌
 * Static Hiding (Parent → Child)
     static methods cannot be overridden — they get hidden instead
 * constructor cannot be overridden
 * Overriding method cannot throw broader checked exceptions than parent
    * Parent throws IOException → Child can throw IOException or narrower ✅
    * Parent throws IOException → Child throws Exception ❌
 * abstract methods must be overridden in concrete child class
</pre></td>
</tr>
<tr>
<td><pre lang="java">
/**
 * Comprehensive Polymorphism Demo
 * Covers:
 * - Static method hiding vs Instance method overriding
 * - Static method call via null object
 * - Method overloading with null (String vs Object)
 * - Ambiguous overloading (Integer vs Long)
 * - Covariant return type in overriding
 * - Access modifier rules in override/overload
 */
// ======================== PARENT CLASS ========================
class Animal {
<br/>
    // 1. STATIC METHOD — will be HIDDEN (not overridden) in child
    static void staticSound() {
        System.out.println("Animal: static sound (Animal class)");
    }
<br/>
    // 2. INSTANCE METHOD — will be OVERRIDDEN in child
    void instanceSound() {
        System.out.println("Animal: instance sound");
    }
<br/>
    // 3. OVERLOADING: null call — Object vs String
    void greet(Object o) {
        System.out.println("greet(Object) called");
    }
    void greet(String s) {
        System.out.println("greet(String) called");
    }
<br/>
    // 4. OVERLOADING: null call — Integer vs Long (AMBIGUOUS)
    void calculate(Integer i) {
        System.out.println("calculate(Integer) called");
    }
    void calculate(Long l) {
        System.out.println("calculate(Long) called");
    }
<br/>
    // 5. COVARIANT RETURN TYPE — parent returns Animal
    Animal getInstance() {
        System.out.println("Animal getInstance()");
        return new Animal();
    }
<br/>
    // 6. ACCESS MODIFIER — protected in parent (child can widen it to public)
    protected void accessDemo() {
        System.out.println("Animal: protected accessDemo()");
    }
}
</pre></td>
<td><pre lang="java">
// ======================== CHILD CLASS ========================
class Dog extends Animal {
<br/>
    // 1a. STATIC METHOD HIDING — not overriding, just hiding
    //     Resolved at COMPILE TIME based on reference type
    static void staticSound() {
        System.out.println("Dog: static sound (Dog class)");
    }
<br/>
    // 1b. INSTANCE METHOD OVERRIDING — resolved at RUNTIME based on object type
    @Override
    void instanceSound() {
        System.out.println("Dog: instance sound (overridden)");
    }
<br/>
    // 5. COVARIANT RETURN TYPE — child can return Dog (subtype of Animal)
    //    Valid override — return type is narrowed down
    @Override
    Dog getInstance() {
        System.out.println("Dog getInstance() — covariant return");
        return new Dog();
    }
<br/>
    // 6. ACCESS MODIFIER — widening protected → public is ALLOWED in override
    //    Narrowing (public → protected) is NOT allowed — compile error
    @Override
    public void accessDemo() {
        System.out.println("Dog: public accessDemo() — widened access modifier");
    }
}
</pre></td>
</tr>
<tr>
<td><pre lang="java">
// ======================== MAIN CLASS ========================
public class PolymorphismDemo {
<br/>
    public static void main(String[] args) {
        System.out.println("========== 1. Static Hiding vs Instance Overriding ==========");
        Animal ref = new Dog(); // Animal reference, Dog object
<br/>
        // Static method — resolved at COMPILE TIME → Animal's method called (HIDING)
        ref.staticSound();          // Output: Animal: static sound
        Animal.staticSound();       // Output: Animal: static sound
        Dog.staticSound();          // Output: Dog: static sound
<br/>
        // Instance method — resolved at RUNTIME → Dog's method called (OVERRIDING)
        ref.instanceSound();        // Output: Dog: instance sound
<br/>
        System.out.println("\n========== 2. Static Method Call via NULL Object ==========");
        Animal nullAnimal = null;
        // No NullPointerException — static methods belong to CLASS not object
        // Compiler replaces nullAnimal.staticSound() → Animal.staticSound()
        nullAnimal.staticSound();   // Output: Animal: static sound ✅
<br/>
        System.out.println("\n========== 3. Overloading with NULL — Object vs String ==========");
        Animal a = new Animal();
        // String is more specific than Object → compiler picks greet(String)
        a.greet(null);              // Output: greet(String) called ✅
        a.greet((Object) null);     // Output: greet(Object) called — explicit cast
<br/>
        System.out.println("\n========== 4. Overloading NULL — Integer vs Long (AMBIGUOUS) ==========");
        // a.calculate(null); ❌ COMPILE ERROR
        // Both calculate(Integer) and calculate(Long) match null
        // Neither Integer nor Long is more specific than the other
        // Fix: explicit cast
        a.calculate((Integer) null); // Output: calculate(Integer) called ✅
        a.calculate((Long) null);    // Output: calculate(Long) called ✅
        System.out.println("Note: a.calculate(null) → COMPILE ERROR (ambiguous method call)");
<br/>
        System.out.println("\n========== 5. Covariant Return Type ==========");
        // Parent reference — getInstance() returns Animal type at compile time
        Animal animalObj = ref.getInstance();   // Runs Dog's getInstance() at runtime
        // Dog reference — can directly get Dog type
        Dog dog = new Dog();
        Dog dogObj = dog.getInstance();         // Dog's covariant return ✅
<br/>
        System.out.println("\n========== 6. Access Modifier in Override ==========");
        // Dog widened accessDemo() from protected → public
        // Calling via Animal reference still works ✅
        ref.accessDemo();           // Output: Dog: public accessDemo()
<br/>
        System.out.println("\n========== Summary of Rules ==========");
        System.out.println("Static method    → HIDDEN   (compile-time, reference type decides)");
        System.out.println("Instance method  → OVERRIDDEN (runtime, object type decides)");
        System.out.println("null + static    → No NPE, resolved by compiler to class");
        System.out.println("null + overload  → Most specific type wins; ambiguous = compile error");
        System.out.println("Covariant return → Child can narrow return type (Dog extends Animal)");
        System.out.println("Access modifier  → Override can WIDEN (protected→public) ✅");
        System.out.println("                   Override can NOT NARROW (public→protected) ❌");
        System.out.println("Overload         → Access modifier can be anything, no restriction ✅");
    }
}
</pre></td>
<td><pre lang="java">
========== 1. Static Hiding vs Instance Overriding ==========
Animal: static sound (Animal class)
Animal: static sound (Animal class)
Dog: static sound (Dog class)
Dog: instance sound (overridden)

========== 2. Static Method Call via NULL Object ==========
Animal: static sound (Animal class)

========== 3. Overloading with NULL — Object vs String ==========
greet(String) called
greet(Object) called

========== 4. Overloading NULL — Integer vs Long (AMBIGUOUS) ==========
calculate(Integer) called
calculate(Long) called
Note: a.calculate(null) → COMPILE ERROR (ambiguous method call)

========== 5. Covariant Return Type ==========
Dog getInstance() — covariant return
Dog getInstance() — covariant return

========== 6. Access Modifier in Override ==========
Dog: public accessDemo() — widened access modifier

========== Summary of Rules ==========
Static method    → HIDDEN   (compile-time, reference type decides)
Instance method  → OVERRIDDEN (runtime, object type decides)
null + static    → No NPE, resolved by compiler to class
null + overload  → Most specific type wins; ambiguous = compile error
Covariant return → Child can narrow return type (Dog extends Animal)
Access modifier  → Override can WIDEN (protected→public) ✅
                   Override can NOT NARROW (public→protected) ❌
Overload         → Access modifier can be anything, no restriction ✅
</pre></td>
</tr>
</table>

<hr/>

</details>

<details><summary><b>java.lang.Object → <code>equals() and hashCode()</code> — Why Both Must Be Overridden?</b></summary>

<br/><hr/>
<table>
  <tr>
    <th>The Contract: If two objects are equal (<code>equals() returns true</code>),<br/>they must have the same hashCode.</th>
    <th>What happens if only <code>equals()</code> is overridden?</th>
  </tr>
<tr>
<td><pre lang="java">
class Student {
    String name;
    int age;
<br/>
    @Override
    public boolean equals(Object o) {
        Student s = (Student) o;
        return this.name.equals(s.name) && this.age == s.age;
    }
    // hashCode NOT overridden ❌
}
</pre>
Fix — override both:
<pre lang="java">
@Override
public int hashCode() {
    return Objects.hash(name, age); // Java 7+
}
</pre></td>
<td>
<b><code>HashMap / HashSet first use hashCode() to choose the bucket.</code></b>
<br/>Then they use <code>equals()</code> to compare objects inside that bucket.
<br/>
<b>If two objects have different <code>hashCode()</code> values</b> (default is memory address), <i>they go into different buckets.
In that case, <code>equals()</code> is never called.</i>
<pre lang="java">
Student s1 = new Student("Alice", 20);
Student s2 = new Student("Alice", 20);
<br/>
s1.equals(s2); // ✅ true — your custom equals works
<br/>
Set<Student> set = new HashSet<>();
set.add(s1);
set.contains(s2); // ❌ FALSE! Should be true but isn't
<br/>
Map&lt;Student, String&gt; map = new HashMap<>();
map.put(s1, "Engineer");
map.get(s2); // ❌ returns null! s2 can't find s1's bucket
</pre>
<ul>Easy rule to remember:
<li> hashCode() → finds the bucket (neighbourhood)
<li> equals() → finds the exact object (house)
<br/>
If the bucket is wrong, the object won’t be found.
</ul></td>
</tr>
</table>
<hr/>

</details>



<details><summary>🧠 Java Memory Management Structure Overview</summary>

<br/><hr/>

When a Java program runs, JVM divides memory into:
 * **Heap** — objects and instance variables live here; **`shared across threads`**, Managed by: `Garbage Collector`
   * Error: **OutOfMemoryError**, Size: Large, Speed: Slower
   * 📌 Stores: Objects, Instance variables, Arrays
   * Divided into Young Generation (Eden + S0 + S1) and Old Generation
    ```java
    Person objRef = new Person();
    // objRef       → Stack (reference)
    // new Person() → Heap  (object)
    ```
 * **Stack** — `method calls, local variables`; **`one per thread`**; Managed by: `JVM auto (LIFO)`
   * Error: **StackOverflowError** if too deep recursion, Size: Small, Speed: Fast
   * 📌 **Stores: Local variables, Method calls, Primitive values, Object references (not objects)**
    ```java
    public void test() {
        int x = 10;              // Stack (primitive)
        Person p = new Person(); // p → Stack (ref), new Person() → Heap
    }
    ```
 * **Method Area (Metaspace)** — shared across threads; Managed by: JVM / Full GC
   * Error: OutOfMemoryError: Metaspace, Size: Dynamic, Speed: Slower
   * 📌 **Stores: Class metadata, Static variables, Method information, Constants, Annotations**
   * Before Java 8 → PermGen (fixed size, inside JVM)
   * From Java 8+ → Metaspace (dynamic size, uses native memory)
    ```java
    public class Person {
        static int count = 0; // Metaspace (static)
        String name;          // Heap (instance variable)
    }
    ```
 * **PC Register** — tracks current instruction per thread; one per thread
    * Size: Very small, auto updated after each instruction
    * For native methods → value is undefined
 * **Native Method Stack** — for native (C/C++) method calls via JNI; one per thread
    * Error: StackOverflowError or OutOfMemoryError
    ```java
    System.arraycopy(src, 0, dest, 0, length); // internally calls C level code
    ```

Area | Stores | GC Applies?
-- | -- | --
Eden | Newly created objects | ✅ Minor GC
Survivor S0/S1 | Objects surviving Minor GC | ✅ Minor GC
Old Generation | Long lived / large objects | ✅ Major GC
Metaspace | Class metadata, static vars | ✅ Full GC
Stack | Method calls, local variables | ❌ Auto cleared
Code Cache | JIT compiled code | ❌ Managed by JIT
Native Memory | OS level resources | ❌ Manual / OS



<table>
  <tr>
    <th><code>🧠 JVM Heap Structure</code></th>
    <th><code>🎯 Object Lifecycle🔥 flow</code></th>
  </tr>
<tr>
<td><pre lang="java">
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
                        JVM MEMORY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
          new Object()
               │
               ▼
┌────────────────────────────────────── HEAP MEMORY ──────┐
│ ┌─────────────────────────────────────┐                 │
│ │         YOUNG GENERATION            │                 │
│ │                                     │                 │
│ │  ┌──────────────┐  ┌────┐  ┌────┐   │                 │
│ │  │     EDEN     │  │ S0 │  │ S1 │   │                 │
│ │  │              │  │    │  │    │   │                 │
│ │  │  new Object()│  │age │  │age │   │                 │
│ │  │  allocated   │  │ 1  │  │ 2  │   │                 │
│ │  │    here      │  │    │  │    │   │                 │
│ │  └──────┬───────┘  └─┬──┘  └─┬──┘   │                 │
│ │         │    Minor GC│       │      │                 │
│ │         │    ┌───────┘       │      │                 │
│ │         ▼    ▼               │      │                 │
│ │       Eden full?             │      │                 │
│ │       Minor GC runs  ────────┘      │                 │
│ │       survivors move S0 ↔ S1        │                 │
│ │       age counter +1 each cycle     │                 │
│ └──────────────────┬───────────────── ┘                 │
│                    │ age >= threshold (default 15)      │
│                    ▼                                    │
│ ┌───────────────────────────────────────┐               │
│ │           OLD GENERATION              │               │
│ │                                       │               │
│ │   Long lived objects promoted here    │               │
│ │   Large objects directly here         │               │
│ │                                       │               │
│ │   Major GC runs when Old Gen fills up │               │
│ └───────────────────────────────────────┘               │
└─────────────────────────────────────────────────────────┘
┌─────────────────────────────────── NON-HEAP MEMORY ─────┐
│ ┌─────────────────────────────────────────────────────┐ │
│ │                   METASPACE                         │ │
│ │   (replaced PermGen from Java 8+)                   │ │
│ │   • Class metadata      • Method info               │ │
│ │   • Static variables    • Constants                 │ │
│ │   • Class loaders       • Annotations               │ │
│ │                                                     │ │
│ │   grows dynamically — uses native memory            │ │
│ └─────────────────────────────────────────────────────┘ │
│                                                         │
│ ┌──────────────┐   ┌──────────────┐   ┌───────────────┐ │
│ │  CODE CACHE  │   │    STACK     │   │  NATIVE MEMORY│ │
│ │              │   │              │   │               │ │
│ │ JIT compiled │   │ method calls │   │ direct buffer │ │
│ │ bytecode     │   │ local vars   │   │ OS resources  │ │
│ │              │   │ stack frames │   │               │ │
│ └──────────────┘   └──────────────┘   └───────────────┘ │
└─────────────────────────────────────────────────────────┘

══════════════════════════════════════════════
Object Age — Survivor Threshold
Minor GC 1  →  Object moves Eden  → S0  (age = 1)
Minor GC 2  →  Object moves S0    → S1  (age = 2)
Minor GC 3  →  Object moves S1    → S0  (age = 3)
Minor GC 4  →  Object moves S0    → S1  (age = 4)
...
Minor GC 15 →  age = 15 → PROMOTED to Old Generation
══════════════════════════════════════════════
</pre></td>
<td><pre lang="java">
                    JVM HEAP
══════════════════════════════════════════════
        🟢 YOUNG GENERATION
        ─────────────────────────
         new Object()
               │
               ▼
        ┌─────────────┐
        │    Eden     │  ← Eden full? = NO → stays in Eden
        └─────────────┘
               │  (Eden full → Minor GC)
			   ├──→ Dead objects ─────────→ ♻ GARBAGE COLLECTED
               ▼
		┌──────────────┐
        │ Survivor S0  │ age = 1
        │ Survivor S1  │ age = 2, 3, 4 ... (S0 ↔ S1 each Minor GC)
        └──────────────┘
               │  (Age ≥ Threshold, e.g., 15)
               ▼
══════════════════════════════════════════════
        🔵 OLD GENERATION (Tenured)
──────────────────────────────────────────────
        Long-living objects promoted here
               ├──→ Dead object────────────→ ♻ GARBAGE COLLECTED
               │ (Old Gen fills → Major GC — slow, infrequent)
               ▼
        Mark → Sweep → Compact
		Still not enough memory?
               │
               ▼
  ┌─────────────────────────────────────────┐
  │           FULL GC                       │
  │  Entire Heap + Metaspace cleaned        │
  │  Triggered by JVM or System.gc()        │
  │  Most expensive — Stop The World (STW)  │
  └─────────────────────────────────────────┘
               ├──→ Dead objects  ──────────────────────→ ♻ GARBAGE COLLECTED
               │
               ▼
          Still no memory?
               │
               ▼
          💥 OutOfMemoryError: Java heap space
══════════════════════════════════════════════
Garbage Collected / Removed
</pre></td>
</tr>
</table>

GC Type | Area Cleaned | Trigger | Speed | Stop The World
-- | -- | -- | -- | --
Minor GC | Young Gen only (Eden + Survivors) | Eden space full | ✅ Fast | Brief pause
Major GC | Old Generation only | Old Gen fills up | 🐢 Slow | Longer pause
Full GC | Entire Heap + Metaspace | JVM decision / System.gc() | 🐢🐢 Slowest | Long pause
<hr/>

</details>

<details><summary>Java-5 👉 Variable Arguments (Varargs) <code>main(String[] args)</code> vs <code>main(String... args)</code></summary>

<br/><hr/>

`Varargs (...)` allow a method to accept zero or more arguments of the same type without explicitly creating an array.
<br/> **Main Purpose** 👉 To allow flexible number of parameters

 * Only ONE varargs per method allowed, and MUST be LAST parameter
    ```java
    static void printInfo(String name, int... scores) {
        System.out.println("Name: " + name);
        for (int s : scores) System.out.println("Score: " + s);
    }
    // ❌ varargs not last
    static void wrong(int... nums, String name) { }  // Compile Error
    // ❌ two varargs
    static void wrong(int... a, int... b) { }        // Compile Error
    ```
 * Varargs are internally treated as an array.<br/> `String... args  →  compiled to  →  String[] args`


<table>
  <tr>
    <th>Without Varargs — old way (overloading needed) parameter's of sametype</th>
    <th>With Varargs — clean single method</th>
  </tr>
<tr>
<td><pre lang="java">
static int add(int a, int b)           { return a + b; }
static int add(int a, int b, int c)    { return a + b + c; }  // duplicate!
static int add(int a, int b, int c, int d) { return a + b + c + d; } // more duplicate!
</pre></td>
<td><pre lang="java">
static int add(int... numbers) {        // int... → int[] internally
    int sum = 0;
    for (int n : numbers) sum += n;
    return sum;
}
</pre></td>
</tr>
</table>

> main method.
```java
// ✅ Both are valid as per JLS — officially accepted
Use  →  public static void main(String[] args)   ✅ always
                                     ─────
                               JLS recommended, Industry standard
                               IDEs auto-generate this
                               Clear and explicit

Avoid →  public static void main(String... args)  ⚠️
                                      ───
                               Valid but unconventional
                               Confusing — main takes exactly one array
                               No benefit over String[] args
```

<hr/>

</details>

----

<details><summary><b><code>Interface Methods — Java8 👉 (static, default), java9 👉 (private)</code></b><br/><ul><li>OpenJDK source, Java's own interfaces like List, Collection, Comparator, SequencedCollection use only default and static — NOT private.</ul></summary>

<table>
  <tr>
    <th><code>static</code></th>
    <th><code>default</code></th>
    <th><code>private</code></th>
  </tr>
<tr>
<td><pre lang="java">
 * Introduced in Java 8
 * Must have a body
 * Implicitly public
 * NOT inherited by implementing classes
 * Cannot be overridden (belongs to interface only)
 * Called via InterfaceName.method() only
 * Cannot use this keyword
 * Can call private static methods inside interface
 * Purpose — provide utility/helper 
      methods related to interface
</pre></td>
<td><pre lang="java">
 * Introduced in Java 8
 * Must have a body
 * Implicitly public
 * Inherited by implementing classes
 * Can be overridden by implementing classes
 * Can call private methods inside interface
 * Uses this keyword
 * Purpose — provide backward compatibility 
      without breaking old classes
</pre></td>
<td><pre lang="java">
 * Introduced in Java 9
 * Must have a body
 * Explicitly private (must write private)
 * NOT inherited by implementing classes
 * NOT accessible outside interface
 * Cannot be overridden
 * Two types — private and private static
 * private → used by default methods
 * private static → used by static methods
 * Purpose — avoid code duplication inside 
      interface (internal helper)
</pre></td>
</tr>

</table>


OpenJDK source, Java's own interfaces like List, Collection, Comparator, SequencedCollection use only default and static — NOT private.

Private methods improve code reusability inside interfaces. If two default methods need to share code, a private interface method allows them to do so without exposing that private method to implementing classes. HowToDoInJava

<table>
  <tr>
    <th><code>❌ BEFORE — Java 7 (Only Abstract Methods)</code></th>
    <th><code>✅ AFTER — Java 8 & 9 (default + static + private)<br/>Real Java Example — List.sort() added in Java 8</code></th>
  </tr>
<tr>
<td>
❌ BEFORE Java 8 — Old way (No sort() in List interface)
<pre lang="java">
public class BeforeJava8 {
    public static void main(String[] args) {
<br/>
        List&lt;String&gt; names = new ArrayList<>();
        names.add("Charlie");
        names.add("Alice");
        names.add("Bob");
<br/>
        // ❌ Old way — had to use Collections utility class separately
        Collections.sort(names);  // external utility needed
        System.out.println(names); // [Alice, Bob, Charlie]
<br/>
        // ❌ Old way — custom comparator
        Collections.sort(names, new Comparator<String>() {
            @Override
            public int compare(String a, String b) {
                return b.compareTo(a); // reverse order
            }
        });
        System.out.println(names); // [Charlie, Bob, Alice]
    }
}
</pre>
</td>
<td>
Problem:
<br/>Java team wanted to add sort() directly into the List interface in Java 8.
<br/>But millions of classes implemented List (ArrayList, LinkedList, custom lists).
<br/>Adding abstract sort() would break ALL of them!
<br/>
<ul>Why this works:
<li>ArrayList, LinkedList — already existed, zero changes needed
<li>They automatically inherit sort() default behavior
<li>Any class can override it with better implementation if needed
</ul>
✅ AFTER Java 8 — sort() added as Default Method in List
<pre lang="java">
// ─────────────────────────────────────
// ArrayList — Old class, NO changes made
// gets sort() for FREE via default method
// ─────────────────────────────────────
// ✅ New way — sort() directly on List object (Java 8 default method)
names.sort(Comparator.naturalOrder());
System.out.println("Ascending : " + names);  // [Alice, Bob, Charlie]
<br/>
names.sort(Comparator.reverseOrder());
System.out.println("Descending: " + names);  // [Charlie, Bob, Alice]
<br/>
// ─────────────────────────────────────
// Custom sort with lambda (Java 8)
// ─────────────────────────────────────
List&lt;String&gt; cities = new ArrayList&lt;&gt;();
cities.add("Mumbai");
cities.add("Delhi");
cities.add("Ahmedabad");
cities.add("Pune");
<br/>
// sort by string length
cities.sort((a, b) -&gt; a.length() - b.length());
System.out.println("By Length : " + cities);  // [Pune, Delhi, Mumbai, Ahmedabad]
</pre>
</td>
</tr>

</table>

Source Code
<table>
  <tr>
    <th><code>java.util.Comparator — Java 8 (uses default + static, no private)</code></th>
    <th><code>Collection interface</code></th>
  </tr>
<tr>
<td>
<pre lang="java">
Comparator interface
─────────────────────────────────────────
compare()          ← abstract
naturalOrder()     ← STATIC  ✅  called via Comparator.naturalOrder()
reverseOrder()     ← STATIC  ✅  called via Comparator.reverseOrder()
comparing()        ← STATIC  ✅  called via Comparator.comparing()
─────────────────────────────────────────
<br/>
public interface Comparator&lt;T&gt; { //actual source (simplified)
<br/>
    // abstract
    int compare(T o1, T o2);
<br/>
    // default
    default Comparator&lt;T&gt; reversed() {
        return Collections.reverseOrder(this);
    }
    default Comparator&lt;T&gt; thenComparing(Comparator&lt;? super T&gt; other) {
        return (c1, c2) -&gt; {
            int res = this.compare(c1, c2);
            return (res != 0) ? res : other.compare(c1, c2);
        };
    }
<br/>
    // static
    static &lt;T extends Comparable&lt;? super T&gt;&gt; Comparator&lt;T&gt; naturalOrder() {
        return (Comparator&lt;T&gt;) Comparators.NaturalOrderComparator.INSTANCE;
    }
    static &lt;T extends Comparable&lt;? super T&gt;&gt; Comparator&lt;T&gt; reverseOrder() {
        return Collections.reverseOrder();
    }
    static &lt;T, U extends Comparable&lt;? super U&gt;&gt; Comparator&lt;T&gt; comparing(
            Function&lt;? super T, ? extends U&gt; keyExtractor) {
        return (c1, c2) -&gt; keyExtractor.apply(c1)
                          .compareTo(keyExtractor.apply(c2));
    }
}
</pre>
</td>
<td>
<pre lang="java">
Collection interface
─────────────────────────────────────────
iterator()         ← abstract
removeIf()         ← DEFAULT  ✅  inherited, can override
clearInvalid()     ← DEFAULT  ✅  inherited, can override
─────────────────────────────────────────
<br/>
// @since 1.2
public interface List&lt;E&gt; extends Collection&lt;E&gt; {
	//...
    default void sort(Comparator&lt;? super E&gt; c) {
        Object[] a = this.toArray();
        Arrays.sort(a, (Comparator) c);
        ListIterator&lt;E&gt; i = this.listIterator();
        for (Object e : a) {
            i.next();
            i.set((E) e);
        }
    }
	default void replaceAll(UnaryOperator&lt;E&gt; operator) {
        Objects.requireNonNull(operator);
        final ListIterator&lt;E&gt; li = this.listIterator();
        while (li.hasNext()) {
            li.set(operator.apply(li.next()));
        }
    }
}
public interface Collection&lt;E&gt; extends Iterable&lt;E&gt; {
<br/>
}
// @since 1.5
public interface Iterable&lt;T&gt; {
    default void forEach(Consumer&lt;? super T&gt; action) {
        Objects.requireNonNull(action);
        for (T t : this) {
            action.accept(t);
        }
    }
	default Spliterator&lt;T&gt; spliterator() {
        return Spliterators.spliteratorUnknownSize(iterator(), 0);
    }
}
</pre>
</td>
</tr>

</table>

Where Private Interface Methods ARE Meant to Be Used?

Private methods improve code reusability inside interfaces. If two default methods need to share code, a private interface method allows them to do so without exposing that private method to implementing classes.  

To avoid duplication, private helper methods are used inside the interface.. Available from Java 9+.

```java
public interface Logger {

    // Default method
    default void logInfo(String msg) {
        print("INFO", msg);
    }

    // Another default method
    default void logError(String msg) {
        print("ERROR", msg);
    }

    // Static method
    static void logWarning(String msg) {
        formatAndPrint("WARNING", msg);
    }

    // Private instance method (used by default methods)
    private void print(String level, String msg) {
        System.out.println(level + ": " + msg);
    }

    // Private static method (used by static method)
    private static void formatAndPrint(String level, String msg) {
        System.out.println(level + ": " + msg);
    }
}
```
<hr/>

</details>

----

<details>
  <summary>Comparable <code>java.lang.Comparable: int compareTo(Object o1)</code> vs Comparator <code>java.util.Comparator: int compare(Object o1, Object o2)</code> to <a href="https://stackoverflow.com/a/31244596/5081877">sort collections</a></summary>
<hr/>

Feature                | Comparable                    | Comparator
:-- | :-- | :--
Package                | java.lang                     | java.util
Method                 | compareTo(T o)                | compare(T o1, T o2)
Sorting logic location | Inside the class              | Outside the class
Sorting type           | Natural/default ordering      | Custom ordering
Number of sort options | Only ONE                      | Multiple
Modification required  | Must modify the class         | No class modification
Lambda support         | No                            | Yes (Java 8+)
Example fields         | sort by id                    | sort by id/name/age

<table>
  <tr>
    <th><a href="https://docs.oracle.com/javase/7/docs/api/java/lang/Comparable.html">Comparable</a><br/> → natural sorting (inside class)</th>
    <th><a href="https://docs.oracle.com/javase/7/docs/api/java/util/Comparator.html">Comparator</a><br/> → custom sorting (outside class, multiple ways)</th>
  </tr>

<tr>
<td>
<pre lang="java">
/*
 * Comparable Interface (java.lang.Comparable)
 *
 * Method:
 *   int compareTo(T o)
 *
 * Key Points:
 * - The object compares itself with another object.
 * - The class must implement Comparable to define natural ordering.
 * - Allows only ONE sorting sequence.
 * - Sorting logic is written inside the class.
 * - Used for natural ordering (default sorting).
 *
 * Common classes that already implement Comparable:
 *   String, Integer, Double, Date, Calendar, etc.
 */
</pre>
</td>

<td>
<pre lang="java">
/*
 * Comparator Interface (java.util.Comparator)
 *
 * Method:
 *   int compare(T o1, T o2)
 *
 * Key Points:
 * - Compares TWO different objects externally.
 * - Sorting logic is written in a separate class or lambda.
 * - Allows MULTIPLE sorting sequences.
 * - Useful for customized sorting without modifying the class.
 */
</pre>
</td>
</tr>
<tr>
<td colspan="2">
<pre lang="java">
@Data
@AllArgsConstructor
@NoArgsConstructor
public class Employee implements Comparable<Employee> {

    private int id;
    private String name;
    private int age;
    private long salary;

    // Only ONE natural sorting sequence inside the class. Here we sort by id
    @Override
    public int compareTo(Employee e) {
        if (this.id > e.id) {
            return 1;
        } else if (this.id < e.id) {
            return -1;
        } else {
            return Character.toString(this.name.charAt(0))
                    .compareToIgnoreCase(Character.toString(e.name.charAt(0)));
        }
    }

    // Multiple sorting sequences using Comparator

    // Sort by Name
    public static Comparator<Employee> nameComparator = new Comparator<Employee>() {
        @Override
        public int compare(Employee e1, Employee e2) {
            return e1.getName().compareTo(e2.getName());
        }
    };

    // Sort by ID
    public static Comparator<Employee> idComparator = new Comparator<Employee>() {
        @Override
        public int compare(Employee e1, Employee e2) {
            return Integer.compare(e1.getId(), e2.getId());
        }
    };

    public static void main(String[] args) {
        Employee e1 = new Employee(5, "Yash", 22, 1000);
        Employee e2 = new Employee(8, "Tharun", 24, 25000);
        Employee e3 = new Employee(3, "Arun", 21, 15000);

        List<Employee> list = new ArrayList<>();
        list.add(e1);
        list.add(e2);
        list.add(e3);

        // Natural sorting using Comparable
        Collections.sort(list);
        System.out.println("Sort by Comparable (id): " + list);

        // Sorting by name using Comparator
        Collections.sort(list, Employee.nameComparator);
        System.out.println("Sort by Name Comparator: " + list);

        // Sorting by id using Comparator
        Collections.sort(list, Employee.idComparator);
        System.out.println("Sort by ID Comparator: " + list);
    }
}
</pre>
</td>
</tr>
<tr>
<td colspan="2">
Java 8 Lambda Example (Comparator) Example: <sup><a href="https://stackoverflow.com/a/46075163/5081877">My stackoverflow post</a></sup>
<pre lang="java">
List<Integer> list1 = Arrays.asList(5, 2, 3, 4, 1);
Collections.sort(list1); // Ascending order (natural sort)
System.out.println("Ascending Order: "+ list1 ); // [1, 2, 3, 4, 5]
<br/>
List<Integer> list2 = Arrays.asList(5, 2, 3, 4, 1);
// Descending order using lambda Comparator
Collections.sort(list2, (a, b) -> b - a);
System.out.println("Descending Order:"+ list2 ); // [5, 4, 3, 2, 1]
<br/>
public static Comparator<Employee> nameComparator =
        (e1, e2) -> e1.getName().compareTo(e2.getName());
public static Comparator<Employee> idComparator =
        (e1, e2) -> Integer.compare(e1.getId(), e2.getId());
</pre>
<code>java.util.Collections</code> is a utility class consists exclusively of static methods that operate on or return collections.
</td>
</tr>

</table>


</details>

----

#### Collection framework
Collection Framework is a combination of classes and interface, which is used to store and manipulate the data in the form of objects. 

`interface Collection<E>extends Iterable ` 

 * **Iterator is a fail-fast in nature**. i.e it throws `ConcurrentModificationException` if a collection is modified while iterating other than it’s own `remove()` method.
 * Where as **Enumeration is fail-safe in nature**. It doesn’t throw any exceptions if a collection is modified while iterating.

<details><summary><code>fail-fast</code> vs <code>fail-safe</code> Iterator</summary>

<table>
  <tr>
    <th>Fail-Fast Iterators (Not thread-safe)<br/>Works on original collection - throws ConcurrentModificationException<br>Performance: Faster (no cloning overhead)<br/>Vector is FAIL-FAST, despite being thread-safe!<br/><i>ArrayList</i></th>
    <th>Fail-Safe Iterators (Thread-safe)<br/>Works on cloned copy<br/>Performance: Slower (cloning overhead)<br><i>CopyOnWriteArrayList</i></th>
  </tr>

  <tr>
    <td>
<ul>Why Vector is Fail-Fast Despite Being Thread-Safe (Thread-Safe ≠ Fail-Safe)
<li>Vector's synchronization: Individual methods (add(), get()) are synchronized, preventing corruption
<li>Iterator is NOT synchronized: Iterator checks modCount and throws exception if collection is modified
<li>Synchronization doesn't prevent modification during iteration: It only prevents data corruption
</ul>
<hr/>
Hashtable <b>traverse using Enumeration is Fail-Safe</b>, Iterator is Fail-Fast.
<hr/>
<b>Behavior</b>: Immediately throw ConcurrentModificationException if the collection is modified while iterating (except through the iterator's own methods).
<br/>How it works: <b>Maintains a modCount (modification count) that tracks structural changes</b>. The iterator checks if this count has changed during iteration.
<br/>Examples: <code>ArrayList, HashMap, HashSet, Most collections in java.util package</code>
<br/>Use case: When you want to detect concurrent modifications early and fail immediately.
      <pre lang="java">
javaList&lt;String&gt; list = new ArrayList<>(Arrays.asList("A", "B", "C"));
Iterator&lt;String&gt; iterator = list.iterator();
<br/>
while (iterator.hasNext()) {
    String item = iterator.next();
    list.add("D"); // Throws ConcurrentModificationException
}
      </pre>
Example:
<pre lang="java">
List&lt;String&gt; list = new ArrayList<>(Arrays.asList("A", "B", "C", "D"));
// Thread 1: Iterating
Thread t1 = new Thread(() -> {
    try {
        Iterator&lt;String&gt; iterator = list.iterator();
        while (iterator.hasNext()) {
            System.out.println("Thread 1: " + iterator.next());
            Thread.sleep(100); // Simulate work
        }
    } catch (ConcurrentModificationException e) {
        System.out.println("Thread 1: ConcurrentModificationException caught!");
    } catch (InterruptedException e) {
        e.printStackTrace();
    }
});
// Thread 2: Modifying (changes modCount)
Thread t2 = new Thread(() -> {
    try {
        Thread.sleep(150);
        //list.add("E"); // Increments modCount
        list.add(4, "E"); // No-Increments modCount - even T1 leads to ConcurrentModificationException
        System.out.println("Thread 2: Added element E");
    } catch (InterruptedException e) {
        e.printStackTrace();
    }
});
t1.start();
t2.start();
/* output
Thread 1: A
Thread 1: B
Thread 2: Added element E
Thread 1: ConcurrentModificationException caught!
*/
</pre>
    </td>
    <td>
<br/>Behavior: Work on a cloned copy of the collection. No exception is thrown even if the collection is modified during iteration.
<br/>How it works: <b>Creates a snapshot/clone of the collection at the time the iterator is created</b>. Changes to the original collection don't affect the iteration.
<br/>Examples: <code>CopyOnWriteArrayList, ConcurrentHashMap, Collections in java.util.concurrent package</code>
<br/>Use case: When you need thread-safe iteration in concurrent environments.
      <pre lang="java">
javaList&lt;String&gt; list = new CopyOnWriteArrayList<>(Arrays.asList("A", "B", "C"));
Iterator&lt;String&gt; iterator = list.iterator();
<br/>
while (iterator.hasNext()) {
    String item = iterator.next();
    list.add("D"); // No exception - iterator works on snapshot
}
      </pre>
Example:
<pre lang="java">
List&lt;String&gt; list = new ArrayList<>(Arrays.asList("A", "B", "C", "D"));
// Thread 1: Iterating
Thread t1 = new Thread(() -> {
    try {
        Iterator&lt;String&gt; iterator = list.iterator();
        while (iterator.hasNext()) {
            System.out.println("Thread 1: " + iterator.next());
            Thread.sleep(100); // Simulate work
        }
    } catch (ConcurrentModificationException e) {
        System.out.println("Thread 1: ConcurrentModificationException caught!");
    } catch (InterruptedException e) {
        e.printStackTrace();
    }
});
// Thread 2: Modifying (changes modCount)
Thread t2 = new Thread(() -> {
    try {
        Thread.sleep(150);
        list.add("E"); // Increments modCount
        System.out.println("Thread 2: Added element E");
    } catch (InterruptedException e) {
        e.printStackTrace();
    }
});
t1.start();
t2.start();
/* output
Thread 1: A
Thread 1: B
Thread 2: Added element E
Thread 1: C
Thread 1: D
*/
</pre>
    </td>
  </tr>
</table>

</details>

<details open><summary><code>package java.util;</code> JDK1.2 👉<code>HashMap</code> vs JDK1.0 👉<code>Hashtable</code> vs JDK5 👉<code>ConcurrentHashMap</code> - Complete Comparison</summary>

---

ConcurrentHashMap: Maps the specified key to the specified value in this table. Neither the key nor the value can be null

<table>
  <tr>
    <th>java.util.HashMap (Java 1.2)</th>
    <th>java.util.Hashtable (Java 1.0 legacy)</th>
    <th>java.util.concurrent.ConcurrentHashMap (Java 1.5)</th>
  </tr>

  <tr>
    <td>
      <pre lang="java">
// HashMap - Allows null key and values
Map<String, String> hashMap = new HashMap<>();
hashMap.put(null, "value1");        // ✅ OK
hashMap.put("key1", null);          // ✅ OK
hashMap.put("key2", null);          // ✅ OK (multiple nulls)
System.out.println(hashMap);
// Output: {null=value1, key1=null, key2=null}
      </pre>
    </td>
    <td>
      <pre lang="java">
// Hashtable - Does NOT allow null key or values
Map<String, String> hashtable = new Hashtable<>();
hashtable.put(null, "value1");      // ❌ NullPointerException
hashtable.put("key1", null);        // ❌ NullPointerException
      </pre>
    </td>
	<td>
      <pre lang="java">
// ConcurrentHashMap - Does NOT allow null key or values
Map<String, String> concurrentMap = new ConcurrentHashMap<>();
concurrentMap.put(null, "value1");  // ❌ NullPointerException
concurrentMap.put("key1", null);    // ❌ NullPointerException
      </pre>
    </td>
  </tr>
  <tr>
  <td>
<pre lang="java">
How it works:
─────────────────────────────────────────
Step 1: key.hashCode()          → generates hash number
Step 2: hash % array.length     → finds bucket index
Step 3: store in that bucket    → LinkedList if collision
Step 4: LinkedList > 8 nodes    → converts to Red-Black Tree
─────────────────────────────────────────
Map&lt;String, Integer&gt; map = new HashMap<>();
map.put("A", 1);
map.put("B", 2);
map.put("C", 3);
<br/>
System.out.println("=== Iterator (Fail-Fast) ===");
Iterator&lt;String&gt; iterator = map.keySet().iterator();
while (iterator.hasNext()) {
    String key = iterator.next();
    System.out.println(key + " = " + map.get(key));
    
    // Modifying during iteration
    if (key.equals("A")) {
        map.put("D", 4); // Modifies modCount
    }
}
/*
=== Iterator (Fail-Fast) ===
A = 1
Exception in thread "main" java.util.ConcurrentModificationException
*/
</pre>
  </td>
  <td>
<pre lang="java">
Hashtable&lt;String, Integer&gt; table = new Hashtable&lt;String, Integer&gt;() {{
    put("A", 1);
    put("B", 2);
    put("C", 3);
}}; // java 9+ = new Hashtable<>(Map.of("A", 1, "B", 2, "C", 3));
<br/>
System.out.println("=== Iterator (Fail-Fast) ===");
try {
    Iterator&lt;String&gt; iterator = table.keySet().iterator();
    while (iterator.hasNext()) {
        String key = iterator.next();
        System.out.println(key);
        if (key.equals("A")) {
            table.put("D", 4); // Throws exception
        }
    }
} catch (ConcurrentModificationException e) {
    System.out.println("Iterator: ConcurrentModificationException!");
}
<br/>
System.out.println("\n=== Enumeration (NOT Fail-Fast) ===");
Enumeration&lt;String&gt; enumeration = table.keys();
while (enumeration.hasMoreElements()) {
    String key = enumeration.nextElement();
    System.out.println(key);
    if (key.equals("A")) {
        table.put("D", 4); // May cause unpredictable behavior
    }
}
System.out.println("Enumeration completed (no exception)");
<br/>
/* output
=== Iterator (Fail-Fast) ===
A
Iterator: ConcurrentModificationException!

=== Enumeration (NOT Fail-Fast) ===
A
D
C
B
Enumeration completed (no exception)
*/
</pre>
  </td>
  <td>
<pre lang="java">
Map&lt;String, Integer&gt; map = new ConcurrentHashMap<>();
map.put("A", 1);
map.put("B", 2);
map.put("C", 3);
<br/>
Iterator&lt;String&gt; iterator = map.keySet().iterator();
<br/>
while (iterator.hasNext()) {
    String key = iterator.next();
    System.out.println(key + " = " + map.get(key));
    
    // Modifying during iteration - NO EXCEPTION
    if (key.equals("A")) {
        map.put("D", 4);
        System.out.println("Added D=4 during iteration");
    }
}
<br/>
System.out.println("\nFinal map: " + map);
System.out.println("No exception thrown!");
/*
A = 1
Added D=4 during iteration
B = 2
C = 3
D = 4

Final map: {A=1, B=2, C=3, D=4}
No exception thrown!
*/
</pre>
  </td>
  </tr>
</table>

<hr/>
<table>
  <tr>
    <th>Performance Example</th>
    <th>Metrix output</th>
  </tr>

  <tr>
    <td>
      <pre lang="java">
public class ThreadSafetyComparison {
    /** Number of CPUS, to place bounds on some sizings */
    static final int NCPU = Runtime.getRuntime().availableProcessors();
<br/>
    private static final int THREAD_COUNT = 16; //NCPU=12
    private static final int OPERATIONS = 1000;
<br/>
    public static void main(String[] args) throws InterruptedException {
        System.out.println("THREAD_COUNT :"+THREAD_COUNT);
        System.out.println("=== HashMap (Not Thread-Safe) ===");
        testMap(new HashMap&lt;&gt;());
 <br/>
        System.out.println("\n=== Hashtable (Thread-Safe - Synchronized) ===");
        testMap(new Hashtable&lt;&gt;());
<br/>
        System.out.println("\n=== ConcurrentHashMap (Thread-Safe - Lock Striping) ===");
        testMap(new ConcurrentHashMap&lt;&gt;());
    }
    private static void testMap(Map&lt;Integer, Integer&gt; map) throws InterruptedException {
        long startTime = System.currentTimeMillis();
<br/>
        Thread[] threads = new Thread[THREAD_COUNT];
<br/>
        for (int i = 0; i < THREAD_COUNT; i++) {
            final int threadId = i;
            threads[i] = new Thread(() -> {
                for (int j = 0; j < OPERATIONS; j++) {
                    int key = threadId * OPERATIONS + j;
                    map.put(key, key);
                }
            });
            threads[i].start();
        }
<br/>
        for (Thread thread : threads) {
            thread.join();
        }
<br/>
        long endTime = System.currentTimeMillis();
<br/>
        System.out.println("Expected size: " + (THREAD_COUNT * OPERATIONS));
        System.out.println("Actual size: " + map.size());
        System.out.println("Time taken: " + (endTime - startTime) + "ms");
        System.out.println("Data consistency: " + 
            (map.size() == THREAD_COUNT * OPERATIONS ? "✅ PASS" : "❌ FAIL"));
    }
}
      </pre>
    </td>
    <td>
THREAD_COUNT :4
      <pre lang="java">
THREAD_COUNT :4
=== HashMap (Not Thread-Safe) ===
Expected size: 4000
Actual size: 3921
Time taken: 24ms
Data consistency: ❌ FAIL
=== Hashtable (Thread-Safe - Synchronized) ===
Expected size: 4000
Actual size: 4000
Time taken: 3ms
Data consistency: ✅ PASS
=== ConcurrentHashMap (Thread-Safe - Lock Striping) ===
Expected size: 4000
Actual size: 4000
Time taken: 8ms
Data consistency: ✅ PASS
      </pre>
THREAD_COUNT :12
      <pre lang="java">
THREAD_COUNT :12
=== HashMap (Not Thread-Safe) ===
Expected size: 12000
Actual size: 10623
Time taken: 31ms
Data consistency: ❌ FAIL
=== Hashtable (Thread-Safe - Synchronized) ===
Expected size: 12000
Actual size: 12000
Time taken: 15ms
Data consistency: ✅ PASS
=== ConcurrentHashMap (Thread-Safe - Lock Striping) ===
Expected size: 12000
Actual size: 12000
Time taken: 12ms
Data consistency: ✅ PASS
      </pre>
THREAD_COUNT :16
      <pre lang="java">
THREAD_COUNT :16
=== HashMap (Not Thread-Safe) ===
Expected size: 16000
Actual size: 15293
Time taken: 30ms
Data consistency: ❌ FAIL
=== Hashtable (Thread-Safe - Synchronized) ===
Expected size: 16000
Actual size: 16000
Time taken: 12ms
Data consistency: ✅ PASS
=== ConcurrentHashMap (Thread-Safe - Lock Striping) ===
Expected size: 16000
Actual size: 16000
Time taken: 22ms
Data consistency: ✅ PASS
      </pre>
    </td>
  </tr>
</table>
<hr/>

<img width="1281" height="565" alt="image" src="https://github.com/user-attachments/assets/8e9ccae6-0351-407e-9be0-66d5a6ff78d2" />

</details>



> **`ConcurrentHashMap is thread-safe`** **NOT via synchronization**, but via segment-level locking (Java 7) and CAS with bucket-level locking (Java 8+) — **allowing multiple threads to write in parallel without blocking each other.**

How it actually works
<table>
  <tr>
    <th><code>Before Java 8 — Segment Locking</code></th>
    <th><code>Java 8+ — CAS + Node Level Locking</code></th>
  </tr>
<tr>
<td><pre lang="java">
ConcurrentHashMap
├── Segment[0]  🔒  ← locks only this
├── Segment[1]  
├── Segment[2]  🔒  ← locks only this
└── Segment[15]
<br/>
Map divided into 16 segments by default
Each segment is an independent lock
16 threads can write simultaneously — one per segment
</pre></td>
<td><pre lang="java">
ConcurrentHashMap
├── Node[0]  🔒  ← locks only this bucket
├── Node[1]  
├── Node[2]  🔒  ← locks only this bucket
└── Node[n]
<br/>
Locks at individual bucket (node) level
Uses CAS (Compare-And-Swap) for lock-free reads
Even more granular than segments
</pre></td>
</tr>
</table>

<details><summary>Java 8 ConcurrentHashMap - Node Level Lock Explanation with Example</summary>
<hr/>
<table>
  <tr>
    <th><code>ConcurrentMap - MultiThread</code></th>
    <th>Output</th>
  </tr>
<tr>
<td><pre lang="java">
public class ConcurrentMapThreadDemo {
    @AllArgsConstructor
    static class Data {
        int value;
        @Override
        public String toString() {
            return "Data{value=" + value +
                    ", identityHash=" + System.identityHashCode(this) + "}";
        }
    }

    static ConcurrentHashMap<String, Data> map = new ConcurrentHashMap<>();

    // approximate bucket index (like internal spread)
    static int bucketIndex(String key, int tableSize) {
        int h = key.hashCode();
        h ^= (h >>> 16);   // spread hash
        return (tableSize - 1) & h;
    }
    static void putKey(String key, int value) {
        Data data = new Data(value);
        if ( map.containsKey(key) ) {
            System.err.println(Thread.currentThread().getName() +
                    " GET key=" + key + " val=" + map.get(key)
            );
        }
        map.put(key, data);

        int bucket = bucketIndex(key, 16); // default table approx
        System.out.println(
                Thread.currentThread().getName() +
                " PUT key=" + key + " val=" + value +
                " hash=" + key.hashCode() + " bucket=" + bucket +
                " identityHash=" + System.identityHashCode(data)
        );
    }

    public static void main(String[] args) throws Exception {
        System.out.println("Initial inserting 4 keys\n");
        for (int i = 1; i <= 4; i++) {
            putKey("T1_Key_" + i, i);
        }

        Thread t1 = new Thread(() -> {
            for (int i = 1; i <= 6; i++) {
                //Thread.sleep(3500);
                putKey("T1_Key_" + i, (i * 10));
            }
        }, "Thread-1");

        Thread t2 = new Thread(() -> {
            //for (int i = 6; i >= 1; i--) {
            for (int i = 1; i <= 6; i++) {
                putKey("T1_Key_" + i, (i * 100));
            }
        }, "Thread-2");

        t1.start();    t2.start();
        t1.join();     t2.join();

        System.out.println("\nFinal Map Size = " + map.size());
    }
}
</pre></td>
<td><pre lang="java">
Initial inserting 4 keys

main PUT key=T1_Key_1 val=1 hash=-597618225 bucket=14 identityHash=1288141870
main PUT key=T1_Key_2 val=2 hash=-597618224 bucket=1 identityHash=2054881392
main PUT key=T1_Key_3 val=3 hash=-597618223 bucket=0 identityHash=966808741
main PUT key=T1_Key_4 val=4 hash=-597618222 bucket=3 identityHash=1908153060
Thread-1 GET key=T1_Key_1 val=Data{value=1, identityHash=1288141870}
Thread-2 GET key=T1_Key_1 val=Data{value=1, identityHash=1288141870}
Thread-1 PUT key=T1_Key_1 val=10 hash=-597618225 bucket=14 identityHash=1032642556
Thread-2 PUT key=T1_Key_1 val=100 hash=-597618225 bucket=14 identityHash=1195851372
Thread-1 GET key=T1_Key_2 val=Data{value=2, identityHash=2054881392}
Thread-1 PUT key=T1_Key_2 val=20 hash=-597618224 bucket=1 identityHash=860567101
Thread-2 GET key=T1_Key_2 val=Data{value=20, identityHash=860567101}
Thread-1 GET key=T1_Key_3 val=Data{value=3, identityHash=966808741}
Thread-2 PUT key=T1_Key_2 val=200 hash=-597618224 bucket=1 identityHash=1233176820
Thread-1 PUT key=T1_Key_3 val=30 hash=-597618223 bucket=0 identityHash=930395276
Thread-2 GET key=T1_Key_3 val=Data{value=30, identityHash=930395276}
Thread-1 GET key=T1_Key_4 val=Data{value=4, identityHash=1908153060}
Thread-2 PUT key=T1_Key_3 val=300 hash=-597618223 bucket=0 identityHash=1304384796
Thread-2 GET key=T1_Key_4 val=Data{value=40, identityHash=1920351238}
Thread-1 PUT key=T1_Key_4 val=40 hash=-597618222 bucket=3 identityHash=1920351238
Thread-2 PUT key=T1_Key_4 val=400 hash=-597618222 bucket=3 identityHash=146653903
Thread-2 GET key=T1_Key_5 val=Data{value=50, identityHash=702447243}
Thread-1 PUT key=T1_Key_5 val=50 hash=-597618221 bucket=2 identityHash=702447243
Thread-2 PUT key=T1_Key_5 val=500 hash=-597618221 bucket=2 identityHash=1987525098
Thread-1 PUT key=T1_Key_6 val=60 hash=-597618220 bucket=5 identityHash=1129205587
Thread-2 GET key=T1_Key_6 val=Data{value=60, identityHash=1129205587}
Thread-2 PUT key=T1_Key_6 val=600 hash=-597618220 bucket=5 identityHash=964659384

Final Map Size = 6
</pre>
<details>,source>Java8 Source Code</summary>
<pre lang="java">
public V put(K key, V value) {
    return putVal(key, value, false);
}
public V putIfAbsent(K key, V value) {
    return putVal(key, value, true);
}
/** Implementation for put and putIfAbsent */
final V putVal(K key, V value, boolean onlyIfAbsent) {
    if (key == null || value == null) throw new NullPointerException();
    int hash = spread(key.hashCode());
    int binCount = 0;
    for (Node<K,V>[] tab = table;;) {
        Node<K,V> f; int n, i, fh; K fk; V fv;
        if (tab == null || (n = tab.length) == 0)
            tab = initTable();
        else if ((f = tabAt(tab, i = (n - 1) & hash)) == null) {
            if (casTabAt(tab, i, null, new Node<K,V>(hash, key, value)))
                break;                   // no lock when adding to empty bin
        }
        else if ((fh = f.hash) == MOVED)
            tab = helpTransfer(tab, f);
        else if (onlyIfAbsent // check first node without acquiring lock
                 && fh == hash
                 && ((fk = f.key) == key || (fk != null && key.equals(fk)))
                 && (fv = f.val) != null)
            return fv;
        else {
            V oldVal = null;
            synchronized (f) {
                if (tabAt(tab, i) == f) {
                    if (fh >= 0) {
                        binCount = 1;
                        for (Node<K,V> e = f;; ++binCount) {
                            K ek;
                            if (e.hash == hash &&
                                ((ek = e.key) == key || (ek != null && key.equals(ek)))) {
                                oldVal = e.val;
                                if (!onlyIfAbsent)
                                    e.val = value;
                                break;
                            }
                            Node<K,V> pred = e;
                            if ((e = e.next) == null) {
                                pred.next = new Node<K,V>(hash, key, value);
                                break;
                            }
                        }
                    }
                    else if (f instanceof TreeBin) {
                        //...
                    }
                    else if (f instanceof ReservationNode)
                        throw new IllegalStateException("Recursive update");
                }
            }
            if (binCount != 0) {
                //...
                break;
            }
        }
    }
    addCount(1L, binCount);
    return null;
}
</pre>
</details>
</td>
</tr>
<tr>
<td colspan="2">
<p>ConcurrentHashMap operations are thread-safe individually, but containsKey() + put() is not atomic, so another thread may update the key between those calls, causing the behavior you observed.</p>
Race condition between <code>containsKey() and put()</code>
<pre lang="java">
Even if you use:
if(map.containsKey(key)) {
    map.get(key);
}
map.put(key,value);

another thread may insert between them:

T1 containsKey(K) → false
T2 put(K)
T1 put(K)

So T1 never sees T2's value. This is called a race condition.
</pre>
ConcurrentHashMap locking works like this: (node-level locking)
<pre lang="java">
Empty bucket → CAS insert
Non-empty bucket → synchronized(head node)

Threads can still update different buckets concurrently.
ConcurrentHashMap

table[]
   │                    Thread behavior:
   ├── bucket0 → Node     Thread1 → bucket2 🔒
   ├── bucket1 → Node     Thread2 → bucket7 🔒
   ├── bucket2 → Node     Thread3 → bucket11 🔒
   └── bucketN        
</pre>
For such cases atomic methods like <code>putIfAbsent() or compute()</code> should be used.

</td>
</tr>
</table>

</details>


| | synchronized HashMap| ConcurrentHashMap |
-- | -- | --
Lock scope | Entire map 🔒 | One bucket/segment
Concurrent writers | ❌1 at a time | ✅ Many simultaneously
How | synchronized keyword | CAS + node locks
Performance | Slow under contention | High throughput

> **ConcurrentHashMap does not allow null keys or values** to avoid ambiguity during concurrent access because **`get() returning null`** cannot distinguish between **"key not present"** and **"value is null"**.

**Main Reason: Avoid Ambiguity During Concurrent Access**

<table>
  <tr>
    <th><code>HashMap (single-threaded)</code></th>
    <th><code>ConcurrentHashMap (multi-threaded)</code><br/>→ No null (to avoid ambiguity)</th>
  </tr>
<tr>
<td><pre lang="java">
// null key maps to bucket[0]
map.put(null, "hello"); // ✅ works
map.put("k",  null);    // ✅ works
<br/>
// Safe in single thread:
if (map.containsKey("k")) {
  V v = map.get("k"); // safe
  // you control timing
}
</pre></td>
<td><pre lang="java">
map.put(null, "val"); // ❌ NullPointerException
map.put("k",  null); // ❌ NullPointerException
<br/>
// WHY? Race between check + get:
if (map.containsKey("k")) { // Thread A checks → true
  // Thread B removes "k" HERE!
  V v = map.get("k"); // Thread A gets → null 💥
<br/>
Cannot determine null because:
1. key was removed?     → null
2. key exists but value was null?      → null
   IMPOSSIBLE to distinguish safely!
}
// containsKey + get is NOT atomic
// Another thread can act in between
</pre></td>
</tr>
</table>

<details><summary>HashMap vs ConcurrentHashMap: Java 7 and Java 8+ Internal Comparison</summary>

<table> <tr>
<th>
<code>HashMap (Single-threaded)</code><br>
<a href="https://github.com/openjdk-mirror/jdk7u-jdk/blob/master/src/share/classes/java/util/HashMap.java">Java 7 Source</a><br/>
<a href="https://github.com/openjdk/jdk/blob/0aa52d633a72a240a22c55fb14d9e9744d2cd675/src/java.base/share/classes/java/util/HashMap.java">Java 8</a>
</th>

<th>
<code>ConcurrentHashMap (Multi-threaded - Before Java 8)</code><br>
<a href="https://github.com/openjdk-mirror/jdk7u-jdk/blob/master/src/share/classes/java/util/concurrent/ConcurrentHashMap.java">Java 7 Source</a>
</th>

<th>
<code>ConcurrentHashMap (Java 8+)</code><br>
<a href="https://github.com/openjdk/jdk/blob/0aa52d633a72a240a22c55fb14d9e9744d2cd675/src/java.base/share/classes/java/util/concurrent/ConcurrentHashMap.java#L1405-L1409">Java 8+ Source</a>
</th>
</tr>

<!-- HASH SPREADING --> 
<tr> <td><b>🔢 Hash Spreading</b></td> <td><b>🔢 Hash Spreading</b></td> <td><b>🔢 Hash Spreading</b></td> </tr>
 <tr> <td> <pre lang="java">
/** * Java 7 HashMap hash spreading */
static int hash(int h) {
    h ^= (h >>> 20) ^ (h >>> 12);
    return h ^ (h >>> 7) ^ (h >>> 4);
}

/** * Java 8 HashMap hash spreading */
static final int hash(Object key) {
    int h;
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
}
 </pre>

Used before bucket index calculation.

</td> <td> <pre lang="java">
/** * Spread hash across segments */
private static int hash(int h) {
    // Spread bits to regularize both segment and index locations,
    // using variant of single-word Wang/Jenkins hash.
    h += (h <<  15) ^ 0xffffcd7d;
    h ^= (h >>> 10);
    h += (h <<   3);
    h ^= (h >>>  6);
    h += (h <<   2) + (h << 14);
    return h ^ (h >>> 16);
}</pre>
Helps distribute keys across segments.
</td> <td> <pre lang="java">
/** * Fast hash spreading */
static final int spread(int h) {
    return (h ^ (h >>> 16)) & HASH_BITS;
}</pre>
Reduces collisions and improves performance.
</td> </tr> 
<!-- BUCKET INDEX --> <tr> <td><b>📍 Bucket Index Calculation</b></td> <td><b>📍 Bucket Index Calculation</b></td> <td><b>📍 Bucket Index Calculation</b></td> </tr>
 <tr> <td> <pre lang="java">// Java 7
int index = (tab.length - 1) & hash;
// table = new Entry[DEFAULT_INITIAL_CAPACITY];
// Java 8
int index = (n - 1) & root.hash; // Node<K,V>[] tab, TreeNode<K,V> root
</pre>
Requires table size to be power of two.
</td> <td> <pre lang="java">
int index = (seg.table.length - 1) & hash;
//
static int indexFor(int h, int length) {
    return h & (length-1);
}
</pre>
Computed inside each Segment.
</td> <td> <pre lang="java">
int index = (n - 1) & hash;
</pre>
Used for fast bit masking.
</td> </tr>
 <!-- COLLISION HANDLING --> 
 <tr> <td><b>🌳 Collision Handling</b></td> <td><b>🌳 Collision Handling</b></td> <td><b>🌳 Collision Handling</b></td> </tr> 
 <tr> <td>
Java 7
<pre lang="java"> Entry -> Entry -> Entry </pre>
Java 8+
<pre lang="java"> Entry -> TreeNode </pre>
Uses Red-Black Tree when bucket grows.

</td> <td> <pre lang="java"> HashEntry ↓ HashEntry ↓ HashEntry </pre>

Only linked list.

No tree structure.

</td> <td> <pre lang="java"> Node -> Node -> Node </pre>

If bucket ≥ 8

<pre lang="java"> TreeNode (Red-Black Tree) </pre>

Improves worst-case lookup.

</td> </tr> <!-- TREE THRESHOLD --> <tr> <td><b>🌳 Treeify Threshold<br/>(Treeification was introduced in Java8)</b></td> <td><b>🌳 Treeify Threshold</b></td> <td><b>🌳 Treeify Threshold</b><br/>(Treeification was introduced in Java8)</td> </tr>
<tr> <td> <pre lang="java">
// Java 7 does NOT support treeification at all.
// Buckets are always linked lists, so there is no TREEIFY_THRESHOLD.
//
// Java8
static final int TREEIFY_THRESHOLD = 8;
if bucket size >= 8
    convert linked list → red-black tree
static final int UNTREEIFY_THRESHOLD = 6; 
When resizing/shrinking:
if bucket size <= 6
    convert tree → linked list
static final int MIN_TREEIFY_CAPACITY = 64;
Important rule: 
More buckets reduces collisions better than building trees
if table size < 64
    DO NOT treeify
    instead resize table
<br/>
bucket
A → B → C → D → E → F → G → H
          (8 nodes)
<br/>
table size ≥ 64
↓
convert to
<br/>
        D
      /   \
     B     F
    / \   / \
   A  C  E   G
                \
                 H
</pre> </td>
<td>
<pre lang="java">
❌ Not supported
// Java 7 does NOT support treeification at all.
// Buckets are always linked lists, so there is no TREEIFY_THRESHOLD.
</pre></td> <td> <pre lang="java">
static final int TREEIFY_THRESHOLD = 8;
static final int UNTREEIFY_THRESHOLD = 6;
static final int MIN_TREEIFY_CAPACITY = 64;
</pre>
Same values as HashMap.

</td> </tr> <!-- RESIZE TRIGGER --> <tr> <td><b>📈 Resize Trigger</b></td> <td><b>📈 Resize Trigger</b></td> <td><b>📈 Resize Trigger</b></td> </tr> <tr> <td> <pre lang="java"> if (size > threshold) resize(); </pre>

Threshold:

<pre lang="java">
// java 7 Treeify Threshold
threshold = (int)(capacity * loadFactor); </pre>

Default

<pre lang="java"> capacity = 16 loadFactor = 0.75 </pre> </td> <td>

Resize occurs per Segment.

<pre lang="java"> Segment.rehash() </pre>

Only the locked segment grows.

</td> <td>

Resize controlled by:

<pre lang="java"> sizeCtl </pre>

Determines when to resize.

</td> </tr> <!-- RESIZE BEHAVIOR --> <tr> <td><b>⚠️ Resize Behavior</b></td> <td><b>⚠️ Resize Behavior</b></td> <td><b>⚠️ Resize Behavior</b></td> </tr> <tr> <td> <pre lang="java"> 1 create new table
 2 rehash all entries
 3 move nodes </pre>

⚠️ Java 7 issue:

Concurrent resize may create cyclic linked list.

</td> <td> <pre lang="java"> Segment locked
 Segment resized
 Entries moved </pre>

Other segments unaffected.

</td> <td>

Uses cooperative resizing.

Multiple threads move entries.

Internal structures:

<pre lang="java"> ForwardingNode
 nextTable
 transferIndex </pre> </td> </tr> <!-- SIZE TRACKING --> <tr> <td><b>📊 Size Tracking</b></td> <td><b>📊 Size Tracking</b></td> <td><b>📊 Size Tracking</b></td> </tr> <tr> <td> <pre lang="java"> transient int size; </pre>

Simple counter.

Not thread safe.

</td> <td>

Each segment tracks count.

<pre lang="java"> Segment.count </pre>

Total size = sum of segments.

</td> <td>

Striped counters.

<pre lang="java"> baseCount CounterCell[] </pre>

Reduces contention.

</td> </tr> <!-- ITERATOR --> <tr> <td><b>🔁 Iterator Behavior</b></td> <td><b>🔁 Iterator Behavior</b></td> <td><b>🔁 Iterator Behavior</b></td> </tr> <tr> <td>

Fail-Fast iterator.

<pre lang="java"> modCount </pre>

Modification during iteration throws:

<pre lang="java"> ConcurrentModificationException </pre> </td> <td>

Weakly consistent iterator.

No exception.

May reflect partial updates.

</td> <td>

Weakly consistent iterator.

Allows concurrent modifications.

</td> </tr> <!-- NODE TYPES --> <tr> <td><b>🧩 Node Types</b></td> <td><b>🧩 Node Types</b></td> <td><b>🧩 Node Types</b></td> </tr> 
<tr> <td> <pre lang="java"> Entry TreeNode (Java 8+) </pre> </td> <td> <pre lang="java"> HashEntry </pre> </td> <td> <pre lang="java">Node           // regular node
TreeNode       // red-black tree node
TreeBin        // tree container
ForwardingNode // during resize
ReservationNode // computeIfAbsent</pre>

Used for trees and resizing.

</td> </tr> <!-- COMPUTE APIs --> <tr> <td><b>⚙️ Compute APIs</b></td> <td><b>⚙️ Compute APIs</b></td> <td><b>⚙️ Compute APIs</b></td> </tr> 
<tr> <td> <pre lang="java">
compute()
computeIfAbsent()
computeIfPresent()
merge() </pre>

Not thread safe.

</td> <td>

Supported but rely on segment locking.

</td> <td>

Atomic operations.

<pre lang="java">
compute()
computeIfAbsent()
merge() </pre>
Executed with bucket synchronization.
</td> </tr>

<!-- STORAGE STRUCTURE -->

<tr>
<td><b>🗂️ Storage Structure</b></td>
<td><b>🗂️ Storage Structure</b></td>
<td><b>🗂️ Storage Structure</b></td>
</tr>

<tr>

<td>
<pre lang="java">
// Single flat bucket array
transient Entry&lt;K,V&gt;[] table;
static class Entry&lt;K,V&gt; implements Map.Entry&lt;K,V&gt; {
    final K key;
    V value;              // not volatile
    Entry&lt;K,V&gt; next;
    final int hash;
    Entry(int h, K k, V v, Entry&lt;K,V&gt; n) {
        key = k;
        value = v;
        next = n;
        hash = h;
    }
}
</pre>
</td>

<td>
<pre lang="java">
// Array of Segments (default 16)
final Segment&lt;K,V&gt;[] segments;
static class Segment&lt;K,V&gt; extends ReentrantLock
              implements Serializable {
    transient volatile HashEntry&lt;K,V&gt;[] table;
    transient int threshold;
    final float loadFactor;
    Segment(float lf, int threshold,
            HashEntry&lt;K,V&gt;[] tab) {
        this.loadFactor = lf;
        this.threshold = threshold;
        this.table = tab;
    }
}
static final class HashEntry&lt;K,V&gt; {
    final int hash;
    final K key;
    volatile V value;     // visibility across threads
    volatile HashEntry&lt;K,V&gt; next;
}
</pre>
</td>

<td>
<pre lang="java">
// Flat Node array (similar to HashMap)
// but supports CAS + volatile
transient volatile Node&lt;K,V&gt;[] table;
private transient volatile Node&lt;K,V&gt;[] nextTable;
static class Node&lt;K,V&gt;
implements Map.Entry&lt;K,V&gt; {
    final int hash;
    final K key;
    volatile V val;
    volatile Node&lt;K,V&gt; next;
}
// Segment kept only for serialization compatibility
static class Segment&lt;K,V&gt; extends ReentrantLock
            implements Serializable {
    final float loadFactor;
    Segment(float lf) {
        this.loadFactor = lf;
    }
}
</pre>
</td>

</tr>

<!-- PUT FLOW -->

<tr>
<td><b>➕ put("apple", 1) Flow</b></td>
<td><b>➕ put("apple", 1) Flow</b></td>
<td><b>➕ put("apple", 1) Flow</b></td>
</tr>

<tr>

<td>
<pre lang="java">
// Step 1: hash the key
int hash = hash("apple");
// Step 2: find bucket index
int i = indexFor(hash, table.length);
// Step 3: walk linked list
for (Entry e = table[i];
     e != null; e = e.next) {
    if (e.hash == hash && e.key.equals("apple")) {
        e.value = 1; // overwrite
        return;
    }
}
// Step 4: insert new entry
// ⚠️ NO LOCK (not thread-safe)
table[i] = new Entry(hash, "apple", 1, table[i]);
</pre>
</td>

<td>
<pre lang="java">
// Step 1: compute hash
int hash = hash("apple");
// Step 2: find segment
Segment&lt;K,V&gt; seg = segmentFor(hash);
// Step 3: lock that segment only
seg.lock();

try {
    int i = indexFor(hash, seg.table.length);
    HashEntry e = seg.table[i];
    while (e != null) {
        if (e.hash == hash && e.key.equals("apple")) {
            e.value = 1;
            return;
        }
        e = e.next;
    }
    seg.table[i] =
        new HashEntry(
            hash,"apple",1,
            seg.table[i]);
} finally {
    seg.unlock();
}
</pre>
</td>

<td>
<pre lang="java">
// Step 1: spread hash
int hash = spread("apple".hashCode());
// Step 2: find bucket
int i = (n - 1) & hash;
// Step 3: read head node
Node&lt;K,V&gt; f = tabAt(table, i);
if (f == null) {
    // CAS insertion
    casTabAt(table, i, null,
        new Node(hash,"apple",1,null));
} else {
    // lock only head node
    synchronized (f) {
        if (tabAt(table, i) == f) {
            Node e = f;
            while (e.next != null) {
                if (e.hash == hash
                    && e.key.equals("apple")) {
                    e.val = 1;
                    return;
                }
                e = e.next;
            }
            e.next =
            new Node(hash,"apple",1,null);
        }
    }
    // Convert to Tree if bucket >= 8
    treeifyBin(table, i);
}
</pre>
</td>

</tr>

<!-- LOCKING -->

<tr>
<td>
<b>🔒 Locking</b><br>
None — Not thread safe
</td>

<td>
<b>🔒 Locking</b><br>
ReentrantLock per Segment<br>
Maximum ≈ 16 concurrent writers
</td>

<td>
<b>🔒 Locking</b><br>
CAS (empty bucket)<br>
synchronized on head node
</td>
</tr>

<!-- NULL SUPPORT -->

<tr>
<td>
<b>null key/value</b><br>
✅ Allowed
</td>

<td>
<b>null key/value</b><br>
❌ Not allowed
</td>

<td>
<b>null key/value</b><br>
❌ Not allowed
</td>
</tr>

<tr>

<!-- HashMap -->
<td>
<pre lang="java">
// HashMap internal Entry structure (Java 7)
static class Entry&lt;K,V&gt; implements Map.Entry&lt;K,V&gt; {
    final K key;
    V value;
    Entry&lt;K,V&gt; next;
    final int hash;
    // Creates a new entry
    Entry(int h, K k, V v, Entry&lt;K,V&gt; n) {
        key = k;
        value = v;
        next = n;
        hash = h;
    }
}
// Entry set view
private final class EntrySet
        extends AbstractSet&lt;Map.Entry&lt;K,V&gt;&gt; { }
</pre>

<b>Example</b>

<pre lang="java">
HashMap&lt;String,Integer&gt; map = new HashMap<>();
map.put("Apple", 10);
map.put("Banana", 20);
map.put(null, 30);   // HashMap allows null key
System.out.println(map.get("Apple"));
</pre>

</td>

<!-- ConcurrentHashMap before Java8 -->
<td>

<pre lang="java">
// The segments, each of which is a specialized hash table.
final Segment&lt;K,V&gt;[] segments;
//Segment uses locking mechanism (extends ReentrantLock)
static class Segment&lt;K,V&gt;
        extends ReentrantLock implements Serializable {
    private static final long serialVersionUID =
        2249069246763182397L;
    transient volatile HashEntry&lt;K,V&gt;[] table;
    transient int threshold;
    final float loadFactor;
    Segment(float lf, int threshold,
            HashEntry&lt;K,V&gt;[] tab) {
        this.loadFactor = lf;
        this.threshold = threshold;
        this.table = tab;
    }
}
final class EntrySet
        extends AbstractSet&lt;Map.Entry&lt;K,V&gt;&gt; { }
</pre>

<b>Example</b>

<pre lang="java">
ConcurrentHashMap&lt;String,Integer&gt; map = new ConcurrentHashMap<>();
map.put("Apple", 10);
map.put("Banana", 20);
// map.put(null,30); ❌ throws NullPointerException
// map.put(10,null); ❌ throws NullPointerException
</pre>

</td>

<!-- ConcurrentHashMap Java8 -->
<td>

<pre lang="java">
// Segment class retained only for serialization compatibility
static class Segment&lt;K,V&gt;
        extends ReentrantLock implements Serializable {
    private static final long serialVersionUID =
        2249069246763182397L;
    final float loadFactor;
    Segment(float lf) {
        this.loadFactor = lf;
    }
}
</pre>

<pre lang="java">
/* -------- Node structure -------- */
// Key-value entry (Java 8+)
static class Node&lt;K,V&gt; implements Map.Entry&lt;K,V&gt; {
    final int hash;
    final K key;
    volatile V val;
    volatile Node&lt;K,V&gt; next;
}
// Main table storing nodes
transient volatile Node&lt;K,V&gt;[] table;
// Used during resizing
private transient volatile Node&lt;K,V&gt;[] nextTable;
</pre>

<b>Example</b>

<pre lang="java">
ConcurrentHashMap&lt;String,Integer&gt; map = new ConcurrentHashMap<>();
map.put("Apple", 10);
map.put("Banana", 20);
// map.put(null,10); ❌ Not allowed
// map.put("Orange", null); ❌ Not allowed
</pre>

</td>

</tr>
</table>

</details>

<details><summary><code>TreeSet/TreeMap</code> & <code>HashSet/HashMap</code> — Data Structure & Null Values</summary>
<br/><hr/>
<table>
  <tr>
    <th><code>HashSet / HashMap</code></th>
    <th><code>TreeSet/TreeMap</code></th>
  </tr>
<tr>
<td>
Internal Data Structure — Array + LinkedList + Red-Black Tree
<pre lang="java">
HashMap  = Hash + Map  → key-value  + null key ✅
HashSet  = Hash + Set  → only keys  + null ✅
<br/>
How it works:
─────────────────────────────────────────
Step 1: key.hashCode()          → generates hash number
Step 2: hash % array.length     → finds bucket index
Step 3: store in that bucket    → LinkedList if collision
Step 4: LinkedList > 8 nodes    → converts to Red-Black Tree
─────────────────────────────────────────
Why HashMap allows null key?
<br/>
// HashMap handles null key specially:
static final int hash(Object key) {
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
}
// null key always goes to bucket index 0 — special hardcoded handling
</pre></td>
<td>
Internal Data Structure — Red-Black Tree (always)
<pre lang="java">
TreeMap  = Tree + Map  → key-value  + NO null key ❌
TreeSet  = Tree + Set  → only keys  + NO null ❌
<br/>
How it works:
─────────────────────────────────────────
Step 1: compare(newKey, rootKey)   → left if smaller, right if bigger
Step 2: insert and auto-balance    → Red-Black Tree rules
Step 3: always maintains sorted order
─────────────────────────────────────────
Why TreeMap/TreeSet doesn't allow null key?
<br/>
// TreeMap internally does this for every insert:
key.compareTo(anotherKey)
<br/>
// if key is null:
null.compareTo("Alice")  // ❌ NullPointerException!
// null has no compareTo method — cannot be compared — cannot be placed in tree
</pre></td>
</tr>
</table>

> Complete Summary Table

| Feature | `HashMap` | `HashSet` | `TreeMap` | `TreeSet` |
|---|---|---|---|---|
| Internal Structure | Array + LinkedList + RBTree | Array + LinkedList + RBTree | Red-Black Tree | Red-Black Tree |
| Null Key | ✅ One allowed | — | ❌ NPE | — |
| Null Value | ✅ Many allowed | ✅ One allowed | ✅ allowed | ❌ NPE |
| Ordering | ❌ No order | ❌ No order | ✅ Sorted by key | ✅ Sorted |
| Duplicates | ❌ No dup keys | ❌ No dups | ❌ No dup keys | ❌ No dups |
| Performance | O(1) avg | O(1) avg | O(log n) | O(log n) |
| Thread Safe | ❌ No | ❌ No | ❌ No | ❌ No |
| Based On | HashMap | — | NavigableMap | TreeMap |
<hr/>

</details>

<details><summary><b>ArrayList Default to empty-array, The default capacity of 10 is NOT allocated immediately. <ul>It's allocated lazily on the first add() operation. <li>ArrayList grows by approximately 50% (1.5x) of current capacity, not when it reaches size 10.<li><code>Capacity: 15 → 22 (15 + 15/2 = 22, rounded down from 22.5)</code><li><code>System.arraycopy(original, 0, copy, 0, Math.min(original.length, newLength));</code></ul></b></summary>

```java
public abstract class AbstractList<E> extends AbstractCollection<E> implements List<E> {
    //The number of times this list has been <i>structurally modified</i>.
    protected transient int modCount = 0;
}
public class Vector<E> extends AbstractList<E>
    implements List<E>, RandomAccess, Cloneable, java.io.Serializable {
    public Vector() {
        this(10);
    }
    public synchronized void addElement(E obj) {
        modCount++;
        ensureCapacityHelper(elementCount + 1);
        elementData[elementCount++] = obj;
    }
}
public class ArrayList<E> extends AbstractList<E>
    implements List<E>, RandomAccess, Cloneable, java.io.Serializable {
    private static final int DEFAULT_CAPACITY = 10;
    public ArrayList() {
        this.elementData = DEFAULTCAPACITY_EMPTY_ELEMENTDATA;
    }
    // The size of the ArrayList (the number of elements it contains).
    private int size;
    private Object[] grow() {
        return grow(size + 1);
    }
    private Object[] grow(int minCapacity) {
        int oldCapacity = elementData.length;
        if (oldCapacity > 0 || elementData != DEFAULTCAPACITY_EMPTY_ELEMENTDATA) {
            int newCapacity = ArraysSupport.newLength(oldCapacity,
                    minCapacity - oldCapacity, /* minimum growth */
                    oldCapacity >> 1           /* preferred growth */);
            return elementData = Arrays.copyOf(elementData, newCapacity);
        } else {
            return elementData = new Object[Math.max(DEFAULT_CAPACITY, minCapacity)];
        }
    }
    private void add(E e, Object[] elementData, int s) {
        if (s == elementData.length)
            elementData = grow();
        elementData[s] = e;
        size = s + 1;
    }
    public boolean add(E e) {
        modCount++;
        add(e, elementData, size);
        return true;
    }
    public void add(int index, E element) {
        rangeCheckForAdd(index);
        modCount++;
        // ...
    }
}
```

</details>


----

> Garbage Collection (GC)

Primary Purpose: Automatic memory management - the GC identifies and removes objects that are no longer reachable/referenced, freeing up memory for new objects.

<details><summary>class System (sourece)</summary>

```java
public final class System {
    /** Don't let anyone instantiate this class */
    private System() {
    }

    public final static PrintStream out = null;
    public final static PrintStream err = null;

    private static volatile Console cons = null;
     // @since   1.6
     public static Console console() {
         if (cons == null) {
             synchronized (System.class) {
                 cons = sun.misc.SharedSecrets.getJavaIOAccess().console();
             }
         }
         return cons;
     }

    public static native long currentTimeMillis();
     //@since 1.5
    public static native long nanoTime();

    /** Copies an array from the specified source array, beginning at the
     * specified position, to the specified position of the destination array.
     * A subsequence of array components are copied from the source
     * array referenced by <code>src</code> to the destination array
     * referenced by <code>dest</code>. The number of components copied is
     * equal to the <code>length</code> argument. The components at
     * positions <code>srcPos</code> through */
    public static native void arraycopy(Object src,  int  srcPos,
                                        Object dest, int destPos,
                                        int length);
    private static Properties props;
    private static native Properties initProperties(Properties props);
    public static String lineSeparator() {
        return lineSeparator;
    }

    private static String lineSeparator;
    public static void setProperties(Properties props) {
        //...
    }
    public static String getProperty(String key) {
        // ...
    }
    public static Properties getProperties() {
        //...
    }
    public static String setProperty(String key, String value) {
        //...
    }

    /** Removes the system property indicated by the specified key.
     * @since 1.5 */
    public static String clearProperty(String key) {
        checkKey(key);
        SecurityManager sm = getSecurityManager();
        if (sm != null) {
            sm.checkPermission(new PropertyPermission(key, "write"));
        }

        return (String) props.remove(key);
    }

    // Terminates the currently running Java Virtual Machine. The
    public static void exit(int status) {
        Runtime.getRuntime().exit(status);
    }

    /** Calling the <code>gc</code> method suggests that the Java Virtual
     * Machine expend effort toward recycling unused objects in order to
     * make the memory they currently occupy available for quick reuse.
     * When control returns from the method call, the Java Virtual
     * Machine has made a best effort to reclaim space from all discarded
     * objects. */
    public static void gc() {
        Runtime.getRuntime().gc();
    }
    @CallerSensitive
    public static void load(String filename) {
        Runtime.getRuntime().load0(Reflection.getCallerClass(), filename);
    }
    // ...
}
```

</details>

<details><summary>Object: Created based on the class template using a constructor.<br/>Real-world objects contain state and behavior. <code>state is stored in fields and behavior is exposed through methods.</summary>

```java
public class Object {
    // The {@code Class} object that represents the runtime class of this object.
    public final native Class<?> getClass();
    protected native Object clone() throws CloneNotSupportedException;
    public native int hashCode();
    public boolean equals(Object obj) {
        return (this == obj);
    }
    public String toString() {
        return getClass().getName() + "@" + Integer.toHexString(hashCode());
    }

    /** Causes the current thread to wait until another thread invokes the
     * {@link java.lang.Object#notify()} method or the
     * {@link java.lang.Object#notifyAll()} method for this object, or
     * some other thread interrupts the current thread, or a certain
     * amount of real time has elapsed. */
    public final void wait(long timeout, int nanos) throws InterruptedException {
        //...
    }
    public final void wait() throws InterruptedException {
        wait(0);
    }
    public final native void wait(long timeout) throws InterruptedException;
    /** Wakes up a single thread that is waiting on this object's
     * monitor. If any threads are waiting on this object, one of them
     * is chosen to be awakened. The choice is arbitrary and occurs at
     * the discretion of the implementation. A thread waits on an object's
     * monitor by calling one of the {@code wait} methods. */
    public final native void notify();

    /** Wakes up all threads that are waiting on this object's monitor. A
     * thread waits on an object's monitor by calling one of the {@code wait} methods. */
    public final native void notifyAll();

   /**
     * Called by the garbage collector on an object when garbage collection
     * determines that there are no more references to the object.
     * A subclass overrides the {@code finalize} method to dispose of
     * system resources or to perform other cleanup. */
    protected void finalize() throws Throwable { }
}
```

</details>

<details><summary>🚀 Garbage Collector (GC), <code>External Call System.gc() is just a request</code>. JVM decides the clean</summary>

<br/><hr/>
> **What is GC?**
 * Automatically removes unused objects from Heap
 * Runs in background via GC thread
 * **All application threads pause during GC** → called "Stop The World (STW)"
 * Cannot be forced — **`System.gc()` is just a request**, JVM decides
    * `System.gc()` Internally calls `Runtime.getRuntime().gc()` — both are same
    * Calling it explicitly is bad practice in production code. JVM may ignore it — no guarantee it will run

```java
Person p = new Person();  new Person() → Heap, 'p' reference → Stack
p = null;                 eligible for GC — no reference pointing to object

Simple Rule:
──────────────────────────────────────────
Objects (Heap)     → GC cleans            ✅
Classes (Metaspace)→ GC cleans (Full GC)  ✅
Methods (Stack)    → JVM auto cleans      ❌
Instructions (PC)  → JVM auto cleans      ❌
Native (C/C++)     → OS/manual cleans     ❌
──────────────────────────────────────────
```

> Summary Table

| Memory Area | GC Applies? | Cleaned By | Error if Full |
|---|---|---|---|
| **Heap** (Young + Old) | ✅ Yes | Minor / Major / Full GC | `OutOfMemoryError` |
| **Metaspace** | ✅ Yes (partial) | Full GC only | `OutOfMemoryError: Metaspace` |
| **Stack** | ❌ No | JVM auto (LIFO) | `StackOverflowError` |
| **PC Register** | ❌ No | JVM auto | — |
| **Native Method Stack** | ❌ No | OS / JNI manually | `StackOverflowError` |

<table>
  <tr>
    <th><code>Object eligible for GC, finalize() </code></th>
    <th><code>GC Types, Algorithms, Flags</code></th>
  </tr>
<tr>
<td><pre lang="java">
Object eligible for GC when:
 * No references pointing to it
 * Reference set to null
 * Reference out of scope
 * Island of isolation (objects pointing to each other but no outside reference)
<br/>
What causes frequent GC?
 * Too small heap                (-Xmx too low)
 * Memory leak                   (references held unnecessarily)
 * Large object creation         (directly goes to Old Generation)
 * Poor object reuse             (creating new objects in loops)
 * Static references             (held for entire app lifetime)
<br/>
Finalization (Deprecated Java 9+, Removed Java 18+)
 * finalize() called before GC removes object — unreliable, avoid
 * Use try-with-resources or Cleaner API instead
</pre></td>
<td><pre lang="java">
GC Types
 * Minor GC → cleans Young Generation (Eden + Survivors) — fast, frequent
 * Major GC → cleans Old Generation                      — slow, infrequent
 * Full GC  → cleans Entire Heap + Metaspace             — slowest, STW pause
<br/>
GC Algorithms (JVM options)
 * Serial GC         → single thread, simple         (-XX:+UseSerialGC)
 * Parallel GC       → multiple threads, throughput  (-XX:+UseParallelGC)
 * G1 GC             → default Java 9+, balanced     (-XX:+UseG1GC)
 * ZGC               → low latency, Java 15+         (-XX:+UseZGC)
 * Shenandoah        → low pause, Java 12+           (-XX:+UseShenandoahGC)
<br/>
JVM Heap Size Flags
 -Xms → initial heap size        e.g. -Xms256m
 -Xmx → maximum heap size        e.g. -Xmx1024m
 -Xmn → young generation size    e.g. -Xmn256m
</pre></td>
</tr>
</table>
<hr/>

</details>


<details><summary>Java-1.2 👉 Purpose of <code>public abstract class java.lang.ref.Reference<T> { }</code></summary>

<br/><hr/>
`Reference<T>` is the base class for special reference types used by the Garbage Collector.

It allows the JVM to manage memory more flexibly than normal strong references.

**Why it exists?**

```java
// Normal strong reference — object NEVER GC'd until reference is null
Person p = new Person(); // p holds strong reference
// GC cannot collect this — even if memory is low
```

Problem | Solution via Reference<T>
-- | --
Caches holding objects forever | `SoftReference` — JVM auto collects when memory is low
No way to tell JVM "collect if memory needed" | `WeakReference` — JVM collects at next GC cycle
No way to know if object is already GC'd | `PhantomReference + ReferenceQueue` — notifies after object removed
`finalize()` unreliable for cleanup | `PhantomReference + Cleaner API` — reliable post-GC cleanup
Strong reference held unnecessarily | Set reference to null or use `WeakReference` to allow GC


<table>
  <tr>
    <th><code>4 Types of References</code></th>
    <th><code>GC Collection Order</code></th>
  </tr>
<tr>
<td><pre lang="java">
import java.lang.ref.*;
<br/>
Person person = new Person("Alice");
<br/>
// ─────────────────────────────────────
// 1. STRONG REFERENCE (default)
// ─────────────────────────────────────
// * Never GC'd until explicitly null
// * Normal Java reference
Person strong = new Person("Alice");  // strong reference
strong = null;  // now eligible for GC
<br/>
// ─────────────────────────────────────
// 2. SOFT REFERENCE (Java 1.2)
// ─────────────────────────────────────
// * GC collects ONLY when JVM runs low on memory
// * Best for: CACHE (image cache, data cache)
SoftReference&lt;Person&gt; soft = new SoftReference&lt;&gt;(new Person("Alice"));
<br/>
Person s = soft.get(); // returns object if not GC'd yet
if (s == null) {
    // GC already collected it — memory was low
    // reload / recreate object
}
<br/>
// ─────────────────────────────────────
// 3. WEAK REFERENCE (Java 1.2)
// ─────────────────────────────────────
// * GC collects at NEXT GC cycle regardless of memory
// * Best for: WeakHashMap, listeners, canonicalized mappings
WeakReference&lt;Person&gt; weak = new WeakReference&lt;&gt;(new Person("Alice"));
<br/>
Person w = weak.get(); // returns object if not yet GC'd
if (w == null) {
    // GC already collected it
}
<br/>
// WeakHashMap — real use case
// key GC'd automatically when no strong reference to key exists
WeakHashMap&lt;Person, String&gt; map = new WeakHashMap&lt;&gt;();
<br/>
// ─────────────────────────────────────
// 4. PHANTOM REFERENCE (Java 1.2)
// ─────────────────────────────────────
// * get() always returns NULL — cannot access object
// * Used to know EXACTLY when object is removed from memory
// * Best for: cleanup actions, resource management (Cleaner API)
ReferenceQueue&lt;Person&gt; queue = new ReferenceQueue&lt;&gt;();
PhantomReference&lt;Person&gt; phantom = new PhantomReference&lt;&gt;(new Person("Alice"), queue);
<br/>
phantom.get(); // always returns null — by design
<br/>
// when object GC'd → phantom reference enqueued in ReferenceQueue
Reference&lt;?&gt; ref = queue.poll(); // poll to detect cleanup
if (ref != null) {
    // object fully removed from memory — safe to do cleanup
}
</pre></td>
<td><pre lang="java">
Memory pressure increases
         │
         ▼
Strong Reference   → ❌ NEVER collected (unless null)
         │
         ▼
Soft Reference     → ✅ collected when LOW MEMORY
         │
         ▼
Weak Reference     → ✅ collected at NEXT GC cycle
         │
         ▼
Phantom Reference  → ✅ collected AFTER finalization
                      enqueued in ReferenceQueue
<br/>
<br/>
Strong  →  I will NEVER let go
Soft    →  Let go only if REALLY needed
Weak    →  Let go at NEXT GC
Phantom →  Already gone — just notify me
</pre></td>
</tr>
</table>

> Summary Table

| Type | GC Collects When | `get()` returns | Use Case |
|---|---|---|---|
| **Strong** | Never (until null) | Object always | Default everywhere<br/>Normal variables everywhere |
| **Soft** | Low memory | Object or null | Image/data caching — `SoftReference` based cache |
| **Weak** | Next GC cycle | Object or null | `WeakHashMap`, `ThreadLocal` internals`<br/>Preventing memory leaks |
| **Phantom** | After finalization | Always `null` | Cleanup, resource mgmt<br/>`Cleaner` API (replaced `finalize()`) |

<hr/>

</details>

Object `finalize()` Method: The `finalize()` method is called by the garbage collector before an object is destroyed.
<table>
  <tr>
    <th>Purpose</th>
    <th>Important Notes</th>
  </tr>

  <tr>
    <td>
Perform cleanup operations (close files, release resources, database connections)
<br/>Last chance to perform actions before object is garbage collected
      <pre lang="java">
class Resource {
    @Override
    protected void finalize() throws Throwable {
        try {
            // Cleanup code
            System.out.println("Cleaning up resources");
            // Close connections, files, etc.
        } finally {
            super.finalize();
        }
    }
}
      </pre>
    </td>
    <td>
<ul>
<li>Deprecated since Java 9 - not recommended for new code
<li>No guarantee when or if it will be called
<li>Can cause performance issues
</ul>
<ul>Better alternatives:
<li>Try-with-resources for AutoCloseable objects
<li>close() methods
<li>Cleaner API (Java 9+)
</ul>
      <pre lang="java">
java// Modern approach - Try-with-resources
try (FileInputStream fis = new FileInputStream("file.txt")) {
    // Use resource
} // Automatically closed, no finalize needed
<br/>
public class HikariDataSource extends HikariConfig implements DataSource, Closeable {
   // Shutdown the DataSource and its associated pool.
   @Override public void close() {
      //   ...
   }
}
// @since 1.5
public interface Closeable extends AutoCloseable {
  public void close() throws IOException;
}
      </pre>
The finalize method is unreliable and has been superseded by better resource management techniques in modern Java.
    </td>
  </tr>
</table>

---

Factory Class: A Factory Class is a design pattern that provides a centralized way to create objects without exposing the creation logic to the client.


---

