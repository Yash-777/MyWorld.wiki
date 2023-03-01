
```

Thread pool
how do make a method as thread safe using 




Serialization - can be acheived in 2 way [Serializable and Externalizable] https://docs.oracle.com/javase/tutorial/jndi/objects/serial.html


What is ConcurrentHashMap and Hashtable? In java, why is ConcurrentHashMap considered faster than Hashtable?

DataStructure of Collection that you have worked : TreeMap, AL, LHM ...
HashMap<> - Internals

hm.put(1,"A");
hm.put(2,"B");
hm.put(2,"A");

What are different design patterns?
SingeTone - To break design pattern :: ReflectionAPI, clone
Factory

Build purpose, which tool are you using in the project?

Servlet Interfaces (GenricServlet, Http, CustomServlet), Life cycle methods

bean scopes, default scope of a bean {s}
bean Injection and can we use both at a time
Auto Wiring vs manual wiring


Exceptions, handle exceptions, try catch finally
 - ClassDefinationNotFOund
 CompileTIme and Runtime(FileNotFound]


framework vs library vs utility
IOC Container, Dependency Injection

```

-------



----------


#### Spring Framework

Bean: All the objects created by spring container and stores/manages by IOC is called `Spring Bean`

<details>
  <summary>What are different types of containers in Spring?</summary>

There are basically two types of IOC Containers in Spring:
 1. **BeanFactory Container**: BeanFactory is like a factory class that contains a collection of beans. It instantiates the bean whenever asked for by clients.
 2. **ApplicationContext Container**: The ApplicationContext interface is built on top of the BeanFactory interface.

</details>

<details>
  <summary>What are the bean scopes in Spring?</summary>

There are five types of spring bean scopes:

singleton - only one instance of the spring bean will be created for the spring container. This is the default spring bean scope. While using this scope, make sure bean doesn’t have shared instance variables otherwise it might lead to data inconsistency issues.
prototype – A new instance will be created every time the bean is requested from the spring container.
request – This is same as prototype scope, however it’s meant to be used for web applications. A new instance of the bean will be created for each HTTP request.
session – A new bean will be created for each HTTP session by the container.
global-session – This is used to create global session beans for Portlet applications.

</details>

#### Spring Boot
---

<details>
  <summary>What is DevTools in Spring Boot?</summary>

Spring Boot DevTools helps you to increase the productivity of the developer. So, you don't require to redeploy your application every time you make the changes. It allows the developer to reload changes without the need of restarting of the server.

</details>

<details>
  <summary>What is an embedded server? Why is it important?</summary>


</details>

<details>
  <summary>What are embedded containers support by Spring?</summary>

Spring Boot support the main three embedded containers:
1) Tomcat
2) Jetty
3) Undertow.
By default, it uses Tomcat as an embedded container.

</details>