```java
/** Number of CPUS, to place bounds on some sizings */
static final int NCPU = Runtime.getRuntime().availableProcessors();
```

<details open><summary>HashMap vs Hashtable vs ConcurrentHashMap - Complete Comparison</summary>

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

> Comparable and Comparator interfaces to [sort collections](https://stackoverflow.com/a/31244596/5081877) [myWiki](https://github.com/Yash-777/LearnJava/wiki/Interview-Concepts)


<details><summary>ArrayList Default to empty-array, The default capacity of 10 is NOT allocated immediately. It's allocated lazily on the first add() operation. <br/>ArrayList grows by approximately 50% (1.5x) of current capacity, not when it reaches size 10.<br/><code>Capacity: 15 → 22 (15 + 15/2 = 22, rounded down from 22.5)</code><br/><code>System.arraycopy(original, 0, copy, 0, Math.min(original.length, newLength));</code></summary>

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

---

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

#### Collection framework
Collection Framework is a combination of classes and interface, which is used to store and manipulate the data in the form of objects. 

interface Collection<E>extends Iterable  

Iterator is a fail-fast in nature. i.e it throws ConcurrentModificationException if a collection is modified while iterating other than it’s own remove() method. Where as Enumeration is fail-safe in nature. It doesn’t throw any exceptions if a collection is modified while iterating.