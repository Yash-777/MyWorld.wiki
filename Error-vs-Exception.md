

> public class Throwable implements Serializable <sup>[gitlink](https://github.com/Yash-777/LearnJava/wiki/Exception-vs-Error)</sup>

 * public class [Exception](https://docs.oracle.com/javase/8/docs/api/java/lang/Exception.html) extends Throwable - Can be handle by the program
 * public class Error extends Throwable - Can't be handle by the program


#### Exceptions <sup>[docs.oracle.com](https://docs.oracle.com/javase/tutorial/essential/exceptions/index.html)</sup>

> [What Is an Exception?](https://docs.oracle.com/javase/tutorial/essential/exceptions/definition.html)

An exception is an event, which occurs during the execution of a program, that disrupts the normal flow of the program's instructions.

<details>
  <summary>The term exception is shorthand for the phrase "exceptional event."</summary>

---

When an error occurs within a method, the method creates an object and hands it off to the runtime system. The object, called an exception object, contains information about the error, including its type and the state of the program when the error occurred. Creating an exception object and handing it to the runtime system is called throwing an exception.

After a method throws an exception, the runtime system attempts to find something to handle it. The set of possible "somethings" to handle the exception is the ordered list of methods that had been called to get to the method where the error occurred. The list of methods is known as the call stack

![image](https://user-images.githubusercontent.com/17373064/222155053-0627b175-e5d0-48d7-a6f6-25ab3f643c5e.png)

The runtime system searches the call stack for a method that contains a block of code that can handle the exception. This block of code is called an exception handler. The search begins with the method in which the error occurred and proceeds through the call stack in the reverse order in which the methods were called. When an appropriate handler is found, the runtime system passes the exception to the handler. An exception handler is considered appropriate if the type of the exception object thrown matches the type that can be handled by the handler.

The exception handler chosen is said to catch the exception. If the runtime system exhaustively searches all the methods on the call stack without finding an appropriate exception handler, as shown in the next figure, the runtime system (and, consequently, the program) terminates.

![image](https://user-images.githubusercontent.com/17373064/222160631-776442b5-e174-414d-a6a2-efde950d368b.png)

Using exceptions to manage errors has some advantages over traditional error-management techniques. You can learn more in the [Advantages of Exceptions](https://docs.oracle.com/javase/tutorial/essential/exceptions/advantages.html) section.

---

</details>


#### Exception Handling

Exception handling is the process of responding to unwanted or unexpected events when a computer program runs. Exception handling deals with these events to avoid the program or system crashing, and without this process, exceptions would disrupt the normal operation of a program.
<details>
  <summary>How do you handle exceptions in Java?</summary>

---

Exception handling can be performed using:

 * Try: the set of statements or code which requires monitoring for an exception is kept under this block.
 * Catch: this block catches all exceptions that were trapped in the try block.
 * Finally: this block is always performed irrespective of the catching of exceptions in the try or catch block.

---

</details>


<details>
  <summary>What is the difference between exception and error in Java?</summary>

---

Errors typically happen while an application is running. For instance, Out of Memory Error occurs in case the JVM runs out of memory. On the other hand, exceptions are mainly caused by the application. For instance, Null Pointer Exception happens when an app tries to get through a null object.

---

</details>

<details>
  <summary>Name the different types of exceptions in Java</summary>

---

Exceptions can come in the following two exception classes:

Checked: Occur during the compilation. Here, the compiler checks whether the exception is handled and throws an error accordingly.
Unchecked: Occur during program execution. These are not detectable during the compilation process.

> Checked exceptions. Also called compile-time exceptions, the compiler checks these exceptions during the compilation process to confirm if the exception is being handled by the programmer. If not, then a compilation error displays on the system. Checked exceptions include SQLException and ClassNotFoundException.

 The class Exception and any subclasses that are **not also subclasses of RuntimeException are checked exceptions**

```
class IOException extends Exception   [CharConversionException, EOFException, FileNotFoundException, SSLException, 
ObjectStreamException, ObjectStreamException]
```
 * [IOException](https://docs.oracle.com/javase/7/docs/api/java/io/IOException.html): Signals that an I/O exception of some sort has occurred. This class is the general class of exceptions produced by failed or interrupted I/O operations.
 * SOAPException


> Unchecked exceptions. Also called runtime exceptions, these exceptions occur during program execution. These exceptions are not checked at compile time, so the programmer is responsible for handling these exceptions. Unchecked exceptions do not give compilation errors. Examples of unchecked exceptions include NullPointerException and IllegalArgumentException.

RuntimeException and its subclasses are **unchecked exceptions**. <sup>`class RuntimeException extends Exception`</sup>

```
class ArithmeticException extends RuntimeException
class IndexOutOfBoundsException extends RuntimeException  [ArrayIndexOutOfBoundsException, StringIndexOutOfBoundsException]

```

 * [NullPointerException](https://docs.oracle.com/javase/7/docs/api/java/lang/NullPointerException.html): Thrown when an application attempts to use null in a case where an object is required.
 * [ArithmeticException](https://docs.oracle.com/javase/7/docs/api/java/lang/ArithmeticException.html): Thrown when an exceptional arithmetic condition has occurred. When any integet/number is "divide by zero" throws an instance of this class.
 * [IndexOutOfBoundsException](https://docs.oracle.com/javase/7/docs/api/java/lang/IndexOutOfBoundsException.html): Thrown to indicate that an index of some sort (such as to an array, to a string, or to a vector) is out of range.
 * ClassCastException, ConcurrentModificationException, FileSystemNotFoundException, NoSuchElementException, UnsupportedOperationException, UnmodifiableSetException, DOMException

---

</details>

<details>
  <summary>Why do we need exception handling in Java?</summary>

---

If there is no try and catch block while an exception occurs, the program will terminate. Exception handling ensures the smooth running of a program without program termination.

---

</details>

<details>
  <summary>How can you handle exceptions in Java?</summary>

---

Exception handling can be performed using:
 * Try: the set of statements or code which requires monitoring for an exception is kept under this block.
 * Catch: this block catches all exceptions that were trapped in the try block.
 * Finally: this block is always performed irrespective of the catching of exceptions in the try or catch block.

---

</details>
