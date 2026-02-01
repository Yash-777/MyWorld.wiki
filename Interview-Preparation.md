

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

----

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

 * **singleton** - only one instance of the spring bean will be created for the spring container. This is the default spring bean scope. While using this scope, make sure bean doesn’t have shared instance variables otherwise it might lead to data inconsistency issues.
 * **prototype** – A new instance will be created every time the bean is requested from the spring container.
 * **request** – This is same as prototype scope, however it’s meant to be used for web applications. A new instance of the bean will be created for each HTTP request.
 * **session** – A new bean will be created for each HTTP session by the container.
 * **global-session** – This is used to create global session beans for Portlet applications.

> Spring IoC bean scopes (object creation):
 * **Singleton**: Only one bean instance per Spring container. `bean.getBean()` called by T1 and T2 returns the same object.
 * **Prototype**: A new bean instance is created for each request. `bean.getBean()` called by T1 and T2 returns different objects.

----

</details>

> 🌱 [Spring Bean Lifecycle](https://javabeginnerstutorial.com/spring-framework-tutorial/java-spring-bean-lifecycle/)
Spring beans are instantiated and managed by the Spring IoC container. Beans are created by providing bean configuration metadata to the container. This configuration metadata can be provided using XML, annotations, or Java-based configuration.

<details><summary><code>Create → Inject → Aware → Before → Init → After → Use → Destroy</code></summary>

<table>
  <tr>
    <th>Spring Bean Lifecycle 🔹 Bean Creation & Initialization Phase</th>
    <th>👇 diagram-style explanation</th>
  </tr>

  <tr>
    <td>
 <p><strong>1. Read Configuration Metadata:</strong> IoC container identifies the bean definition from XML, Java config, or annotations.</p>

<p><strong>2. Bean Instantiation:</strong> The bean object is created using reflection.</p>

<p><strong>3. Dependency Injection:</strong> Properties are populated via <code>@Autowired</code>, <code>@Value</code>, setter injection, or constructor injection.</p>

<p><strong>4. Aware Interfaces Callbacks (if implemented):</strong></p>
<ul>
  <li><code>setBeanName()</code> → BeanNameAware</li>
  <li><code>setBeanClassLoader()</code> → BeanClassLoaderAware</li>
  <li><code>setBeanFactory()</code> → BeanFactoryAware</li>
</ul>

<p><strong>5. ApplicationContext-Specific Aware Callbacks:</strong></p>
<ul>
  <li><code>setResourceLoader()</code> → ResourceLoaderAware</li>
  <li><code>setApplicationEventPublisher()</code> → ApplicationEventPublisherAware</li>
  <li><code>setMessageSource()</code> → MessageSourceAware</li>
  <li><code>setApplicationContext()</code> → ApplicationContextAware</li>
  <li><code>setServletContext()</code> → ServletContextAware (web apps only)</li>
</ul>

<p><strong>6. BeanPostProcessor – Before Initialization:</strong> <code>postProcessBeforeInitialization()</code></p>

<p><strong>7. Initialization Callbacks:</strong> <code>@PostConstruct</code>, <code>afterPropertiesSet()</code> → InitializingBean, and custom <code>init-method</code> if defined.</p>

<p><strong>8. BeanPostProcessor – After Initialization:</strong> <code>postProcessAfterInitialization()</code></p>

<p><strong>9. Bean is Ready to Use:</strong> ApplicationContext is fully initialized, and the bean is ready for use.</p>

<p><strong>🔹 Bean Destruction Phase (Container Shutdown):</strong></p>

<p>Executed only for singleton beans:</p>
<ul>
  <li><code>@PreDestroy</code></li>
  <li><code>destroy()</code> → DisposableBean</li>
  <li>Custom <code>destroy-method</code> (if defined)</li>
</ul>
    </td>
    <td>
      <pre lang="java">
┌─────────────────────────────┐
│ 1. Read Bean Configuration  │
└──────────────┬──────────────┘
               ↓
┌─────────────────────────────┐
│ 2. Bean Instantiation       │
│   (new / reflection)        │
└──────────────┬──────────────┘
               ↓
┌─────────────────────────────┐
│ 3. Dependency Injection     │
│   (@Autowired, @Value)      │
└──────────────┬──────────────┘
               ↓
┌─────────────────────────────┐
│ 4. Aware Interfaces         │
│   BeanNameAware             │
│   BeanFactoryAware          │
│   ApplicationContextAware   │
└──────────────┬──────────────┘
               ↓
┌─────────────────────────────┐
│ 5. BeanPostProcessor        │
│   beforeInitialization()    │
└──────────────┬──────────────┘
               ↓
┌─────────────────────────────┐
│ 6. Initialization           │
│   @PostConstruct            │
│   afterPropertiesSet()      │
│   custom init-method        │
└──────────────┬──────────────┘
               ↓
┌─────────────────────────────┐
│ 7. BeanPostProcessor        │
│   afterInitialization()     │
└──────────────┬──────────────┘
               ↓
┌─────────────────────────────┐
│ 8. Bean Ready to Use        │
└──────────────┬──────────────┘
               ↓
        (Container Shutdown)
               ↓
┌─────────────────────────────┐
│ 9. Destruction Phase        │
│   @PreDestroy               │
│   DisposableBean.destroy()  │
│   custom destroy-method     │
└─────────────────────────────┘
      </pre>
    </td>
  </tr>
</table>

<details><summary>Single Java class that demonstrates all 8 stages of the Spring Bean Lifecycle</summary>

```java
package com.example.lifecycle;

import jakarta.annotation.*;
import org.springframework.beans.BeansException;
import org.springframework.beans.factory.*;
import org.springframework.context.*;
import org.springframework.stereotype.Component;

@lombok.extern.slf4j.Slf4j @Component
public class BeanLifecycleDemo implements 
        BeanNameAware, BeanFactoryAware, ApplicationContextAware, 
        InitializingBean, DisposableBean, SmartInitializingSingleton {

   {
      // Why Not Use Instance Block?
      // This runs immediately after constructor call, BEFORE dependencies are injected.
   }

    public BeanLifecycleDemo() {
        log.info("1️⃣ Constructor called — Bean instance created");
    }
    @Override
    public void setBeanName(String name) {
        log.info("2️⃣ BeanNameAware — Bean name set: {}", name);
    }
    @Override
    public void setBeanFactory(BeanFactory beanFactory) throws BeansException {
        log.info("3️⃣ BeanFactoryAware — BeanFactory injected");
    }
    @Override
    public void setApplicationContext(ApplicationContext applicationContext) throws BeansException {
        log.info("4️⃣ ApplicationContextAware — ApplicationContext injected");
    }
    @PostConstruct
    public void postConstruct() {
        log.info("5️⃣ @PostConstruct — Bean fully constructed and dependencies injected");
    }
    @Override
    public void afterPropertiesSet() throws Exception {
        log.info("6️⃣ InitializingBean — afterPropertiesSet() called");
    }
    @Override
    public void afterSingletonsInstantiated() {
        log.info("7️⃣ SmartInitializingSingleton — All singleton beans are now instantiated");
    }

    @PreDestroy
    public void preDestroy() {
        log.info("8️⃣ @PreDestroy — Pre-destroy method called before bean is destroyed");
    }
    @Override
    public void destroy() throws Exception {
        log.info("8️⃣ DisposableBean — destroy() method called during shutdown");
    }
}
```

</details>
</details>

----

<details>
  <summary>What is <b>Spring Boot Starter Parent</b>?</summary>

In a typical Spring Boot project, spring-boot-starter-parent is used as the parent POM.
It provides sensible defaults for dependency versions, plugin management, and build configuration, allowing you to avoid repetitive manual setup.

Using a parent POM enables centralized management across one or more child projects, including:
 * **Configuration** – Java version and other project-wide properties
 * **Dependency Management** – Consistent, centralized versions for dependencies
 * **Default Plugin Configuration** – Preconfigured settings for commonly used Maven plugins

This helps ensure consistency, reduces boilerplate, and minimizes version conflicts across projects.

```xml
<properties>
    <java.version>17</java.version>
    <resource.delimiter>@</resource.delimiter>
    <maven.compiler.release>${java.version}</maven.compiler.release>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
    <spring-boot.run.main-class>${start-class}</spring-boot.run.main-class>
</properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
    </dependencies>

<plugin>
<groupId>org.apache.maven.plugins</groupId>
<artifactId>maven-jar-plugin</artifactId>
<configuration>
    <archive>
        <manifest>
            <mainClass>${start-class}</mainClass>
            <addDefaultImplementationEntries>true</addDefaultImplementationEntries>
        </manifest>
    </archive>
</configuration>
</plugin>
<plugin>
<groupId>org.apache.maven.plugins</groupId>
<artifactId>maven-war-plugin</artifactId>
<configuration>
    <archive>
        <manifest>
            <mainClass>${start-class}</mainClass>
            <addDefaultImplementationEntries>true</addDefaultImplementationEntries>
        </manifest>
    </archive>
</configuration>
</plugin>
```
What’s happening here?
 * **No Java version specified** → inherited
 * **No dependency versions** → managed by Spring Boot 
   <br/>Spring Boot ensures tested, compatible versions. [`Spring Framework`, `Jackson`, `Tomcat`, `Hibernate`, `Logging (Logback, SLF4J)`]
 * **No plugin config** → auto-configured [`maven-compiler-plugin`, `maven-failsafe-plugin`, `maven-jar-plugin`, `maven-war-plugin`]
   <br/> So this works without extra setup: [`mvn spring-boot:run`, `mvn package`]


That’s the magic ✨

</details>

<details>
  <summary>What is the purpose of <b>Spring Boot DevTools</b>, and how does it help developers?</summary>

Spring Boot DevTools improves developer productivity by enabling automatic application restart and live reload. With DevTools, changes in code or resources are reflected immediately without manually restarting the server.

Maven Dependency:
```xml
<!-- Boot LOG:
OptionalLiveReloadServer       : LiveReload server is running on port 35729
LocalDevToolsAutoConfiguration$RestartingClassPathChangeChangedEventListener - Restarting due to 1 class path change (0 additions, 0 deletions, 1 modification)
 -->
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-devtools</artifactId>
	<scope>runtime</scope>
	<optional>true</optional>
</dependency>
```
```java
@Configuration(proxyBeanMethods = false)
@ConditionalOnInitializedRestarter
@EnableConfigurationProperties(DevToolsProperties.class)
public class LocalDevToolsAutoConfiguration {
   // Local LiveReload configuration.
   @Configuration(proxyBeanMethods = false)
   @ConditionalOnProperty(prefix = "spring.devtools.livereload", name = "enabled", matchIfMissing = true)
   static class LiveReloadConfiguration {

   }

   // Local Restart Configuration.
   @Lazy(false)
   @Configuration(proxyBeanMethods = false)
   @ConditionalOnProperty(prefix = "spring.devtools.restart", name = "enabled", matchIfMissing = true)
   static class RestartConfiguration {

   }
}
```

DevTools watches for `changes` → `restarts the IoC container` → all beans (auto-configured or custom) are reloaded without manual server restart.

> Adding the `spring-boot-devtools` dependency enables automatic restart of the embedded Tomcat on classpath changes, during which **Spring Boot auto-configuration re-runs and the IoC container recreates all beans.**

Adding the `spring-boot-devtools` dependency does not allow you to exclude auto-configuration defined in the main method. DevTools only restarts the application context; it does not change or bypass **@SpringBootApplication** or **@EnableAutoConfiguration** behavior.

> DevTools restarts recreate the ApplicationContext, so auto-configuration always executes again.

```java
[ Code / Classpath Change ]
            │
            ▼
 ┌──────────────────────────┐
 │ Spring Boot DevTools     │
 │ - Detects change         │
 │ - Triggers restart       │
 └────────────┬─────────────┘
              ▼
 ┌──────────────────────────┐
 │ JVM Restart (partial)    │
 │ - ApplicationContext     │
 │   is closed              │
 └────────────┬─────────────┘
              ▼
 ┌──────────────────────────┐
 │ @SpringBootApplication   │
 │ (includes                │
 │  @EnableAutoConfiguration)│
 └────────────┬─────────────┘
              ▼
 ┌──────────────────────────┐
 │ Auto-Configuration Runs  │
 │ - Conditions re-evaluated│
 │ - Beans re-created       │
 └────────────┬─────────────┘
              ▼
 ┌──────────────────────────┐
 │ IoC Container Ready      │
 │ - Embedded Tomcat starts │
 │ - Beans available        │
 └──────────────────────────┘
```
🔑 Key Explanation (Short & Clear)
 * DevTools does not keep the same ApplicationContext
 * It closes and recreates the context on every restart
 * Since @SpringBootApplication includes @EnableAutoConfiguration, auto-configuration always runs again
 * All conditional checks (@ConditionalOnClass, @ConditionalOnBean, etc.) are re-evaluated

</details>


#### SpringBoot - [Using the @SpringBootApplication Annotation](https://docs.spring.io/spring-boot/reference/using/auto-configuration.html) 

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
        
        String[] beanNames = ctx.getBeanDefinitionNames();
        Arrays.sort(beanNames);
        for (String beanName : beanNames) {
            System.out.println(beanName);
        }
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

```java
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
```

</details>

> [Disabling Specific Auto-configuration Classes](https://docs.spring.io/spring-boot/reference/using/auto-configuration.html#using.auto-configuration.disabling-specific): If you find that specific auto-configuration classes that you do not want are being applied, you can use the exclude attribute of [@SpringBootApplication](https://docs.spring.io/spring-boot/4.0.2/api/java/org/springframework/boot/autoconfigure/SpringBootApplication.html) to disable them, as shown in the following example:
```java
// 1. Exclude in @SpringBootApplication (main class)
@SpringBootApplication(exclude = { DataSourceAutoConfiguration.class })

// 2. Exclude using @EnableAutoConfiguration
@EnableAutoConfiguration(exclude = DataSourceAutoConfiguration.class)

// 3. Exclude via application.properties
spring.autoconfigure.exclude=org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration
```
If the class is not on the classpath, you can use the excludeName attribute of the annotation and specify the fully qualified name instead. If you prefer to use [@EnableAutoConfiguration](https://docs.spring.io/spring-boot/4.0.2/api/java/org/springframework/boot/autoconfigure/EnableAutoConfiguration.html) rather than [@SpringBootApplication](https://docs.spring.io/spring-boot/4.0.2/api/java/org/springframework/boot/autoconfigure/SpringBootApplication.html), exclude and excludeName are also available. Finally, you can also control the list of auto-configuration classes to exclude by using the spring.autoconfigure.exclude property.


-----


----

