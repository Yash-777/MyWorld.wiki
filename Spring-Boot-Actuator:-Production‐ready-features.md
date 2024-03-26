#### [Spring Boot Actuator: Production-ready features](https://docs.spring.io/spring-boot/docs/2.0.0.RC1/reference/html/production-ready-endpoints.html)

 * **Add Dependencies**: In your Maven configuration, include the following dependencies:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId> <!-- Required for HTTP exposure -->
</dependency>
```

The spring-boot-starter-actuator provides the actuator functionality, and spring-boot-starter-web exposes endpoints via HTTP.

 * **Exposing Endpoints**:

Enabling Actuator health endpoint mapped to a URL (/actuator/health) 

```
# EndpointLinksResolver        : Exposing 1 endpoint(s) beneath base path '/actuator'
management.endpoints.web.base-path=/actuator

To expose all endpoints (except /shutdown), add the following to your application.properties:
# EndpointLinksResolver        : Exposing 14 endpoint(s) beneath base path '/actuator'
#management.endpoints.web.exposure.include=*
```

 Now you can access endpoints at /actuator (e.g., /actuator/health, 

The HTTP status code in the response reflects the overall health status (for example, UP maps to 200, while OUT_OF_SERVICE and DOWN map to 503). You might also want to register custom status mappings if you access the health endpoint over HTTP. For example, the following property maps FATAL to 503 (service unavailable)

> 503 Service Unavailable: When the health status is OUT_OF_SERVICE or DOWN. `Resource exhaustion scenario` [spring boot configuration](https://stackoverflow.com/a/56125838/5081877)

```properties
# This property limits the maximum number of connections that Tomcat will accept simultaneously.
server.tomcat.max-connections=10
```