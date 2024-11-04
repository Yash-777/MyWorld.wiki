#### Log4jdbc to Log SQL Queries <sup>[stackoverflow post](https://stackoverflow.com/q/52376778/5081877)</sup>

 1. [Candrews](https://github.com/candrews/log4jdbc-spring-boot-starter) `com.integralblue`

```xml
<dependency>
  <groupId>com.integralblue</groupId>
  <artifactId>log4jdbc-spring-boot-starter</artifactId>
  <version>2.0.0</version>
</dependency>
```

```properties
hibernate.type:TRACE;
hibernate.format_sql:true;
hibernate.show_sql:true;
logging.level.org.hibernate.SQL:DEBUG;
logging.level.org.hibernate.type:TRACE;
```

> Loading class `com.mysql.jdbc.Driver'. This is deprecated. The new driver class is `com.mysql.cj.jdbc.Driver'. The driver is automatically registered via the SPI and manual loading of the driver class is generally unnecessary.

you can set correct driver by the follwing properties.

```properties
log4jdbc.drivers=com.mysql.cj.jdbc.Driver  
log4jdbc.auto.load.popular.drivers=false
```

 2. `org.bgee.log4jdbc-log4j2`

<table>
  <tr>
    <th>`org.bgee.log4jdbc-log4j2`</th>
    <th>`net.disy.oss` [forked from org.bgee.log4jdbc-log4j2](https://github.com/DisyInformationssysteme/log4jdbc) </th>
  </tr>
  <tr>
<td><pre><code>
&lt;dependency&gt;
  &lt;groupId&gt;org.bgee.log4jdbc-log4j2&lt;/groupId&gt;
  &lt;artifactId&gt;log4jdbc-log4j2-jdbc4.1&lt;/artifactId&gt;
  &lt;version&gt;[INSERT VERSION HERE]&lt;/version&gt;
&lt;/dependency&gt;
</code></pre></td>
<td><pre><code>
&lt;dependency&gt;
  &lt;groupId&gt;net.disy.oss&lt;/groupId&gt;
  &lt;artifactId&gt;log4jdbc&lt;/artifactId&gt;
  &lt;version&gt;3.0.0&lt;/version&gt;
&lt;/dependency&gt;
</code></pre></td>
  </tr>
</table>

----

#### [Transaction Management in DBMS](https://www.du.ac.in/du/uploads/departments/Operational%20Research/24042020_Transaction%20Management%20in%20DBMS.pdf)

A transaction is a set of logically related operations.

Transactions are `everywhere`/`widely-used` in today’s enterprise/business systems. A transaction is a collection of `read`/`write` operations succeeding only if all contained operations succeed.

> DBMS Transaction States

States through which a transaction goes during its lifetime. These are the states which tell about the current state of the Transaction and also tell how we will further do the processing in the transactions. These states govern the rules which decide the fate of the transaction whether it will commit or abort. 

They also use Transaction log. Transaction log is a file maintain by recovery management component to record all the activities of the transaction. After commit is done transaction log file is removed. 

| Operations | [Transaction States](https://www.geeksforgeeks.org/transaction-states-in-dbms/) |
| :-- | :-- |
|  ![image](https://github.com/Yash-777/MyWorld/assets/17373064/6932c783-e420-4158-986e-16b715be4661) | ![image](https://github.com/Yash-777/MyWorld/assets/17373064/ff11d9b0-62b4-469a-bb48-ed2ce09436d0) |

In a relational database, every SQL statement must execute in the scope of a transaction. Without defining the transaction boundaries explicitly, the database is going to use an implicit transaction which is wraps around every individual statement. The implicit transaction begins before the statement is executed and end (**commit or rollback**) after the statement is executed.<br />
The implicit transaction mode is commonly known as [autocommit](http://en.wikipedia.org/wiki/Autocommit).

> For an enterprise application, the auto-commit mode is something you’d generally want to avoid since it has serious performance penalties, and it doesn’t allow you to include multiple [DML](http://en.wikipedia.org/wiki/Data_manipulation_language) operations in a single atomic Unit of Work.


Database transactions are defined by the four properties known as [ACID](https://vladmihalcea.com/a-beginners-guide-to-acid-and-database-transactions/).


<!--StartFragment-->
Property | Responsibility for maintaining properties | DBMS
-- | -- | --
Atomicity | Transaction Manager | By this, we mean that either the entire transaction takes place at once or doesn’t happen at all. There is no midway i.e. transactions do not occur partially. Each transaction is considered as one unit and either runs to completion or is not executed at all. It involves the following two operations. <br /> <ol><li> Abort: If a transaction aborts, changes made to the database are not visible. </li> <li> Commit: If a transaction commits, changes made are visible. </li></ol>  Atomicity is also known as the ‘All or nothing rule’. 
Consistency | Application programmer | This means that integrity constraints must be maintained so that the database is consistent before and after the transaction. It refers to the correctness of a database.
Isolation | Concurrency Control Manager | This property ensures that multiple transactions can occur concurrently without leading to the inconsistency of the database state. Transactions occur independently without interference. Changes occurring in a particular transaction will not be visible to any other transaction until that particular change in that transaction is written to memory or has been committed.
Durability | Recovery Manager | This property ensures that once the transaction has completed execution, the updates and modifications to the database are stored in and written to disk and they persist even if a system failure occurs. These updates now become permanent and are stored in non-volatile memory. The effects of the transaction, thus, are never lost. <br />If our system is suddenly affected by a system crash or a power outage, then all unfinished committed transactions may be replayed.

<!--EndFragment-->

ACID Properties in DBMS<sup>[geeksforgeeks.org](https://www.geeksforgeeks.org/acid-properties-in-dbms/)</sup>

Consider the following transaction T consisting of T1 and T2: Transfer of 100 from account X to account Y.


![image](https://github.com/Yash-777/MyWorld/assets/17373064/d1e8220d-66c7-46b4-98a3-dc74a78d0b9e)

Example:

> Atomicity

If the transaction fails after completion of T1 but before completion of T2.( say, after write(X) but before write(Y)), then the amount has been deducted from X but not added to Y. This results in an inconsistent database state. Therefore, the transaction must be executed in its entirety in order to ensure the correctness of the database state. 


> Consistency:

The total amount before and after the transaction must be maintained. 
<br/> Total before T occurs = 500 + 200 = 700. 
<br/> Total after T occurs = 400 + 300 = 700. 
<br/> Therefore, the database is consistent. Inconsistency occurs in case T1 completes but T2 fails. As a result, T is incomplete. 

> Isolation:

Let X= 500, Y = 500. 
<br/> Consider two transactions T and T”. 

![image](https://github.com/Yash-777/MyWorld/assets/17373064/de009776-d4a9-4b6a-b4f4-3fc409a86d01)

Suppose T has been executed till Read (Y) and then T’’ starts. As a result, interleaving of operations takes place due to which T’’ reads the correct value of X but the incorrect value of Y and sum computed by 
<br/> T’’: (X+Y = 50, 000+500=50, 500) 
is thus not consistent with the sum at end of the transaction: 
<br/> T: (X+Y = 50, 000 + 450 = 50, 450). 
<br/> This results in database inconsistency, due to a loss of 50 units. Hence, transactions must take place in isolation and changes should be visible only after they have been made to the main memory. 


-----

All managed entity state transitions are translated to associated database statements when the current Persistence Context gets flushed. Hibernate’s flush behavior is not always as obvious as one might think.

####  Write-behind

Hibernate tries to defer the Persistence Context flushing up until the last possible moment. This strategy has been traditionally known as [transactional write-behind](https://docs.jboss.org/hibernate/orm/4.3/devguide/en-US/html/ch02.html#d5e720).

The write-behind is more related to Hibernate flushing rather than any logical or physical transaction. During a transaction, the flush may occur multiple times.

The flushed changes are visible only for the current database transaction. Until the current transaction is committed, no change is visible by [other concurrent transactions](https://vladmihalcea.com/a-beginners-guide-to-acid-and-database-transactions).

**The persistence context, also known as the [`first level cache`](http://docs.jboss.org/hibernate/orm/4.3/manual/en-US/html/ch02.html#architecture-overview-terms), acts as a buffer between the current entity state transitions and the database.**

In [caching theory](http://en.wikipedia.org/wiki/Write-behind#WRITE-BEHIND), the write-behind synchronization requires that all changes happen against the cache, whose responsibility is to eventually synchronize with the backing store.

----

> <img alt="Hibernate" src="https://github.com/Yash-777/MyWorld/assets/17373064/74aa437e-84b5-4910-8afa-c861eb9f05dd" height=35 width=150> Caching

Caching is all about application performance optimization and it sits between your application and the database to avoid the number of database hits as many as possible to give a better performance for performance critical applications.
 
One of the primary concerns of mappings between a database and our Java application is performance.  This is the common concern of the all guys who working with hibernate and spent the more time in ORM tools for performance-enhancing changes to particular queries and retrievals.

| Hibernate cache | [Image](https://hazelcast.com/glossary/hibernate-second-level-cache/), [stackoverflow](https://stackoverflow.com/a/23454195/5081877) |
| :-- | :-- |
| <ul> <li> **First Level Cache** (L1 cache): Hibernate first level cache is associated with the Session object. <br />    - This cache only works at a session level, meaning each session object caches data independently, so there is no sharing of cached data across sessions, and the cached data is deleted when the session closes. <br /> <li> **Second Level Cache** (L2 cache): Hibernate Second Level cache is disabled by default but we can enable it through configuration. **Ehcache** as a [plug-in second-level cache for Hibernate](https://www.ehcache.org/documentation/2.8/integrations/hibernate.html) – Automatically cache common queries in memory to substantially lower latency. <br />    - A second-level cache improves application performance with regard to persistence for all sessions created with the same session factory. With a second-level cache, a request for an object can be served by the cache, even if the request is executed from multiple sessions, with much lower latency than if the request went to the database. <br /> <li> **Query Cache**: Hibernate can also cache result set of a query. <br />    - This makes the cache only useful for repeated queries in the same session. </ul> | ![image](https://github.com/Yash-777/MyWorld/assets/17373064/a3e96196-69ea-482b-af4e-e55dc8900492)<br/><br/><br/><br/> ![](https://i.stack.imgur.com/HQ62Q.jpg) |

------

<details>
  <summary>DataBase - <b>DataSourceConfig</b></summary>
  
```java
@Configuration
@EnableTransactionManagement
@EnableJpaRepositories(
  entityManagerFactoryRef = "rdbmsEntityManager",
  transactionManagerRef = "transactionManager",
  basePackages = { "com.github.myworld.repositories" }
)
@ConditionalOnProperty(value = "datasourceType", havingValue = "RDBMS", matchIfMissing = false)
public class DataSourceConfig2 {
    
    static String packagesToScan = "com.github.myworld.entities";
    static boolean useL2Cache = false, useQueryCache = false;
    
    @Autowired
    Environment env;

//    @Bean
//    @ConfigurationProperties(prefix = "app.datasource.myworld")
//    public DataSourceProperties getDataSourceProperties() {
//        //spring.jpa.properties.hibernate.dialect = org.hibernate.dialect.MySQL8Dialect
//        return new DataSourceProperties();
//    }
    
    /*
app.datasource.myworld.url=jdbc:mysql://localhost:3306/flywaydb?createDatabaseIfNotExist=true
app.datasource.myworld.username=root
app.datasource.myworld.password=root
app.datasource.myworld.driver-class-name=com.mysql.cj.jdbc.Driver
     */
    @Bean(name = "hikariDataSource")
    public DataSource getDataSourceHikariConfig() {
        String propertiesPrefix = "app.datasource.myworld.";
        String jdbcURL         = env.getProperty(propertiesPrefix+"url",               String.class);
        String driverClassName = env.getProperty(propertiesPrefix+"driver-class-name", String.class);
        String username = env.getProperty(propertiesPrefix+"username",                 String.class);
        String password = env.getProperty(propertiesPrefix+"password",                 String.class);
        
        com.zaxxer.hikari.HikariConfig hikariConfig = new com.zaxxer.hikari.HikariConfig();
        hikariConfig.setJdbcUrl( jdbcURL );
        hikariConfig.setDriverClassName( driverClassName );
        hikariConfig.setUsername( username );
        hikariConfig.setPassword( password );
        
        hikariConfig.setConnectionTimeout(10000L); 
        hikariConfig.setIdleTimeout(10000L); 
        hikariConfig.setMaxLifetime(1000L); 
        hikariConfig.setKeepaliveTime(1000L);
        hikariConfig.setMaximumPoolSize(100);
        hikariConfig.setMinimumIdle(30);
        
        return new com.zaxxer.hikari.HikariDataSource( hikariConfig );
        // return getDataSourceProperties().initializeDataSourceBuilder().type(HikariDataSource.class).build();
    }

    @Bean
    public LocalContainerEntityManagerFactoryBean rdbmsEntityManager() { // entityManagerFactoryRef = "rdbmsEntityManager"
        LocalContainerEntityManagerFactoryBean em = new LocalContainerEntityManagerFactoryBean();
        em.setDataSource(     getDataSourceHikariConfig() );
        em.setPackagesToScan( packagesToScan );
        
        HibernateJpaVendorAdapter vendorAdapter = new HibernateJpaVendorAdapter();
        em.setJpaVendorAdapter(vendorAdapter);
        
        HashMap<String, Object> properties = new HashMap<>();
        //properties.put("hibernate.allow_update_outside_transaction",true);
        properties.put("hibernate.hbm2ddl.auto", env.getProperty("hibernate.hbm2ddl.auto"));
        properties.put("hibernate.dialect", env.getProperty("hibernate.dialect"));
        
        // With the following two properties, we’ll tell Hibernate that L2 caching is enabled, and give it the name of the region factory class
        if ( useL2Cache ) { // https://www.baeldung.com/hibernate-second-level-cache
            properties.put("hibernate.cache.use_second_level_cache", true);
            properties.put("hibernate.cache.region.factory_class", "org.hibernate.cache.ehcache.EhCacheRegionFactory");// Impl of RegionFactory
            
            if ( useQueryCache ) {
                properties.put("hibernate.cache.use_query_cache", true);
            }
        }
        
        em.setJpaPropertyMap(properties);
        return em;
    }
    @Bean
    public PlatformTransactionManager transactionManager() { // transactionManagerRef = "transactionManager"
        JpaTransactionManager transactionManager = new JpaTransactionManager();
        transactionManager.setEntityManagerFactory( rdbmsEntityManager().getObject() );
        return transactionManager;
    }
    
    // JDBC style - Template's provide implementation of JdbcOperations
    @Bean
    public JdbcTemplate jdbcTemplate() {
        return new JdbcTemplate( getDataSourceHikariConfig() );
    }
    
    @Bean
    public NamedParameterJdbcTemplate namedParameterJdbcTemplate() {
        return new NamedParameterJdbcTemplate( getDataSourceHikariConfig() );
    }
}
```

</details>

<details>
  <summary>DataBase - <b>RetryJdbcTemplate extends JdbcTemplate</b></summary>
 
 
```java
import org.springframework.dao.DeadlockLoserDataAccessException;
import org.springframework.jdbc.core.JdbcTemplate;

/*
 * DataSourceConfig file add this to create RetryJdbcTemplate object into spring context.
@Service
public class YourService {
	@Autowired JdbcTemplate      jdbcTemplate;
	@Autowired RetryJdbcTemplate jdbcTemplate;
}
 */
public class RetryJdbcTemplate extends JdbcTemplate {
    private static final int MAX_RETRIES = 3;
    private static final long WAIT_TIME_MS = 100; // Adjust as needed
    
    public RetryJdbcTemplate() {
        super();
    }

    public RetryJdbcTemplate(javax.sql.DataSource dataSource) {
        super(dataSource);
    }

    @Override
    public int update(String sql) {
        return doWithRetry(() -> super.update(sql));
    }

    @Override
    public int update(String sql, Object... args) {
        return doWithRetry(() -> super.update(sql, args));
    }

    private int doWithRetry(Operation operation) {
        int retries = 0;
        while (true) {
            try {
                return operation.execute();
            } catch (DeadlockLoserDataAccessException e) {
            	System.err.println("Retry :"+ e.getLocalizedMessage());
            	//e.printStackTrace();
                if (retries < MAX_RETRIES) {
                    retries++;
                    try {
                        Thread.sleep(WAIT_TIME_MS);
                    } catch (InterruptedException ignored) {
                        Thread.currentThread().interrupt();
                    }
                } else {
                    throw e; // If retries exceeded, rethrow the exception
                }
            }
        }
    }
    private interface Operation {
        int execute();
    }
}
```

</details>

----

[Java Persistence API](http://en.wikipedia.org/wiki/Java_Persistence_API) comes with a thorough concurrency control mechanism, supporting both implicit and explicit locking. The implicit locking mechanism is straightforward and it relies on:

 * Optimistic locking: Entity [state changes](https://vladmihalcea.com/a-beginners-guide-to-jpahibernate-flush-strategies/) can trigger a version incrementation
 * Row-level locking: Based on the current running [transaction isolation level](https://vladmihalcea.com/a-beginners-guide-to-transaction-isolation-levels-in-enterprise-java/), the `INSERT/UPDATE/DELETE` statements may acquire exclusive row locks

#### [`@javax.persistence.Version`](https://docs.oracle.com/javaee/7/api/javax/persistence/Version.html) (OptimisticLockException)

The following types are supported for version properties: int, Integer, short, Short, long, Long, java.sql.Timestamp. 

```java
@Entity
public class MyEntity implements Serializable {    
    // ...

    @Version
    @Column(name = "optlockversion"), columnDefinition = "integer DEFAULT 0", nullable = false)
    private long version = 0L;

    // ...
}
```

