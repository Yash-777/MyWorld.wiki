

#### Spring Framework & Spring Boot

**Spring Framework**: A massive, powerful toolbox (framework) used to build Java applications. It provides features like **Dependency Injection (DI)** and **Inversion of Control (IoC)**, but it requires you to set everything up manually.

**Spring Boot**: An extension of Spring that makes it easy to create "stand-alone, production-grade" applications. It takes away the headache of manual configuration. (simplifying configuration is one of the key goals) <br/>[Spring Boot Starter Parent](https://mvnrepository.com/artifact/org.springframework.boot/spring-boot-starter-parent)
Parent pom providing dependency and plugin management for applications built with Maven.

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

| Annotation | Simple Definition | What it actually does
| :-- | :-- | :-- |
| **@SpringBootConfiguration**<br/>**`Java-based configuration`** - An alternative to Spring’s standard [@Configuration](https://docs.spring.io/spring-framework/docs/7.0.x/javadoc-api/org/springframework/context/annotation/Configuration.html) used to declares one or more `@Bean` methods | The "Blueprint" - A configuration class for defining beans. | Tells Spring: _"This class contains definitions for beans (objects) that our application needs to run."_
| **@EnableAutoConfiguration** <br/>Spring Boot auto-configuration attempts to automatically configure your Spring application based on the jar dependencies that you have added. | The "Mind Reader" - A trigger for auto-configuration based on project dependencies. | Tells Spring Boot to look at your `pom.xml` or `classpath & properties` and automatically set up things like databases or web servers based on the libraries it finds.
| **@ComponentScan**<br/>to automatically pick up all Spring components, including @Configuration classes. | The "Search Party" - The starting point for component scanning. | Tells Spring to look through your packages to find your Controllers, Services, and Components so it can manage them.

Spring Boot’s auto-configuration mechanism inspects the classpath and automatically configures required beans based on available dependencies. For example:
 * If `spring-boot-starter-web` is present, Spring Boot sets up **DispatcherServlet**, **Tomcat**, and other web-related configurations automatically.
 * If `spring-boot-starter-data-jpa` is included, it configures an **EntityManagerFactory**, **DataSource**, and **TransactionManager**.
This eliminates most of the boilerplate and lets developers focus on business logic rather than infrastructure setup.

<details><summary>Source Code of <code>Spring Boot - @SpringBootApplication Annotation</cdoe></summary>

```java
@Target(ElementType.TYPE) @Retention(RetentionPolicy.RUNTIME)
@Documented @Inherited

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

<details><summary>A Simple Spring Boot Application : <code>SpringApplication.run(MyApplication.class, args);</code></summary>

<table>
  <tr>
    <th>Jar Deployment</th>
    <th>War Deployment</th>
  </tr>

  <tr>
    <td>
      <pre lang="java">
@SpringBootApplication
@ComponentScan(basePackages = "com.github.yash777.myworld") // Scans configuration classes of child modules
@ConditionalOnProperty(
    value = "server.app.war.deployment", 
    havingValue = "NO", 
    matchIfMissing = false
)
public class MyApplication {

    /**
     * Standard Spring Boot entry point for launching the application with an embedded web server.
     *
     * @param args Command-line arguments passed to the application.
     */
    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class, args);
    }
}
      </pre>
    </td>
    <td>
      <pre lang="java">
@SpringBootApplication
@ComponentScan(basePackages = "com.github.yash777.myworld")
@ConditionalOnProperty(
    value = "server.app.war.deployment", 
    havingValue = "YES", 
    matchIfMissing = false
)
public class MyApplicationWarDeployment extends SpringBootServletInitializer implements CommandLineRunner {

    public static void main(String[] args) {
        SpringApplication app = new SpringApplication(MyApplicationWarDeployment.class);
        Properties props = new Properties();
        
        // Optional: Define any default properties here if needed.
        app.setBannerMode(Mode.CONSOLE); // Show banner in the console
        app.setDefaultProperties(props);
        
        app.run(args);
    }

    /**
     * This method is executed after the Spring application context is initialized.
     * Use it to perform any post-startup logic or initialization.
     */
    @Override
    public void run(String... args) throws Exception {
        // Post-startup logic can go here.
    }
}
      </pre>
    </td>
  </tr>
</table>

</details>

----

> What is @EnableAutoConfiguration?

<table>
  <tr>
    <th>At any point, you can start to define your own configuration to replace specific parts of the auto-configuration.</th>
    <th>Respects user configuration: If you define a bean, Spring Boot backs off.</th>
  </tr>

  <tr>
    <td>
      <pre lang="java">

👉 It tells Spring Boot to automatically configure beans based on:
 * Dependencies in `classpath`
 * Properties in `application.yml / properties`
 * Environment (web, JPA, security, etc.)
      </pre>
    </td>
    <td>
      <pre lang="java">
@Bean
DataSource myDataSource() { ... }
      </pre>
👉 Boot will not create its default DataSource.
    </td>
  </tr>
</table>

If you need to find out what **auto-configuration** is currently being applied, and why, start your application with the `--debug` switch. Doing so enables debug logs for a selection of core loggers and logs a conditions report to the console.

<details><summary>DataSourceAutoConfiguration Code</summary>

@SuppressWarnings("deprecation")
@Configuration(proxyBeanMethods = false)
@ConditionalOnClass({ DataSource.class, EmbeddedDatabaseType.class })
@ConditionalOnMissingBean(type = "io.r2dbc.spi.ConnectionFactory")
@AutoConfigureBefore(SqlInitializationAutoConfiguration.class)
@EnableConfigurationProperties(DataSourceProperties.class)
@Import({ DataSourcePoolMetadataProvidersConfiguration.class,
		DataSourceInitializationConfiguration.InitializationSpecificCredentialsDataSourceInitializationConfiguration.class,
		DataSourceInitializationConfiguration.SharedCredentialsDataSourceInitializationConfiguration.class })
public class DataSourceAutoConfiguration {
	
}

@ConfigurationProperties(prefix = "spring.datasource")
public class DataSourceProperties implements BeanClassLoaderAware, InitializingBean {

	private ClassLoader classLoader;

	// Datasource name to use if "generate-unique-name" is false. Defaults to "testdb" when using an embedded database, otherwise null.
	private String name;

	// Fully qualified name of the connection pool implementation to use. By default, it is auto-detected from the classpath.
	private Class<? extends DataSource> type;
	private String driverClassName;
	private String url;
	private String username;
	private String password;
}

</details>

-----