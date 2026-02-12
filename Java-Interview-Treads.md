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

<details><summary>Thread Example with DeadLock and Precautions to avoid it</summary>

<table>
  <tr>
    <th>Source</th>
    <th>Deadlock</th>
    <th>Avoid Deadlock</th>
  </tr>

  <tr>
    <td>
<ul> Thread lifecycle : <code>NEW → RUNNABLE → RUNNING → TERMINATED</code>
<li> <code>start();</code> ✅ On start() it moves from NEW to RUNNABLE/RUNNING state.
<li> A thread can be started only once. If we call <code>start() again</code> on the same thread object, Java <code>throws IllegalThreadStateException</code> because a terminated thread cannot be restarted.
<li> 🚫 A terminated thread cannot go back to NEW state.
</ul>
      <pre lang="java">
@FunctionalInterface
public interface Runnable {
  public abstract void run();
}
<br/>
public class Thread implements Runnable {
  private volatile int threadStatus; // default indicates thread 'not yet started'
<br/>
  public static native void sleep(long millis) throws InterruptedException;
<br/>
  private native void start0();
<br/>
  /* Causes this thread to begin execution; the Java Virtual Machinecalls the run method of this thread. 
   * It is never legal to start a thread more than once.In particular, 
   * a thread may not be restarted once it has completedexecution. */
  public synchronized void start() {
    // A zero status value corresponds to state "NEW".
    if (threadStatus != 0)
      throw new IllegalThreadStateException();
<br/>
    // Notify the group that this thread is about to be started
    group.add(this);
<br/>
    boolean started = false;
    try {
      start0();
      started = true;
    } finally {
      try {
        if (!started) {
          group.threadStartFailed(this);
        }
      } catch (Throwable ignore) {
        /* do nothing. If start0 threw a Throwable then
          it will be passed up the call stack */
      }
    }
  }
}
      </pre>
    </td>
    <td>
      <pre lang="java">
public class DeadlockExample {
  private static final Object firstLock = new Object();
  private static final Object secondLock = new Object();
<br/>
  // Method 1: Extending Thread class
  private static class MyThread extends Thread {
    public void run() {
      System.out.println(Thread.currentThread().getName() + " started...");
      synchronized (firstLock) {
        System.out.println(Thread.currentThread().getName() + " Holding lock 1...");
<br/>
        try { Thread.sleep(100); } catch (InterruptedException e) {}
        System.out.println(Thread.currentThread().getName() + " Waiting for lock 2...");
<br/>
        synchronized (secondLock) {
          System.out.println(Thread.currentThread().getName() + " Holding lock 1 & 2...");
        }
      }
      System.out.println(Thread.currentThread().getName() + " ended.");
    }
  }
  // Method 2: Implementing Runnable interface (preferred)
  private static class MyRunnable implements Runnable {
    public void run() {
      System.out.println(Thread.currentThread().getName() + " started...");
      synchronized (secondLock) {
        System.out.println(Thread.currentThread().getName() + " Holding lock 2...");
<br/>
        try { Thread.sleep(100); } catch (InterruptedException e) {}
        System.out.println(Thread.currentThread().getName() + " Waiting for lock 1...");
<br/>
        synchronized (firstLock) {
          System.out.println(Thread.currentThread().getName() + " Holding lock 1 & 2...");
        }
      }
      System.out.println(Thread.currentThread().getName() + " ended.");
    }
  } 
}
      </pre>
If Both threads are waiting forever → Deadlock.
<br/> Example:  <code>public static void main(String args[])</code>
      <pre lang="java">
// Using Thread class
MyThread t1 = new MyThread(); // Lock1, Lock2
t1.start();
MyRunnable t2 = new MyRunnable(); // Lock2, Lock1
new Thread(t2).start();
//
// Thread lifecycle : NEW → RUNNABLE → RUNNING → TERMINATED
MyThread t11 = new MyThread();
t11.start(); // ✅ First time – works fine : on start() it moves from NEW to RUNNABLE/RUNNING state.
// 🚫 A terminated thread cannot go back to NEW state.
try { Thread.sleep(10000); } catch (InterruptedException e) {}
t11.start(); // ❌ Second time – throws exception ❌ IllegalThreadStateException.
//
// Avoid Deadlock: Lock Ordering (Most Common)
// Always acquire locks in the same order across all threads: Locks synchronized (firstLock) then synchronized (secondLock)
// Different Objects Thread start no problem
new MyThread().start(); // new object ✅ First time – works fine
new MyThread().start(); // new object ✅ First time – works fine DeadLock
// Runnable : no dead-lock. Both start at same time but one thread acquires the lock others wait (Lock2)
MyRunnable t22 = new MyRunnable();
new Thread(t22).start();
new Thread(t22).start();
      </pre>
    </td>
  <td>
<b>Maintain Same Lock Ordering</b>: Always acquire locks in a consistent global order
<br/>Both threads follow the <code>same order → no circular waiting → no deadlock. (firstLock → secondLock)</code>
  <pre lang="java">
Runnable task = () -> {
  synchronized (firstLock) {
    System.out.println(Thread.currentThread().getName() + " holding firstLock");
//
    try { Thread.sleep(100); } catch (InterruptedException e) {}
//
    synchronized (secondLock) {
      System.out.println(Thread.currentThread().getName() + " holding lock1 & secondLock");
    }
  }
};
  </pre>
<b>Avoid Nested Synchronization/Locks</b>: Minimize holding multiple locks simultaneously
<pre lang="java">
Thread thread1 = new Thread(() -> {
  // Lock firstLock, do work, release
  synchronized (firstLock) {
    System.out.println("Thread 1: Working with Resource 1");
  }
  // Then lock secondLock
  synchronized (secondLock) {
    System.out.println("Thread 1: Working with Resource 2");
  }
});
// Method 2: Implementing Runnable interface (preferred)
private static class MyRunnable implements Runnable {
  public void run() {
    System.out.println(Thread.currentThread().getName() + " started...");
    for (int i = 0; i < 3; i++) {
      System.out.println(Thread.currentThread().getName() + " Waiting for lock 1...");
      synchronized (firstLock) {
        System.out.println(Thread.currentThread().getName() + " Holding lock 1...");
        
        try { Thread.sleep(100); } catch (InterruptedException e) {}
        
      }
      System.out.println(Thread.currentThread().getName() + " Waiting for lock 2...");
      synchronized (secondLock) {
        System.out.println(Thread.currentThread().getName() + " Holding 2...");
        try { Thread.sleep(100); } catch (InterruptedException e) {}
      }
    }
    System.out.println(Thread.currentThread().getName() + " ended.");
  }
}
  </pre>
<pre lang="java">
private static class MyRunnable implements Runnable {
  public void run() {
    String threadName = Thread.currentThread().getName();
    System.out.println(threadName + " started...");
    for (int i = 0; i < 3; i++) {
      try {
        // Try to acquire first lock
        if (firstLock.tryLock(50, TimeUnit.MILLISECONDS)) {
          try {
            System.out.println(threadName + ": Acquired first lock");
            // Try to acquire second lock
            if (secondLock.tryLock(50, TimeUnit.MILLISECONDS)) {
              try {
                System.out.println(threadName + ": Acquired both locks!");
              } finally {
                secondLock.unlock();
              }
            }
          } finally {
            firstLock.unlock();
          }
        }
        // If couldn't get both locks, retry
        System.out.println(threadName + ": Couldn't acquire both locks, retrying...");
      } catch (InterruptedException e) {
        System.out.println("InterruptedException:"+ e.getMessage());
        Thread.currentThread().interrupt();
      }
    }
    System.out.println(Thread.currentThread().getName() + " ended.");
  }
}
</pre>
<b>Use Higher-Level Concurrency Utilities</b>: Consider <b>ExecutorService, ConcurrentHashMap</b>, etc.
<b>Deadlock Detection</b>: Use tools like <b>JConsole or VisualVM</b> to detect <b>deadlocks in running applications</b>
  </td>
  </tr>
</table>

</details>