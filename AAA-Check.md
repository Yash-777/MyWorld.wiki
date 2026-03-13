
<details><summary>Factory vs Abstract Factory Pattern</summary>
<hr/>

<table>
  <tr>
    <th><code>Factory Pattern</code><br/>Intent: One method, one product type — caller decides which variant via a parameter.</th>
    <th><code>Abstract Factory Pattern</code><br/>Intent: A family of related objects — all created together, guaranteed to be compatible.</th>
  </tr>
<tr>
<td>
<ul><li>Factory → "Give me a dark button."
<li>Factory → One product</ul>
<pre lang="java">
// Product interface
class Button {
  render() {}
}
<br/>
class DarkButton extends Button {
  render() { return "🖤 Dark Button"; }
}
<br/>
class LightButton extends Button {
  render() { return "🤍 Light Button"; }
}
<br/>
class NightButton extends Button {
  render() { return "🌙 Night Button"; }
}
<br/>
// Factory — creates ONE type of object based on input
class ButtonFactory {
  static create(theme) {
    switch (theme) {
      case "dark":  return new DarkButton();
      case "light": return new LightButton();
      case "night": return new NightButton();
      default: throw new Error("Unknown theme");
    }
  }
}
<br/>
// Usage
const btn = ButtonFactory.create("dark");
console.log(btn.render()); // 🖤 Dark Button
</pre></td>
<td>
<ul><li>Abstract Factory → "Give me everything I need for dark theme — button, checkbox, modal — all matching."
<li>Abstract Factory → Product family</ul>
<pre lang="java">
// === Product Interfaces ===
// Buttons
class DarkButton  { render() { return "🖤 Dark Button"; } }
class LightButton { render() { return "🤍 Light Button"; } }
class NightButton { render() { return "🌙 Night Button"; } }
<br/>
// Checkboxes
class DarkCheckbox  { render() { return "🖤 Dark Checkbox"; } }
class LightCheckbox { render() { return "🤍 Light Checkbox"; } }
class NightCheckbox { render() { return "🌙 Night Checkbox"; } }
<br/>
// Modals
class DarkModal  { render() { return "🖤 Dark Modal"; } }
class LightModal { render() { return "🤍 Light Modal"; } }
class NightModal { render() { return "🌙 Night Modal"; } }
<br/>
// === Abstract Factories (one per theme) ===
class DarkThemeFactory {
  createButton()   { return new DarkButton(); }
  createCheckbox() { return new DarkCheckbox(); }
  createModal()    { return new DarkModal(); }
}
<br/>
class LightThemeFactory {
  createButton()   { return new LightButton(); }
  createCheckbox() { return new LightCheckbox(); }
  createModal()    { return new LightModal(); }
}
<br/>
class NightThemeFactory {
  createButton()   { return new NightButton(); }
  createCheckbox() { return new NightCheckbox(); }
  createModal()    { return new NightModal(); }
}
<br/>
// === Factory Selector ===
function getThemeFactory(theme) {
  switch (theme) {
    case "dark":  return new DarkThemeFactory();
    case "light": return new LightThemeFactory();
    case "night": return new NightThemeFactory();
    default: throw new Error("Unknown theme");
  }
}
<br/>
// === Client Code ===
function buildUI(factory) {
  const button   = factory.createButton();
  const checkbox = factory.createCheckbox();
  const modal    = factory.createModal();

  console.log(button.render());    // 🖤 Dark Button
  console.log(checkbox.render());  // 🖤 Dark Checkbox
  console.log(modal.render());     // 🖤 Dark Modal
}
<br/>
const factory = getThemeFactory("dark");
buildUI(factory);
</pre></td>
</tr>
</table>

----

</details>

<details><summary>Builder Design Pattern</summary>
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


> The instanceof pattern matching feature in Java was introduced to simplify type checking and casting. Instead of checking the type and then casting separately, you can do both in a single expression.

<table>
  <tr>
    <th>Before (traditional) <code>instanceof</code><br/>Java required two steps: check + cast.</th>
    <th>After <code>(Pattern Matching) for instanceof</code></th>
  </tr>
<tr>
<td>
<pre lang="java">
 ① Check type : if (obj instanceof String)
 ② Cast manually : String s = (String) obj;
 ③ Use variable : System.out.println(s.length());
<br/>
if (obj instanceof String) {
    String str = (String) obj;
    System.out.println(str.length());
}
</pre></td>
<td><pre lang="java">
 ① Check + bind in one if (obj instanceof String s) : Safer casting
 ② Use variable directly s is already in scope
 ③ (no manual cast needed : Avoids ClassCastException)
<br/>
// Introduced as a preview in Java 14 & 15 and officially released in Java 16.
if (obj instanceof String str) {
    System.out.println(str.length());
}
// With newer Java versions (Java 17+), pattern matching works better with logical operators.
if (obj instanceof String s && s.length() > 5) {
    System.out.println(s); // safe — both checks passed
}
</pre></td>
</tr>

</table>

----


> Mockito's `@Mock` Annotation


-----

<details><summary>Dates <code>Date, LocalDate, OffsetDateTime</code></summary>

-----

```java
String dateStr = "2019-07-25";
Date parseDate = parseDate(dateStr, "yyyy-MM-dd"); // yyyy-MM-dd'T'HH:mm:ss.SSS'Z'
System.out.println("Date :"+parseDate);                             // Thu Jul 25 00:00:00 IST 2019
System.out.println("LocalDate: "+getLocalDate(parseDate));          // 2019-07-25
System.out.println("OffsetDateTime: "+getOffsetDateTime(parseDate));// 2019-07-25T00:00+05:30
```

```java
public static Date parseDate(String dateStr, String datePattern) throws ParseException {
    DateFormat dateFormat = new SimpleDateFormat( datePattern );
    Date date = dateFormat.parse(dateStr);
    return date;
}
static ZoneId defaultZone = ZoneId.systemDefault(); // ZoneId.of("UTC");
public static LocalDate getLocalDate(Date dateTime) {
    return dateTime.toInstant().atZone( defaultZone ).toLocalDate();
}
public static LocalDateTime getLocalDateTime(Date dateTime) {
    return dateTime.toInstant().atZone( defaultZone ).toLocalDateTime();
}
public static OffsetDateTime getOffsetDateTime(Date dateTime) {
    LocalDateTime localDateTime = getLocalDateTime(dateTime);
    ZoneOffset offset = defaultZone.getRules().getOffset( localDateTime );
    //return dateTime.toInstant().atOffset(offset);
    return OffsetDateTime.of(localDateTime, offset);
}
```

----

</details>

-------


----



Rest APi Design Best Practices <sup>[@SeleniumExpress pro tips](https://www.youtube.com/shorts/zDV8E1BgQfo)</sup>