
#### Spring Framework & Spring Boot

**Spring Framework**: A massive, powerful toolbox (framework) used to build Java applications. It provides features like **Dependency Injection (DI)** and **Inversion of Control (IoC)**, but it requires you to set everything up manually.

**Spring Boot**: An extension of Spring that makes it easy to create "stand-alone, production-grade" applications. It takes away the headache of manual configuration.

| Spring Framework (Control)                        | Spring Boot (Speed)
|  :--                                              | :--
| 👉 Core framework for building Java applications  | 👉 Built on top of Spring 
| Requires **manual configuration**                     | **Auto-configuration**
| Needs XML / Java config                           | Minimal configuration
| No embedded server                                | Embedded server (Tomcat/Jetty)
| More **boilerplate code**                             | Very less
|                                                   | Production-ready features (Actuator)
| Full control, but slower setup                    | Faster development

Spring Boot simplifies Spring by providing auto-configuration, embedded servers, and faster application setup.

#### [Using the @SpringBootApplication Annotation](https://docs.spring.io/spring-boot/reference/using/auto-configuration.html) 

**@SpringBootApplication** annotation serves as the entry point for an application : This is a convenience annotation that is equivalent to declaring **@SpringBootConfiguration**, **@EnableAutoConfiguration**, and **@ComponentScan**. It enables `auto-configuration`, `component scanning`, and `Java-based configuration` in a single annotation.

<details><summary>Source Code</summary>

```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Inherited
@SpringBootConfiguration
@EnableAutoConfiguration
@ComponentScan(excludeFilters = { @Filter(type = FilterType.CUSTOM, classes = TypeExcludeFilter.class),
		@Filter(type = FilterType.CUSTOM, classes = AutoConfigurationExcludeFilter.class) })
public @interface SpringBootApplication {

	// Exclude specific auto-configuration classes/names such that they will never be applied.
	@AliasFor(annotation = EnableAutoConfiguration.class)
	Class<?>[] exclude() default {};
	@AliasFor(annotation = EnableAutoConfiguration.class)
	String[] excludeName() default {};

	/**
	 * Base packages to scan for annotated components.
	 * Note: this setting is an alias for @ComponentScan only. It has no effect on @Entityscanning or Spring Data Repository scanning.
	 * For those you should add @EntityScan and @Enable...Repositories annotations.
	 */
	@AliasFor(annotation = ComponentScan.class, attribute = "basePackages")
	String[] scanBasePackages() default {};
	@AliasFor(annotation = ComponentScan.class, attribute = "basePackageClasses")
	Class<?>[] scanBasePackageClasses() default {};

	// The BeanNameGenerator class to be used for naming detected components within the Spring container.
	@AliasFor(annotation = ComponentScan.class, attribute = "nameGenerator")
	Class<? extends BeanNameGenerator> nameGenerator() default BeanNameGenerator.class;

	/**
	 * Specify whether @Bean methods should get proxied in order to enforce
	 * bean lifecycle behavior, e.g. to return shared singleton bean instances even in
	 * case of direct {@code @Bean} method calls in user code. This feature requires
	 * method interception, implemented through a runtime-generated CGLIB subclass which
	 * comes with limitations such as the configuration class and its methods not being
	 * allowed to declare {@code final}.
	 */
	@AliasFor(annotation = Configuration.class)
	boolean proxyBeanMethods() default true;

}
```

</details>

| Annotation | Simple Definition | What it actually does
| :-- | :-- | :-- |
| **@SpringBootConfiguration**<br/>**`Java-based configuration`** - An alternative to Spring’s standard [@Configuration](https://docs.spring.io/spring-framework/docs/7.0.x/javadoc-api/org/springframework/context/annotation/Configuration.html) used to declares one or more `@Bean` methods | The "Blueprint" | Tells Spring: _"This class contains definitions for beans (objects) that our application needs to run."_
| **@EnableAutoConfiguration** <br/>Spring Boot auto-configuration attempts to automatically configure your Spring application based on the jar dependencies that you have added. | The "Mind Reader" | Tells Spring Boot to look at your `pom.xml` or `classpath & properties` and automatically set up things like databases or web servers based on the libraries it finds.
| **@ComponentScan**<br/>to automatically pick up all Spring components, including @Configuration classes. | The "Search Party" | Tells Spring to look through your packages to find your Controllers, Services, and Components so it can manage them.

