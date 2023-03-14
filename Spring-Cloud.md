#### Spring Cloud <sup>[3.1.7 VMWare Tanzu](https://spring.io/projects/spring-cloud)</sup>

Spring Cloud provides tools for developers to quickly build some of the common patterns in distributed systems (e.g. configuration management, service discovery, circuit breakers, intelligent routing, micro-proxy, control bus, one-time tokens, global locks, leadership election, distributed sessions, cluster state).

----

#### Spring Cloud Sleuth (Logs Monitoring/Tracing) <sup>[`2.0.x`](https://cloud.spring.io/spring-cloud-sleuth/2.0.x/multi/multi__introduction.html) [`2.2.0 pivotal`](https://cloud.spring.io/spring-cloud-static/spring-cloud-sleuth/2.2.0.M1/), [`2.2.9`](https://docs.spring.io/spring-cloud-sleuth/docs/2.2.9.BUILD-SNAPSHOT/reference/html/), [`3.1.7 VMWare Tanzu`](https://spring.io/projects/spring-cloud-sleuth), [`current-SNAPSHOT`](https://docs.spring.io/spring-cloud-sleuth/docs/current-SNAPSHOT/reference/html/using.html#using)</sup>

Spring Cloud Sleuth implements a distributed tracing solution for Spring Cloud. Spring Cloud Sleuth provides Spring Boot auto-configuration for distributed tracing.

> [Span Lifecycle with Spring Cloud Sleuth’s API](https://docs.spring.io/spring-cloud-sleuth/docs/current-SNAPSHOT/reference/html/using.html#using-span-lifecycle)

Spring Cloud Sleuth Core in its api module contains all necessary interfaces to be implemented by a tracer. The project comes with OpenZipkin Brave implementation. You can check how the tracers are bridged to the Sleuth’s API by looking at the org.springframework.cloud.sleuth.brave.bridge.

The most commonly used interfaces are: (ID's are unique with 64-bit)

 * `org.springframework.cloud.sleuth.Tracer` - Using a tracer, you can create a root span capturing the critical path of a request.
 * `org.springframework.cloud.sleuth.Span` - Span is a single unit of work that needs to be started and stopped. Contains timing information and events and tags.

You can also use your tracer implementation’s API directly.

Let’s look at the following Span lifecycle actions.

 * [start](https://docs.spring.io/spring-cloud-sleuth/docs/current-SNAPSHOT/reference/html/using.html#using-creating-and-ending-spans): When you start a span, its name is assigned and the start timestamp is recorded.
 * [end](https://docs.spring.io/spring-cloud-sleuth/docs/current-SNAPSHOT/reference/html/using.html#using-creating-and-ending-spans): The span gets finished (the end time of the span is recorded) and, if the span is sampled, it is eligible for collection (e.g. to Zipkin).
 * [continue](https://docs.spring.io/spring-cloud-sleuth/docs/current-SNAPSHOT/reference/html/using.html#using-continuing-spans): The span gets continued e.g. in another thread.
 * [create with explicit parent](https://docs.spring.io/spring-cloud-sleuth/docs/current-SNAPSHOT/reference/html/using.html#using-creating-spans-with-explicit-parent): You can create a new span and set an explicit parent for it.

**Trace**: A set of spans forming a tree-like structure. For example, if you run a distributed big-data store, a trace might be formed by a PUT request.

**Annotation**: Used to record the existence of an event in time. With [Brave](https://github.com/openzipkin/brave) instrumentation, we no longer need to set special events for [Zipkin](https://zipkin.io/) to understand who the client and server are, where the request started, and where it ended. For learning purposes, however, we mark these events to highlight what kind of an action took place.

 * **cs**: Client Sent. The client has made a request. This annotation indicates the start of the span.
 * **sr**: Server Received: The server side got the request and started processing it. Subtracting the cs timestamp from this timestamp reveals the network latency.
 * **ss**: Server Sent. Annotated upon completion of request processing (when the response got sent back to the client). Subtracting the sr timestamp from this timestamp reveals the time needed by the server side to process the request.
 * **cr**: Client Received. Signifies the end of the span. The client has successfully received the response from the server side. Subtracting the cs timestamp from this timestamp reveals the whole time needed by the client to receive the response from the server.

The following image shows how **Span** and **Trace** look in a system, together with the Zipkin annotations:

![image](https://user-images.githubusercontent.com/17373064/224972241-5e490e5b-4fc5-4296-88fb-0c6201a22b36.png)



If you are using Feign from Spring Cloud Netflix, tracing information will also be added to those requests. In addition Zuul from Spring Cloud Netflix will also forward along the trace and span headers through the proxy to other services.



 * Monolith application <sup>[baeldung.com](https://www.baeldung.com/spring-cloud-sleuth-single-application)</sup>: Internal service to service call's create new span id.

 * Tracing In Microservices
 
Migrations Sleuth (3.0.0-M6)

| Support Removed | Please use |
| :-- | :-- |
| Ribbon | Spring Cloud LoadBalancer |
| Hystrix | Spring Cloud CircuitBreaker |

> [Log correlation](https://cloud.spring.io/spring-cloud-static/spring-cloud-sleuth/2.2.0.M1/#_log_correlation)/[integration](https://docs.spring.io/spring-cloud-sleuth/docs/current-SNAPSHOT/reference/html/project-features.html#features-log-integration)

When using grep to read the logs of those four applications by scanning for a trace ID equal to (for example) 2485ec27856c56f4, you get output resembling the following:

Sleuth configures the logging context with variables including the service name (%{spring.zipkin.service.name} or %{spring.application.name} if the previous one was not set), span ID (%{spanId}) and the trace ID (%{traceId}). These help you connect logs with distributed traces and allow you choice in what tools you use to troubleshoot your services.

```log
service1.log:2016-02-26 11:15:47.561  INFO [service1,2485ec27856c56f4,2485ec27856c56f4,true] 68058 --- [nio-8081-exec-1] i.s.c.sleuth.docs.service1.Application   : Hello from service1. Calling service2
service2.log:2016-02-26 11:15:47.710  INFO [service2,2485ec27856c56f4,9aa10ee6fbde75fa,true] 68059 --- [nio-8082-exec-1] i.s.c.sleuth.docs.service2.Application   : Hello from service2. Calling service3 and then service4
service3.log:2016-02-26 11:15:47.895  INFO [service3,2485ec27856c56f4,1210be13194bfe5,true] 68060 --- [nio-8083-exec-1] i.s.c.sleuth.docs.service3.Application   : Hello from service3
service2.log:2016-02-26 11:15:47.924  INFO [service2,2485ec27856c56f4,9aa10ee6fbde75fa,true] 68059 --- [nio-8082-exec-1] i.s.c.sleuth.docs.service2.Application   : Got response from service3 [Hello from service3]
service4.log:2016-02-26 11:15:48.134  INFO [service4,2485ec27856c56f4,1b1845262ffba49d,true] 68061 --- [nio-8084-exec-1] i.s.c.sleuth.docs.service4.Application   : Hello from service4
service2.log:2016-02-26 11:15:48.156  INFO [service2,2485ec27856c56f4,9aa10ee6fbde75fa,true] 68059 --- [nio-8082-exec-1] i.s.c.sleuth.docs.service2.Application   : Got response from service4 [Hello from service4]
service1.log:2016-02-26 11:15:48.182  INFO [service1,2485ec27856c56f4,2485ec27856c56f4,true] 68058 --- [nio-8081-exec-1] i.s.c.sleuth.docs.service1.Application   : Got response from service2 [Hello from service2, response from service3 [Hello from service3] and from service4 [Hello from service4]]
```

If you use a log aggregating tool (such as [Kibana](https://www.elastic.co/products/kibana), [Splunk](https://www.splunk.com/), and others), you can order the events that took place. An example from Kibana would resemble the following image:

| Kibana |
| :-- |
| ![image](https://user-images.githubusercontent.com/17373064/224981685-18c242a7-cf12-49f2-b8a9-827ed8d5765e.png) |


#### [Sleuth with Zipkin via HTTP](https://cloud.spring.io/spring-cloud-static/spring-cloud-sleuth/2.2.0.M1/#_sleuth_with_zipkin_via_http)

If you want both **Sleuth** and **Zipkin**, add the `spring-cloud-starter-zipkin` dependency.

All this additional information in your logs is great but making sense of it all can be quite cumbersome. Using something like the ELK stack to collect and analyze the logs from your microservices can be quite helpful. By using the trace id you can easily search across all the collected logs and see how the request passed from one microservice to the next.


We can use Zipkin to collect the tracing information from our simple example above. Go to start.spring.io and create a new Boot project that has the Zipkin UI and Zipkin Server dependencies. In the application properties file for this new project set server.port to 9411. If you start this application and head to http://localhost:9411 you will see the Zipkin UI. Of course there aren’t any applications sending information to the Zipkin server so there is nothing to show.

> Distributed Tracing with Zipkin

When you pick a particular trace, you see merged spans. That means that, if there were two spans sent to Zipkin with Server Received and Server Sent or Client Received and Client Sent annotations, they are presented as a single span.

|  |
| :-- |
| This example has seven spans. If you go to traces in Zipkin, you can see this number in the second trace, as shown in the following image |
| ![image](https://user-images.githubusercontent.com/17373064/224976133-d64fdaec-7d29-439a-83c7-ddcbd86f6c69.png) |
| However, if you pick a particular trace, you can see four spans, as shown in the following image |
| ![image](https://user-images.githubusercontent.com/17373064/224976443-3d22df77-5458-4539-934b-76fbecfb82b0.png) |
| Zipkin lets you visualize errors in your trace. When an exception was thrown and was not caught, we set proper tags on the span, which Zipkin can then properly colorize. You could see in the list of traces one trace that is red. That appears because an exception was thrown. |
| ![image](https://user-images.githubusercontent.com/17373064/224976702-f238aadb-32aa-4485-99b0-c420a3c8ce92.png) |

> Distributed Tracing with Brave

Starting with version 2.0.0, Spring Cloud Sleuth uses [Brave](https://github.com/openzipkin/brave) as the tracing library. Consequently, Sleuth no longer takes care of storing the context but delegates that work to Brave.

Due to the fact that Sleuth had different naming and tagging conventions than Brave, we decided to follow Brave’s conventions from now on. However, if you want to use the legacy Sleuth approaches, you can set the **`spring.sleuth.http.legacy.enabled property to true`**.


-----






