
#### [Aspect Oriented Programming with Spring](https://docs.spring.io/spring-framework/docs/4.3.15.RELEASE/spring-framework-reference/html/aop.html)

> Enabling `@AspectJ` Support with Java configuration

To enable `@AspectJ` support with Java `@Configuration` add the `@EnableAspectJAutoProxy` annotation:

```java
@Configuration
@EnableAspectJAutoProxy
public class AppConfig {

}
```

----

<details>
  <summary>RequestLoggingAspect</summary>

```java
package com.github.myworld.aspects;

import javax.servlet.ServletInputStream;
import javax.servlet.http.HttpServletRequest;

import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Pointcut;
import org.springframework.stereotype.Component;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestMethod;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.context.request.RequestContextHolder;
import org.springframework.web.context.request.ServletRequestAttributes;

import com.fasterxml.jackson.databind.DeserializationFeature;
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;

@Aspect
@Component
@org.springframework.context.annotation.EnableAspectJAutoProxy
public class RequestLoggingAspect {
// @Around("@annotation(org.springframework.web.bind.annotation.RequestMapping) " + //@RequestMapping(method = RequestMethod.GET)
// "|| @annotation(org.springframework.web.bind.annotation.GetMapping)" +
// "|| @annotation(org.springframework.web.bind.annotation.PostMapping)" +  // @PostMapping(value = "")
// "|| @annotation(org.springframework.web.bind.annotation.PathVariable)" +
// "|| @annotation(org.springframework.web.bind.annotation.PutMapping)" +
// "|| @annotation(org.springframework.web.bind.annotation.DeleteMapping)"
// )
  @Pointcut("@annotation(org.springframework.web.bind.annotation.RequestMapping) " +
      "|| @annotation(org.springframework.web.bind.annotation.GetMapping) " +
      "|| @annotation(org.springframework.web.bind.annotation.PostMapping) " +
      "|| @annotation(org.springframework.web.bind.annotation.PathVariable) " +
      "|| @annotation(org.springframework.web.bind.annotation.PutMapping) " +
      "|| @annotation(org.springframework.web.bind.annotation.DeleteMapping)")
  public void requestMapping() {
  }
  
  @Around("requestMapping()")
  public Object logRequest(ProceedingJoinPoint joinPoint) throws Throwable {
    org.aspectj.lang.reflect.MethodSignature signature = (org.aspectj.lang.reflect.MethodSignature) joinPoint.getSignature();
    System.out.println("MethodSignature:"+ signature );
    
    long startTime = System.currentTimeMillis();

    // Log request details before method execution
    logRequestDetails(joinPoint);

    logDetails(joinPoint);
    
    // Proceed with the original method execution
    Object result = joinPoint.proceed();

    // Log response details after method execution
    long endTime = System.currentTimeMillis();
    logResponseDetails(result, endTime - startTime);

    return result;
  }
  
  public void printRequestMappingParam(org.springframework.web.bind.annotation.RequestMapping requestParam) {
    //org.springframework.web.bind.annotation.RequestMapping requestParam = AnnotationUtils.findAnnotation(method, org.springframework.web.bind.annotation.RequestMapping.class);
    if (requestParam != null) {// @RequestParam
      
      String nameOfMapping = requestParam.name();
      if (nameOfMapping != null && nameOfMapping.length() > 0) {
        System.out.println("nameOfMapping:"+nameOfMapping);
      }
      
      String[] headers = requestParam.headers();
      for (String header : headers) {
        System.out.println("Header:"+header);
      }
      String[] produces = requestParam.produces();
      for (String produce : produces) {
        System.out.println("produces:"+produce);
      }
      String[] consumes = requestParam.consumes();
      for (String consume : consumes) {
        System.out.println("Consumes:"+consume);
      }
      
      RequestMethod[] requestedMethod = requestParam.method();
      for (RequestMethod requestedMeth : requestedMethod) {
        System.out.println("RequestMethod:"+requestedMeth);
      }
      String[] params = requestParam.params();
      for (String param : params) {
        System.out.println("Param:"+param);
      }
      String[] values = requestParam.value();
      for (String value : values) {
        System.out.println("values:"+value);
      }
    }
  }
  
  public Object forwordReq(ProceedingJoinPoint joinPoint) throws Throwable {
    //long startTime = System.currentTimeMillis();
    org.springframework.util.StopWatch sw = new org.springframework.util.StopWatch();
    sw.start("logExecutionTime:");
    
    Object result = joinPoint.proceed();
    
    sw.stop();
    long timeTaken = sw.getTaskInfo()[0].getTimeMillis(); //endTime = System.currentTimeMillis() - startTime;
    System.out.println("Timetaken in MilliSec:"+timeTaken);
    return result;
  }

  public Object logExecutionTime(ProceedingJoinPoint joinPoint) throws Throwable {
    // Access the HttpServletRequest
    HttpServletRequest request = ((ServletRequestAttributes) RequestContextHolder.currentRequestAttributes()).getRequest();
//    log.info("Request received: Method={}, Headers={}, QueryParams={}, PathVariables={}, RequestBody={}",
//         request.getMethod(), request.getHeaderNames(), request.getParameterMap(),
//         pathVariables, requestObject);
    // Extract request details (headers, parameters, path variables, request body)
    // Convert request body to JSON (if applicable)
    // Log the details
    Enumeration<String> headerNames = request.getHeaderNames();
    while (headerNames.hasMoreElements()) {
      System.out.println(headerNames.nextElement());
    }

    org.aspectj.lang.reflect.MethodSignature signature = (org.aspectj.lang.reflect.MethodSignature) joinPoint.getSignature();
    System.out.println("MethodSignature:"+ signature );
    java.lang.reflect.Method method = signature.getMethod();
    
    // HttpComponentsClientHttpRequestFactory - method.getClass()
    // AnnotationFilter JAVA_LANG_ANNOTATION_FILTER = AnnotationFilter.packages("java.lang.annotation")
    
    //@org.springframework.web.bind.annotation.RequestMapping(path=[], headers=[], method=[GET], name=, produces=[], params=[], value=[compensation/ratecard/{planId}], consumes=[])
    Annotation[] declaredAnnotations = method.getDeclaredAnnotations();
    //Annotation[] annotations = method.getAnnotations();
    for (Annotation annotation : declaredAnnotations) {
      System.out.println("annotation:"+annotation.toString());
      //@org.springframework.security.access.prepost.PreAuthorize(value=)
      if (annotation instanceof org.springframework.web.bind.annotation.PathVariable) {// @PathVariable
        org.springframework.web.bind.annotation.PathVariable pathVar = (PathVariable) annotation;
        //org.springframework.web.bind.annotation.PathVariable pathVariable = AnnotationUtils.findAnnotation(method, org.springframework.web.bind.annotation.PathVariable.class);
        System.out.println("Annotation - PathVariable - name:val = " + pathVar.name() + " : " + pathVar.value());
      }
      //Key: interface org.springframework.web.bind.annotation.RequestMapping
      //Value: @org.springframework.web.bind.annotation.RequestMapping(path=[], headers=[], method=[POST], name=, produces=[], params=[], value=[organizationalUnit], consumes=[])
      if (annotation instanceof org.springframework.web.bind.annotation.RequestParam) { // @javax.ws.rs.QueryParam
        org.springframework.web.bind.annotation.RequestParam requestPar = (RequestParam) annotation;
        System.out.println("Annotation - RequestParam - name:val = " + requestPar.name() + " : " + requestPar.value());
      }
      if (annotation instanceof org.springframework.web.bind.annotation.RequestMapping) { // @javax.ws.rs.QueryParam
        org.springframework.web.bind.annotation.RequestMapping requestParam = (RequestMapping) annotation;
        //org.springframework.web.bind.annotation.RequestMapping requestParam = AnnotationUtils.findAnnotation(method, org.springframework.web.bind.annotation.RequestMapping.class);
        System.out.println("Annotation - RequestMapping - name:val = " + requestParam.name() + " : " + requestParam.value());
        printRequestMappingParam(requestParam);
      }
    }
    
    Object result = forwordReq(joinPoint);
    return result;
  }
  public void logDetails(ProceedingJoinPoint joinPoint) throws Throwable {
    // Access the HttpServletRequest
System.out.println("----- logDetails -----");
    org.aspectj.lang.reflect.MethodSignature signature = (org.aspectj.lang.reflect.MethodSignature) joinPoint.getSignature();
    //System.out.println("MethodSignature:"+ signature );
    java.lang.reflect.Method method = signature.getMethod();
    
    // HttpComponentsClientHttpRequestFactory - method.getClass()
    // AnnotationFilter JAVA_LANG_ANNOTATION_FILTER = AnnotationFilter.packages("java.lang.annotation")
    
    //@org.springframework.web.bind.annotation.RequestMapping(path=[], headers=[], method=[GET], name=, produces=[], params=[], value=[compensation/ratecard/{planId}], consumes=[])
    Annotation[] declaredAnnotations = method.getDeclaredAnnotations();
    for (Annotation annotation : declaredAnnotations) {
      System.out.println("Method DeclaredAnnotations:"+annotation.toString());
      //@org.springframework.security.access.prepost.PreAuthorize(value=hasPermission('/commissionrun/view', 'Feature Access'))
      //@org.springframework.web.bind.annotation.RequestMapping(path=[], headers=[], method=[GET], name=, produces=[], params=[], value=[commissionrundetails/{periodName}], consumes=[])
      
      if (annotation instanceof org.springframework.web.bind.annotation.RequestMapping) { 
        org.springframework.web.bind.annotation.RequestMapping requestParam = (RequestMapping) annotation;
        //org.springframework.web.bind.annotation.RequestMapping requestParam = AnnotationUtils.findAnnotation(method, org.springframework.web.bind.annotation.RequestMapping.class);
        System.out.println("Annotation - RequestMapping - name:val = " + requestParam.name() + " : " + requestParam.value());
        printRequestMappingParam(requestParam);
      }
    }
    
/*
 * it's important to note that @QueryParam is not a Spring annotation; it's typically used in JAX-RS (Java API for RESTful Web Services).
 * In Spring, query parameters are usually handled using @RequestParam. Below is an example of a Spring Rest API method that accepts 
 * @PathVariable, @RequestParam, and a query parameter (assuming it as @RequestParam): // @javax.ws.rs.QueryParam
 */
    Annotation[] annotationsOnMethod = method.getAnnotations();
    for (Annotation annotation : annotationsOnMethod) {
      System.out.println("Method annotationsOnMethod:"+annotation.toString());
    }
//    if (annotation instanceof org.springframework.web.bind.annotation.PathVariable) {// @PathVariable
//      org.springframework.web.bind.annotation.PathVariable pathVar = (PathVariable) annotation;
//      //org.springframework.web.bind.annotation.PathVariable pathVariable = AnnotationUtils.findAnnotation(method, org.springframework.web.bind.annotation.PathVariable.class);
//      System.out.println("Annotation - PathVariable - name:val = " + pathVar.name() + " : " + pathVar.value());
//    }
//    //Key: interface org.springframework.web.bind.annotation.RequestMapping
//    //Value: @org.springframework.web.bind.annotation.RequestMapping(path=[], headers=[], method=[POST], name=, produces=[], params=[], value=[organizationalUnit], consumes=[])
//    if (annotation instanceof org.springframework.web.bind.annotation.RequestParam) { // @javax.ws.rs.QueryParam
//      org.springframework.web.bind.annotation.RequestParam requestPar = (RequestParam) annotation;
//      System.out.println("Annotation - RequestParam - name:val = " + requestPar.name() + " : " + requestPar.value());
//    }
System.out.println("----- logDetails -----");
  }



  private void logRequestDetails(ProceedingJoinPoint joinPoint) throws IOException {
    ServletRequestAttributes attributes = (ServletRequestAttributes) RequestContextHolder.getRequestAttributes();
    if (attributes != null) {
      HttpServletRequest request = attributes.getRequest();

      // Log request method, URI, headers, query parameters, and request body
      System.out.println("Request Method: " + request.getMethod());
      System.out.println("Request URI: " + request.getRequestURI());
      System.out.println("Request Headers: " + getRequestHeaders(request));
      
      System.out.println("Query String: " + request.getQueryString()); // regionCode=TMPL
      System.out.println("Query Parameters: " + getRequestParameters(request)); // {regionCode=[TMPL]} = /commissionrundetails/202310?regionCode=TMPL
       
      // Log request body in JSON format
      if (request.getInputStream() != null) {
        // Handle the HttpServletRequest
        
        ServletInputStream inputStream = request.getInputStream();
        InputStreamReader inputStreamReader = new InputStreamReader(inputStream, StandardCharsets.UTF_8);
        BufferedReader bufferedReader = new BufferedReader(inputStreamReader);
        Stream<String> lines = bufferedReader.lines();
        Optional<String> reduce = lines.reduce(String::concat);
        if (reduce.isPresent()) { // NoSuchElementException: No value present at java.util.Optional.get(Optional.java:135)
          String requestBody = reduce.get();
          System.out.println("HttpServletRequest Body String: " + requestBody );
          try {
            ObjectMapper objectMapper = new ObjectMapper();
            JsonNode requestBodyJson = objectMapper.valueToTree(requestBody);
            System.out.println("HttpServletRequest Body JSON Node: " + requestBodyJson);
          } catch (Exception e) {
            System.err.println("Error parsing request body: " + e.getMessage());
          }
        }
      }
    }
  }

  private void logResponseDetails(Object result, long executionTime) {
    // Log response details
    System.out.println("Response: " + result);
    System.out.println("Execution Time: " + executionTime + " ms");
  }

  private Map<String, String> getRequestHeaders(HttpServletRequest request) {
    return Collections.list(request.getHeaderNames())
        .stream()
        .collect(Collectors.toMap(name -> name, request::getHeader));
  }

  private Map<Object, Object> getRequestParameters(HttpServletRequest request) {
    return request.getParameterMap()
        .entrySet()
        .stream()
        .collect(Collectors.toMap(Map.Entry::getKey, entry -> Arrays.toString(entry.getValue())));
  }
}
```

</details>

----

<table ><tbody ><tr></tr><tr><td><details ><summary>🧩 <h6>Coordinating Multiple Ordered Aspects in Spring with Shared Context</h6>

🔄 Execution Flow (Example)
If a method is annotated with a pointcut matching both aspects:

```sql
HTTP Request Thread:
 └──> EndpointTimeAspect (Order 1)
       └──> Sets enabled = true
       └──> Proceeds
             └──> AroundMethodAspect (Order 2)
                   └──> Checks enabled
                   └──> Executes conditional logic
             └──> Controller Method
       └──> Finally block: enabled.remove()
```

</summary><hr>

In a Spring application, you may want to define multiple aspects where:

 * One aspect (e.g. Order1) runs first and sets some context.
 * Another aspect (e.g. Order2) executes after, and its logic depends on the context set by the first.

To achieve this safely and concurrently, especially in a multi-threaded environment like a web application, follow this approach.

🛠️ **Core Concepts**

Concept | Description
-- | --
@Aspect | Marks a class as an Aspect (AOP component).
@Order | Determines the execution order of aspects. Lower values execute earlier.
ThreadLocal<T> | Stores thread-confined values. Each thread has its own isolated variable.
finally { remove(); } | Ensures proper cleanup to avoid memory leaks in thread pools.

> Aspect 1 – Marks execution as "enabled" for downstream aspects

```java
@Aspect @Order(1) // This aspect executes before others with a higher order
@Component
@EnableAspectJAutoProxy
public class EndpointTimeAspect {
  // Thread-local flag to be used by downstream aspects
  public static final ThreadLocal<Boolean> reqTriggered = ThreadLocal.withInitial(() -> false);
  
  @Around("@annotation(org.springframework.web.bind.annotation.RequestMapping) " + //@RequestMapping(method = RequestMethod.GET)
      "|| @annotation(org.springframework.web.bind.annotation.GetMapping)" +
      "|| @annotation(org.springframework.web.bind.annotation.PostMapping)" +  // @PostMapping(value = "")
      "|| @annotation(org.springframework.web.bind.annotation.PathVariable)" +
      "|| @annotation(org.springframework.web.bind.annotation.PutMapping)" +
      "|| @annotation(org.springframework.web.bind.annotation.DeleteMapping)"
      )
  public Object logExecutionTime(ProceedingJoinPoint joinPoint) throws Throwable {
    reqTriggered.set(true); // Enable the downstream aspect
    
    Object result = null;
    try {
      org.springframework.util.StopWatch sw = new org.springframework.util.StopWatch();
      sw.start("logExecutionTime:");
      
      result = joinPoint.proceed();
      
      sw.stop();
      long timeTaken = sw.getTaskInfo()[0].getTimeMillis();
      
      org.aspectj.lang.reflect.MethodSignature signature = (org.aspectj.lang.reflect.MethodSignature) joinPoint.getSignature();
      java.lang.reflect.Method method = signature.getMethod();
      
      RequestMapping ann = AnnotationUtils.findAnnotation(method, RequestMapping.class);
      String[] value = ann.value();
      String path = "";
      for (String string : value) {
        path += string;
      }
      
      System.out.println("["+ signature +"], Time taken for endpoint [ " +path +" ] : " + timeTaken + " ms");
      
    } finally {
      reqTriggered.remove(); // IMPORTANT: Avoid memory leaks
    }
    return result;
  }
}
```
> Aspect 2 – Executes conditionally based on Aspect 1

```java
@Aspect @Order(2) // Executes after EndpointTimeAspect
@Component
public class AroundMethodAspect {
  private static final Logger logger = LoggerFactory.getLogger(PerformanceLoggingAspect.class);
  
  @Value("${performance.logging.enabled:true}")
  private boolean enabled;
  
  @Around("execution(* com.github.yash777.*..impl..*.*(..))")
  public Object logConditionalLogic(final ProceedingJoinPoint joinPoint) throws Throwable {
    if (!EndpointTimeAspect.reqTriggered.get()) {
      // Skip this logic if not enabled by the previous aspect
      return joinPoint.proceed();
    }
    
    if (!enabled) {
      return joinPoint.proceed();
    }
    
    MethodSignature methodSignature = (MethodSignature) joinPoint.getSignature();
    String className = methodSignature.getDeclaringType().getSimpleName();
    String methodName = methodSignature.getName();
    
    logger.info("Start Execution of {}.{}", className, methodName);
    
    long start = System.currentTimeMillis();
    Object result = joinPoint.proceed();
    long elapsed = System.currentTimeMillis() - start;
    
    logger.info("End Execution of {}.{} :: {} ms", className, methodName, elapsed);
    return result;
  }
}
```

✅ Key Notes

 * `ThreadLocal` makes it thread-safe and **request-isolated** — each incoming request thread gets its own copy of the enabled flag.
 * `Static ThreadLocal` is safe if used correctly (with `.remove()`).
 * `@Order` is essential to enforce execution precedence of aspects.



🧪 **Test Scenarios**

Scenario | Expected Behavior
-- | --
Multiple concurrent requests | Each has its own isolated ThreadLocal state
Only Aspect 1 matches pointcut | Aspect 1 runs; Aspect 2 skips due to !enabled
Aspect 2 runs without Aspect 1 | Conditional logic is skipped (safety guard)

✅ Why ThreadLocal Works Safely with Concurrent Requests

 * ThreadLocal is specifically designed to store thread-confined data.
 * Even though enabled is static, each thread (i.e., each request in a web app) gets its own isolated value.

So, for example:

Request | Thread | `enabled.get()` value
-- | -- | --
Req 1 | T1 | true or false (isolated)
Req 2 | T2 | true or false (independent)


</details></td></tr></tbody>
</table>

----

<table ><tbody ><tr></tr><tr><td><details ><summary>🧩 <h6>Aspect for Capturing HTTP Requests, Responses, Controller Metadata, and Execution Time</h6>

> Captures full details of incoming HTTP requests and outgoing responses, including controller class, method, query parameters, request body, and execution time. Useful for debugging, auditing, and performance analysis.
```yml
===== Endpoint Execution Trace =====
  → Controller: com.example.controller.MyController
  → Method: createSomething()
  → HTTP Method: POST
  → URL: /api/v1/create
  → Request Body: {...}
  → Response: {...}
  → Duration: 42 ms
====================================
```

⚠️ Spring-managed web application context. `ServletRequestAttributes attributes = (ServletRequestAttributes) RequestContextHolder.getRequestAttributes();`

 * **RequestContextHolder** holds request-related context using **ThreadLocal**.
 * `getRequestAttributes()` returns a RequestAttributes object (often cast to `ServletRequestAttributes` in web apps).
 * This allows you to access HttpServletRequest from anywhere Spring manages (like AOP, services, etc.).
 * This only works inside a web request context — i.e., during an actual HTTP request.
 * If used outside a controller (like in async threads, schedulers), it may return null.


📝 Notes:
 * For actual raw body content (e.g., JSON string), you’d need a filter or interceptor with **HttpServletRequestWrapper** because body content is consumed only once by default in servlets.
 * To display request and response body used Jackson's ObjectMapper:
    * ✅ Minify (compact) JSON
    * ✅ Beautify (pretty print) JSON
 * If your controller returns raw strings (e.g., "Hello World"), it will log that as plain text.
 * If response is complex (like ResponseEntity), you might need to handle that explicitly.

</summary>

To inspect a request URL in an AOP `@Around` advice using Spring AOP and check if it contains `/epretroactive/` or `/commissionrun/`, you can follow this approach. The key is to get the current HttpServletRequest inside the advice method and then inspect the URL.

> ⚠️ Raw body capture requires wrapping HttpServletRequest because the stream can only be read once. This version assumes you're using a `Filter` or `HttpServletRequestWrapper` to cache the body (shown below).

✅ 1. 📌 ApiLoggingAspect : For API-focused projects, logs all inbound/outbound traffic

```java
import org.springframework.web.context.request.RequestContextHolder;
import org.springframework.web.context.request.ServletRequestAttributes;

import com.fasterxml.jackson.databind.ObjectMapper;

@Aspect @Order(1) // This aspect executes before others with a higher order
@Component
@EnableAspectJAutoProxy
public class ApiLoggingAspect {
  // Thread-local flag to be used by downstream aspects
  public static final ThreadLocal<Boolean> reqTriggered = ThreadLocal.withInitial(() -> false);
  private final ObjectMapper objectMapper = new ObjectMapper();
  
  @Around("@annotation(org.springframework.web.bind.annotation.RequestMapping) " +
      "|| @annotation(org.springframework.web.bind.annotation.GetMapping)" +
      "|| @annotation(org.springframework.web.bind.annotation.PostMapping)" +
      "|| @annotation(org.springframework.web.bind.annotation.PathVariable)" +
      "|| @annotation(org.springframework.web.bind.annotation.PutMapping)" +
      "|| @annotation(org.springframework.web.bind.annotation.DeleteMapping)"
      )
  public Object logExecutionTime(ProceedingJoinPoint joinPoint) throws Throwable {
    long startTime = System.currentTimeMillis();
    String threadName = Thread.currentThread().getName();
    
    ServletRequestAttributes attributes = (ServletRequestAttributes) RequestContextHolder.getRequestAttributes();
    if (attributes != null) {
      HttpServletRequest request = attributes.getRequest();
      
      String method = request.getMethod();
      String url = request.getRequestURL().toString();
      String queryString = request.getQueryString();
      String fullUrl = url + (queryString != null ? "?" + queryString : "");
      
      String className = joinPoint.getSignature().getDeclaringTypeName();
      String methodName = joinPoint.getSignature().getName();
      
      System.out.println("--------------------------------------------------");
      System.out.println("Thread: " + threadName);
      System.out.println("Start Time: " + startTime);
      System.out.println("Handler: " + className + "#" + methodName);
      System.out.println("HTTP Method: " + method);
      System.out.println("Request URL: " + fullUrl);
      
      if (url.contains("/epretroactive/") || url.contains("/commissionrun/")) {
        System.out.println("Matched path: " + url);
        reqTriggered.set(true); // Enable the downstream aspect
      }
      
      // Print Query Parameters
      Map<String, String> queryParams = new HashMap<>();
      Enumeration<String> paramNames = request.getParameterNames();
      while (paramNames.hasMoreElements()) {
        String param = paramNames.nextElement();
        queryParams.put(param, request.getParameter(param));
      }
      if (!queryParams.isEmpty()) {
        System.out.println("Query Parameters: " + objectMapper.writeValueAsString(queryParams));
      }
      
      // Raw JSON body for POST/PUT/DELETE
      if ("POST".equalsIgnoreCase(method) || "PUT".equalsIgnoreCase(method) || "DELETE".equalsIgnoreCase(method)) {
        String rawBody = (String) request.getAttribute("cachedRequestBody");
        if (rawBody != null && !rawBody.isBlank()) {
          printJSON(rawBody.toString());
        } else {
          System.out.println("Request Body: [Empty or missing]");
        }
      }
    }
    
    Object result;
    try {
      // ---- Proceed and capture response ----
      result = joinPoint.proceed();
      
      // ---- Log Response ----
      if (result != null) {
        printJSON(result.toString());
      } else {
        System.out.println("Response Body: [null]");
      }
    } finally {
      long endTime = System.currentTimeMillis();
      System.out.println("End Time: " + endTime);
      System.out.println("Thread: " + threadName + " | Duration: " + (endTime - startTime) + " ms");
      System.out.println("--------------------------------------------------");
      
      reqTriggered.remove(); // IMPORTANT: Avoid memory leaks
    }
    
    return result;
  }
  
  
  private void printJSON(String rawBody) {
    if (isJsonString(rawBody)) {
      try {
        Object json = objectMapper.readValue(rawBody, Object.class);
        
        // Minified JSON
        String minifiedJson = objectMapper.writeValueAsString(json);
        System.out.println("Minified JSON Body: " + minifiedJson);
        
        // Beautified JSON
        String prettyJson = objectMapper.writerWithDefaultPrettyPrinter().writeValueAsString(json);
        System.out.println("Beautified JSON Body:\n" + prettyJson);
      } catch (Exception e) {
        System.out.println("Failed to parse JSON body: " + rawBody);
      }
    } else {
      System.out.println("Raw Body (Non-JSON): " + rawBody);
    }
  }
  private boolean isJsonString(String input) {
    input = input.trim();
    if ((input.startsWith("{") && input.endsWith("}")) || (input.startsWith("[") && input.endsWith("]"))) {
      try {
        objectMapper.readTree(input);
        return true;
      } catch (Exception e) {
        return false;
      }
    }
    return false;
  }
}
```

✅ 2. CachedBodyHttpServletRequest – Wrapper to Cache Body

To read the request body multiple times (e.g., in AOP), you must wrap the request with a caching mechanism.

```java
public class CachedBodyHttpServletRequest extends HttpServletRequestWrapper {
  
  private final byte[] cachedBody;
  
  public CachedBodyHttpServletRequest(HttpServletRequest request) throws IOException {
    super(request);
    InputStream requestInputStream = request.getInputStream();
    this.cachedBody = requestInputStream.readAllBytes();
  }
  
  @Override
  public ServletInputStream getInputStream() {
    return new CachedServletInputStream(this.cachedBody);
  }
  
  @Override
  public BufferedReader getReader() {
    return new BufferedReader(new InputStreamReader(getInputStream()));
  }
  
  public String getCachedBodyAsString() {
    return new String(this.cachedBody);
  }
  
  private static class CachedServletInputStream extends ServletInputStream {
    private final ByteArrayInputStream buffer;
    
    public CachedServletInputStream(byte[] body) {
      this.buffer = new ByteArrayInputStream(body);
    }
    
    @Override
    public boolean isFinished() {
      return buffer.available() == 0;
    }
    
    @Override
    public boolean isReady() {
      return true;
    }
    
    @Override
    public void setReadListener(ReadListener readListener) {
    }
    
    @Override
    public int read() {
      return buffer.read();
    }
  }
}
```

✅ 3. Filter to Wrap Incoming Requests

Register a filter that replaces the request with the wrapper:

```java
@Component
public class CachedBodyFilter implements Filter {
  
  @Override
  public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
      throws IOException, ServletException {
    if (request instanceof HttpServletRequest httpRequest) {
      CachedBodyHttpServletRequest wrappedRequest = new CachedBodyHttpServletRequest(httpRequest);
      wrappedRequest.setAttribute("cachedRequestBody", wrappedRequest.getCachedBodyAsString());
      chain.doFilter(wrappedRequest, response);
    } else {
      chain.doFilter(request, response);
    }
  }
}
```

</details></td></tr></tbody>
</table>

----

<table ><tbody ><tr></tr><tr><td><details ><summary>🧩 <h6>Aspect for Capturing HTTP Requests, Responses, Controller Metadata, and Execution Time</h6>

> Captures full details of incoming HTTP requests and outgoing responses, including controller class, method, query parameters, request body, and execution time. Useful for debugging, auditing, and performance analysis.
```yml
===== Endpoint Execution Trace ===== Thread: http-nio-8080-exec-1
  → Controller: com.example.controller.MyController
  → Method: createSomething(param1=123, param2=abc)
  → HTTP Method: POST
  → URL: http://localhost:8080/myworld/api/v1/create?region=TMPL
  → Query Parameters:
     - region: TMPL
  → Headers:
     - Content-Type: application/json
     - User-Agent: PostmanRuntime/7.32.2
  → Cookies:
     - sessionId: abc123xyz
  → Request Body Minified: {"id":123,"name":"John"}
  → Response: {"status":"success","message":"Created"}
  → Duration: 42 ms
====================================
```


</summary>

```java
@Aspect
@Component
@EnableAspectJAutoProxy
public class EndpointMonitorAspect {
  
  private final ObjectMapper objectMapper = new ObjectMapper();
  
  @Around("@annotation(org.springframework.web.bind.annotation.RequestMapping) " +
      "|| @annotation(org.springframework.web.bind.annotation.GetMapping)" +
      "|| @annotation(org.springframework.web.bind.annotation.PostMapping)" +
      "|| @annotation(org.springframework.web.bind.annotation.PathVariable)" +
      "|| @annotation(org.springframework.web.bind.annotation.PutMapping)" +
      "|| @annotation(org.springframework.web.bind.annotation.DeleteMapping)"
      )
  //@Around("execution(* com.yourpackage.controller..*(..))")
  public Object logEndpointExecution(ProceedingJoinPoint joinPoint) throws Throwable {
    long startTime = System.currentTimeMillis();
    String threadName = Thread.currentThread().getName();
    
    ServletRequestAttributes attributes = (ServletRequestAttributes) RequestContextHolder.getRequestAttributes();
    HttpServletRequest request = attributes != null ? attributes.getRequest() : null;
    
    MethodSignature methodSignature = (MethodSignature) joinPoint.getSignature();
    String className = methodSignature.getDeclaringType().getName();
    String methodName = methodSignature.getName();
    String[] paramNames = methodSignature.getParameterNames();
    Object[] paramValues = joinPoint.getArgs();
    
    StringBuilder methodParams = new StringBuilder();
    IntStream.range(0, paramNames.length).forEach(i -> {
      methodParams.append(paramNames[i]).append("=");
      methodParams.append(paramValues[i]);
      if (i < paramNames.length - 1) methodParams.append(", ");
    });
    
    Object response = null;
    Throwable error = null;
    
    try {
      response = joinPoint.proceed();
      return response;
    } catch (Throwable ex) {
      error = ex;
      throw ex;
    } finally {
      long duration = System.currentTimeMillis() - startTime;
      
      System.out.println("===== Endpoint Execution Trace ===== Thread: " + threadName);
      System.out.println("  → Controller: " + className);
      System.out.println("  → Method: " + methodName + "(" + methodParams + ")");
      
      if (request != null) {
        System.out.println("  → HTTP Method: " + request.getMethod());
        System.out.println("  → URL: " + request.getRequestURL() +
            (request.getQueryString() != null ? "?" + request.getQueryString() : ""));
        
        // Query parameters
        Enumeration<String> paramNamesEnum = request.getParameterNames();
        if (paramNamesEnum.hasMoreElements()) {
          System.out.println("  → Query Parameters:");
          while (paramNamesEnum.hasMoreElements()) {
            String name = paramNamesEnum.nextElement();
            System.out.println("     - " + name + ": " + request.getParameter(name));
          }
        }
        
        // Headers
        Enumeration<String> headerNames = request.getHeaderNames();
        if (headerNames.hasMoreElements()) {
          System.out.println("  → Headers:");
          while (headerNames.hasMoreElements()) {
            String header = headerNames.nextElement();
            System.out.println("     - " + header + ": " + request.getHeader(header));
          }
        }
        
        // Cookies
        Cookie[] cookies = request.getCookies();
        if (cookies != null && cookies.length > 0) {
          System.out.println("  → Cookies:");
          for (Cookie cookie : cookies) {
            System.out.println("     - " + cookie.getName() + ": " + cookie.getValue());
          }
        }
        
        // Request body (cached from filter)
        String rawBody = (String) request.getAttribute("cachedRequestBody");
        if (rawBody != null && !rawBody.isBlank()) {
          if (isJsonString(rawBody)) {
            String minified = objectMapper.writeValueAsString(
                objectMapper.readValue(rawBody, Object.class));
            System.out.println("  → Request Body Minified: " + minified);
          } else {
            System.out.println("  → Request Body: " + rawBody);
          }
        }
      }
      
      // Response
      if (response != null) {
        if (isJsonString(response.toString())) {
          String minified = objectMapper.writeValueAsString(
              objectMapper.readValue(response.toString(), Object.class));
          System.out.println("  → Response: " + minified);
        } else {
          System.out.println("  → Response: " + response);
        }
      } else if (error != null) {
        System.out.println("  → Response: Exception - " + error.getClass().getSimpleName() + ": " + error.getMessage());
      } else {
        System.out.println("  → Response: null");
      }
      
      System.out.println("  → Duration: " + duration + " ms");
      System.out.println("====================================");
    }
  }
  
  private boolean isJsonString(String input) {
    input = input.trim();
    if ((input.startsWith("{") && input.endsWith("}")) || (input.startsWith("[") && input.endsWith("]"))) {
      try {
        objectMapper.readTree(input);
        return true;
      } catch (Exception e) {
        return false;
      }
    }
    return false;
  }
}
```

</details></td></tr></tbody>
</table>

----