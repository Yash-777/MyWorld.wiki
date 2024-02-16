
#### [Aspect Oriented Programming with Spring](https://docs.spring.io/spring-framework/docs/4.3.15.RELEASE/spring-framework-reference/html/aop.html)

> Enabling `@AspectJ` Support with Java configuration

To enable `@AspectJ` support with Java `@Configuration` add the `@EnableAspectJAutoProxy` annotation:

```java
@Configuration
@EnableAspectJAutoProxy
public class AppConfig {

}
```