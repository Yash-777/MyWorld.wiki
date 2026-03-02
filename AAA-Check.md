<details><summary>Builder design pattern</summary>
<br/><hr>
Builder is a creational design pattern that lets you construct complex objects step by step. The pattern allows you to produce different types and representations of an object using the same construction code.

#### [Builder design pattern](https://refactoring.guru/design-patterns/builder)

Builder is a creational design pattern that lets you construct complex objects step by step. The pattern allows you to produce different types and representations of an object using the same construction code.

<table>
  <tr>
    <th>Lombok @Builder</th>
    <th>Lombok generates code similar to this behind the scenes:</th>
  </tr>
<tr>
<td><pre lang="java">
Lombok's @Builder annotation automatically generates a static nested builder class, a builder() method, 
and a build() method to create instances of the annotated class, reducing boilerplate code for the Builder design pattern.
It enables fluent API usage like Class.builder().field1(val).build(). 
<br/>
Key Components of Generated Code
Static Inner Class: Creates ClassNameBuilder (e.g., PersonBuilder) to hold temporary state.
Builder Methods   : Generates methods for each field, returning the builder instance for chaining.
build() Method    : Contains the logic to call the actual class constructor, returning a new instance.
builder() Method  : Creates a new instance of the builder class.
<br/>
@Builder
public class User {
    private String username;
    private int age;
}
</pre></td>
<td><pre lang="java">
public class User {
    private String username;
    private int age;
<br/>
    // Generated Constructor
    User(String username, int age) {
        this.username = username;
        this.age = age;
    }
<br/>
    // Generated Builder Method
    public static UserBuilder builder() {
        return new UserBuilder();
    }
<br/>
    // Generated Static Inner Builder Class
    public static class UserBuilder {
        private String username;
        private int age;
<br/>
        UserBuilder() {}
<br/>
        public UserBuilder username(String username) {
            this.username = username;
            return this;
        }
<br/>
        public UserBuilder age(int age) {
            this.age = age;
            return this;
        }
<br/>
        public User build() {
            return new User(this.username, this.age);
        }
    }
}
</pre></td>
</tr>
</table>

<table>
  <tr>
    <th>Problem</th>
    <th>Solution</th>
  </tr>
<tr>
<td><pre lang="java">
A complex object may require many values to initialize. Using a large constructor or setting values in different places makes the code confusing and difficult to manage.
For example, let’s think about how to create a House object. To build a simple house, you need to construct four walls and a floor, install a door, 
fit a pair of windows, and build a roof. But what if you want a bigger, brighter house, with a backyard and other goodies 
(like a heating system, plumbing, and electrical wiring)?
</pre><br/>
<img width="900" height="525" alt="image" src="https://github.com/user-attachments/assets/3bf5369b-1988-4c28-b7bb-880887974bbd" />
<br/><b>The constructor with lots of parameters has its downside: not all the parameters are needed at all times.</b>
<br/>
In most cases most of the parameters will be unused, <b>making the constructor calls pretty ugly</b>. For instance, only a fraction of houses have swimming pools, so the parameters related to swimming pools will be useless nine times out of ten.
</td>
<td><pre lang="java">
The Builder pattern suggests that you extract the object construction code out of its own class and move it to separate objects called builders.
</pre><br/>
<img width="615" height="420" alt="image" src="https://github.com/user-attachments/assets/065416a0-ce37-4ca2-b024-e2050b2686fd" />
<br/><b>The Builder pattern lets you construct complex objects step by step. The Builder doesn’t allow other objects to access the product while it’s being built.</b>
<pre lang="java">
The Builder pattern divides object creation into multiple steps (such as buildWalls, buildDoor, etc.).
To create an object, these steps are executed using a builder object.
You do not need to perform all the steps — only the steps required to create a specific version or configuration of the object are used.
</pre></td>
</tr>
</table>

----

</details>


----

Object-Oriented Programming (OOP)

Encapsulation <sup>[@SeleniumExpress](https://www.youtube.com/shorts/ACmi5D_s7_k)</sup>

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



----

ClassNotFoundException and NoClassDefFoundError both indicate a missing class at runtime, but they occur in different scenarios and have different root causes and handling requirements. 
 * ClassNotFoundException happens when your code explicitly tries to load a class by name and fails because it is missing at runtime.
 * NoClassDefFoundError happens when your code compiled successfully because the class was present, but the JVM cannot find the class's definition during execution.


----



Rest APi Design Best Practices <sup>[@SeleniumExpress pro tips](https://www.youtube.com/shorts/zDV8E1BgQfo)</sup>