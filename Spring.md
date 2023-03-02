
<details>
  <summary>Jersey (JAX-RS)	@PathParam, @QueryParam</summary>

---

```
URL: https://www.nullpointer.at/orders/<@PathParam>/?queryParamName=<@QueryParm>
```

|    Framework    |    Path segment   |  http query parameter |
|-----------------|-------------------|-----------------------|
| Jersey (JAX-RS) | @PathParam        | @QueryParam           |
| Spring RESTFul  | @PathVariable     | @RequestParam         |
| example         | xyz.com/{segment} | xyz.com/?param{param} |


> Jersey (JAX-RS) `(javax.ws.rs.)`	[@PathParam](https://docs.oracle.com/javaee/7/api/javax/ws/rs/PathParam.html)
	[@QueryParam](https://docs.oracle.com/javaee/7/api/javax/ws/rs/QueryParam.html)

```
PathParam  E.g. a class annotated with: @Path("widgets/{id}") can have methods annotated whose arguments are annotated with @PathParam("id").
QueryParam E.g. if the parameter name is "a b" then the value of the annotation is "a b", not "a+b" or "a%20b".
```

```java
@Get
@Path("/orders/{id}")
public String getOrder(@PathParam("id") final String id, @QueryParam("queryParamName") int i) {
  return "Order ID: " + id;
}
```

>> Spring RESTFul(`org.springframework.web.bind.annotation.`)	[@PathVariable](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/bind/annotation/PathVariable.html), [@RequestParam](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/bind/annotation/RequestParam.html)


The @PathVariable annotation is used for data passed in the URI (e.g. RESTful web services) while @RequestParam is used to extract the data found in query parameters.

```java
//@RequestMapping(value = "/orders/{id}", method = RequestMethod.GET)
@GetMapping("/orders/{id}")
@ResponseBody
public String getOrder(@PathVariable final String id, @RequestParam("queryParamName") int i) {
  return "Order ID: " + id;
}
```

See 
 * [`Spring Boot: Prevent decoding for @RequestParam`](https://stackoverflow.com/q/44455594/5081877)
 * [Spring @RequestParam vs @PathVariable Annotations](https://www.baeldung.com/spring-requestparam-vs-pathvariable)

---

</details>


```
Control Flow Statements <sup>if-else, while, for, switch</sup>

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

>@Primary, Qualifier   ambiguity problem
```
Tata extends car     @Q("t")  or @Primary
Mahendra extends car @Q("M")
@Autowire Car obj;  
```

> Read application properties file
```java
@PropertySource("classpath:config.properties")
or
@PropertySources({
  @PropertySource("classpath:config.properties"),
  @PropertySource("classpath:db.properties")
})
public class AppPropertiesComponent {
   @Value("${some.key:my default value}")
   private String stringWithDefaultValue;
}
```

----------

-------

By default `web-server` creates only one instance per servlet, if multiple request is going to a servlet then each request will processed in a separate thread, and these threads are maintained by thread pool.

#### Sevlet API <sup>[Servlet LifeCycle](https://github.com/Yash-777/SteamingServlet/wiki/Servlet-Life-Cycle)</sup>

Tomcat Application Server: `servlet-api.jar`.

> Test your webservice (swagger/postman) unittest(integration testcase)

> Servlet lifecycle methods (init, service, destroy, getservletconfig, getservlet

```java
public abstract interface Servlet {
  public abstract void init(ServletConfig paramServletConfig) throws ServletException;
  public abstract ServletConfig getServletConfig();
  public abstract void service(ServletRequest paramServletRequest, ServletResponse paramServletResponse)
    throws ServletException, IOException;
  public abstract String getServletInfo();
  public abstract void destroy();
}
```
> GenericServlet vs HttpServlet


> Call we call destroy() inside service() « What will happen?

Yes, we can call destroy() from the service() « It will execute the code inside destroy() method, but it will not dispose the servlet object. Servlet get instantiated, disposed by the container.

-----------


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

----

There are five types of spring bean scopes:

 * singleton - only one instance of the spring bean will be created for the spring container. This is the default spring bean scope. While using this scope, make sure bean doesn’t have shared instance variables otherwise it might lead to data inconsistency issues.
 * prototype – A new instance will be created every time the bean is requested from the spring container.
 * request – This is same as prototype scope, however it’s meant to be used for web applications. A new instance of the bean will be created for each HTTP request.
 * session – A new bean will be created for each HTTP session by the container.
 * global-session – This is used to create global session beans for Portlet applications.

```
Spring IOC Object creation
 * SingleTon
 * prototype
bean.getBean(); // T1 thread, hold object for 1min
bean.getBean(); // T2 thread check object same for single ton & new object for prototype.
```

----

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