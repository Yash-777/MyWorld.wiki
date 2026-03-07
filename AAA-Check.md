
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

Object-Oriented Programming (OOP)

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



----

**ClassNotFoundException** and **NoClassDefFoundError** `both indicate a missing class at runtime`, but they occur in different scenarios and have different root causes and handling requirements. 
 * **ClassNotFoundException** happens when your code explicitly tries to load a class by name and fails because it is missing at runtime.
 * **NoClassDefFoundError** happens when your code compiled successfully because the class was present, but the JVM cannot find the class's definition during execution.


---

----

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

| | synchronized HashMap| ConcurrentHashMap |
-- | -- | --
Lock scope | Entire map 🔒 | One bucket/segment
Concurrent writers | ❌1 at a time | ✅ Many simultaneously
How | synchronized keyword | CAS + node locks
Performance | Slow under contention | High throughput

> **ConcurrentHashMap does not allow null keys or values** to avoid ambiguity during concurrent access because **`get() returning null`** cannot distinguish between **"key not present"** and **"value is null"**.

**Main Reason: Avoid Ambiguity During Concurrent Access**
```java
ConcurrentHashMap  → No null (to avoid ambiguity)
map.get("A") → null  // returns null

Cannot determine:
1. Key does not exist
2. key exists but value is null (or) Key was removed by another thread
```

<table>
  <tr>
    <th><code>HashMap (single-threaded)</code></th>
    <th><code>ConcurrentHashMap (multi-threaded)</code></th>
  </tr>
<tr>
<td><pre lang="java">
if (map.containsKey("key")) // safe check
</pre></td>
<td><pre lang="java">
if (map.containsKey("key")) {   // Thread A checks → true
    // --- Thread B removes key here! ---
    map.get("key");              // Thread A gets → null 💥
}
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

----


----



Rest APi Design Best Practices <sup>[@SeleniumExpress pro tips](https://www.youtube.com/shorts/zDV8E1BgQfo)</sup>