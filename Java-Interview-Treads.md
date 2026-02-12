> **Thread**: Group of statements that are executed separately. Thread is a "light weight processor" which share common features of a processor.

```java
ThreadCls t = new ThreadCls();
t.run(); // normal function call
t.start(); // Starts new Thread
t.start(); // java.lang.IllegalThreadStateException
```
<ul>Why use Runnable when Thread is already available?
<li>Java does not support multiple inheritance (a class cannot extend more than one class).
<li>If we extend the Thread class, we cannot extend any other class.
<li>But if we implement the Runnable interface, we are still free to extend another class.
</ul>

```java
Class MyClass extends Thread {}     // Now this class cannot extend any other class.
Class MyClass extends Thread, SuperClass {}   // {WRONG} ❌ multiple inheritance not possible
Class MyClass extends SuperClass implements Runnable {} // MyTask can still extend another class if needed.
```

