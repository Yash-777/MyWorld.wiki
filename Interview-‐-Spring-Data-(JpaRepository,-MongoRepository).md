> 📘 Spring Data Repository Interface

Repository Hierarchy
```
Repository<T, ID>                               ← Marker interface (no methods)
  └── CrudRepository<T, ID>                     ← Basic CRUD operations
        └── PagingAndSortingRepository<T, ID>   ← + Sorting & Pagination
              ├── JpaRepository<T, ID>          ← + JPA-specific (flush, batch delete, getOne)
              └── MongoRepository<T, ID>        ← + Mongo-specific (insert)
```
Both `JpaRepository` and `MongoRepository` also extend `QueryByExampleExecutor<T>.`

<table>
  <tr>
    <th><code>JpaRepository</code></th>
    <th><code>MongoRepository</code></th>
  </tr>
<tr>
<td><pre lang="java">
package org.springframework.data.jpa.repository;
import org.springframework.data.repository.PagingAndSortingRepository;
import org.springframework.data.repository.query.QueryByExampleExecutor;
@org.springframework.data.repository.NoRepositoryBean
public interface JpaRepository&lt;T, ID&gt; extends 
                       PagingAndSortingRepository&lt;T, ID&gt;,
                       QueryByExampleExecutor&lt;T&gt; {
    @Override
    List&lt;T&gt; findAll();
    @Override
    List&lt;T&gt; findAll(Sort sort);
    @Override
    List&lt;T&gt; findAllById(Iterable&lt;ID&gt; ids);
    @Override
    &lt;S extends T&gt; List&lt;S&gt; saveAll(Iterable&lt;S&gt; entities);
    // Flushes all pending changes to the database.
    void flush();
    // Saves an entity and flushes changes instantly.
    &lt;S extends T&gt; S saveAndFlush(S entity);
    void deleteInBatch(Iterable&lt;T&gt; entities);
    void deleteAllInBatch();
    T getOne(ID id);
    @Override
    &lt;S extends T&gt; List&lt;S&gt; findAll(Example&lt;S&gt; example);
    @Override
    &lt;S extends T&gt; List&lt;S&gt; findAll(Example&lt;S&gt; example, Sort sort);
}
</pre></td>
<td><pre lang="java">
package org.springframework.data.mongodb.repository;
import org.springframework.data.repository.PagingAndSortingRepository;
import org.springframework.data.repository.query.QueryByExampleExecutor;
@org.springframework.data.repository.NoRepositoryBean
public interface MongoRepository&lt;T, ID&gt; extends 
                       PagingAndSortingRepository&lt;T, ID&gt;,
                       QueryByExampleExecutor&lt;T&gt; {
    @Override
    &lt;S extends T&gt; List&lt;S&gt; saveAll(Iterable&lt;S&gt; entities);
    @Override
    List&lt;T&gt; findAll();
    @Override
    List&lt;T&gt; findAll(Sort sort);
    &lt;S extends T&gt; S insert(S entity);
    &lt;S extends T&gt; List&lt;S&gt; insert(Iterable&lt;S&gt; entities);
    @Override
    &lt;S extends T&gt; List&lt;S&gt; findAll(Example&lt;S&gt; example);
    @Override
    &lt;S extends T&gt; List&lt;S&gt; findAll(Example&lt;S&gt; example, Sort sort);
}
</pre></td>
</tr>
<tr>
<td colspan="2"><pre lang="java">
package org.springframework.data.repository;
<br/>
// ── Paging &amp; Sorting ──────────────────────────────────────────────────────────
@NoRepositoryBean
public interface PagingAndSortingRepository&lt;T, ID&gt; extends CrudRepository&lt;T, ID&gt; {
    Iterable&lt;T&gt; findAll(org.springframework.data.domain.Sort sort);      // All records, sorted
    Page&lt;T&gt; findAll(org.springframework.data.domain.Pageable pageable);  // Paginated + sorted result
}
// ── Basic CRUD ────────────────────────────────────────────────────────────────
@NoRepositoryBean
public interface CrudRepository&lt;T, ID&gt; extends Repository&lt;T, ID&gt; {
    &lt;S extends T&gt; S save(S entity);                          // Insert or Update (upsert)
    &lt;S extends T&gt; Iterable&lt;S&gt; saveAll(Iterable&lt;S&gt; entities); // Bulk upsert
    Optional&lt;T&gt; findById(ID id);                             // Find by PK → Optional (never null)
    boolean existsById(ID id);                               // Check existence by PK
    Iterable&lt;T&gt; findAll();                                   // Fetch all records
    Iterable&lt;T&gt; findAllById(Iterable&lt;ID&gt; ids);               // Fetch by list of PKs
    long count();                                            // Total row/document count
    void deleteById(ID id);                                  // Delete by PK
    void delete(T entity);                                   // Delete given entity
    void deleteAll(Iterable&lt;? extends T&gt; entities);          // Delete given list
    void deleteAll();                                        // Delete everything — USE WITH CAUTION
}
// ── Marker interface ──────────────────────────────────────────────────────────
@Indexed
public interface Repository&lt;T, ID&gt; { }
</pre></td>
</tr>
</table>

> Maven Dependency, `application.properties`

<table>
  <tr>
    <th><code>spring-boot-starter-data-jpa</code></th>
    <th><code>spring-boot-starter-data-mongodb</code></th>
  </tr>
<tr>
<td>
Maven Dependency
<pre lang="xml">
&lt;dependency&gt;
    &lt;groupId&gt;org.springframework.boot&lt;/groupId&gt;
    &lt;artifactId&gt;spring-boot-starter-data-jpa&lt;/artifactId&gt;
    &lt;exclusions&gt;
        &lt;!-- Exclude HikariCP if using Tomcat JDBC pool instead --&gt;
        &lt;exclusion&gt;
            &lt;groupId&gt;com.zaxxer&lt;/groupId&gt;
            &lt;artifactId&gt;HikariCP&lt;/artifactId&gt;
        &lt;/exclusion&gt;
    &lt;/exclusions&gt;
&lt;/dependency&gt;
&lt;!-- SQL Server JDBC driver --&gt;
&lt;dependency&gt;
    &lt;groupId&gt;com.microsoft.sqlserver&lt;/groupId&gt;
    &lt;artifactId&gt;mssql-jdbc&lt;/artifactId&gt;
    &lt;scope&gt;runtime&lt;/scope&gt;
&lt;/dependency&gt;
&lt;!-- Tomcat JDBC Connection Pool (if replacing HikariCP) --&gt;
&lt;dependency&gt;
    &lt;groupId&gt;org.apache.tomcat&lt;/groupId&gt;
    &lt;artifactId&gt;tomcat-jdbc&lt;/artifactId&gt;
&lt;/dependency&gt;
</pre>
<code>application.properties</code>
<pre lang="properties">
#-----------------------------------------
# SQL Server DataBase Properties
#-----------------------------------------
spring.datasource.url=jdbc:sqlserver://localhost:1433;databaseName=finance
spring.datasource.username=sa
spring.datasource.password=Strong@123
spring.datasource.driver-class-name=com.microsoft.sqlserver.jdbc.SQLServerDriver
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.SQLServerDialect
<br/>
#-----------------------------------------
# DataBase Connection Pool (Tomcat JDBC)
#-----------------------------------------
spring.datasource.type=org.apache.tomcat.jdbc.pool.DataSource
spring.datasource.tomcat.test-on-borrow=true
spring.datasource.tomcat.test-while-idle=true
spring.datasource.tomcat.test-on-return=false
spring.datasource.tomcat.validation-query=select 1
spring.datasource.tomcat.initial-size=15
spring.datasource.tomcat.max-wait=20000
spring.datasource.tomcat.max-active=50
spring.datasource.tomcat.max-idle=15
spring.datasource.tomcat.min-idle=8
spring.datasource.tomcat.default-auto-commit=true
spring.datasource.tomcat.log-validation-errors=true
spring.datasource.log-abandoned=true
<br/>
#-----------------------------------------
# JPA / Hibernate Properties
#-----------------------------------------
# none | validate | update | create | create-drop
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=false
# Preserve column names as declared in @Column(name="...")
spring.jpa.hibernate.naming.implicit-strategy=org.hibernate.boot.model.naming.ImplicitNamingStrategyLegacyJpaImpl
spring.jpa.hibernate.naming.physical-strategy=org.hibernate.boot.model.naming.PhysicalNamingStrategyStandardImpl
# Required for @CreatedDate / @LastModifiedDate to work
spring.jpa.properties.javax.persistence.validation.mode=none
</pre>
</td>
<td>
Maven Dependency
<pre lang="xml">
&lt;dependency&gt;
    &lt;groupId&gt;org.springframework.boot&lt;/groupId&gt;
    &lt;artifactId&gt;spring-boot-starter-data-mongodb&lt;/artifactId&gt;
&lt;/dependency&gt;
</pre>
<pre lang="properties">
#-----------------------------------------
# MongoDB Properties
#-----------------------------------------
spring.data.mongodb.uri=mongodb://localhost:27017/local?authSource=admin&ssl=false&maxPoolSize=1000
<br/>
# Alternative: individual properties
# spring.data.mongodb.host=localhost
# spring.data.mongodb.port=27017
# spring.data.mongodb.database=local
# spring.data.mongodb.username=admin
# spring.data.mongodb.password=secret
</pre></td>
</tr>
</table>


