#### Spring Boot + Transaction Management <sup>[javainuse.com](https://www.javainuse.com/spring/springtrans), [youtube](https://www.youtube.com/watch?v=zVRO-LELoSw&list=PLZnMNSr-VrIg-cX-E4ifwf8KTPORSCbQy&ab_channel=JavaInUse)</sup>

`@Transactional` Annotation in Spring: `@EnableTransactionManagement`

[Java Persistence API](http://en.wikipedia.org/wiki/Java_Persistence_API) comes with a thorough concurrency control mechanism, supporting both implicit and explicit locking. The implicit locking mechanism is straightforward and it relies on:

 * **Optimistic locking**: Entity [state changes](https://vladmihalcea.com/a-beginners-guide-to-jpahibernate-flush-strategies/) can trigger a `version incrementation`
 * **Row-level locking**: Based on the current running [transaction isolation level](https://vladmihalcea.com/a-beginners-guide-to-transaction-isolation-levels-in-enterprise-java/), the `INSERT/UPDATE/DELETE` statements may `acquire exclusive row locks`

<details><summary><code>@Transactional</code> at Class-Level vs Method-Level in Spring
<ul><li>Priority: <code>Method-level > Class-level</code>. Method annotation always wins.</ul></summary>

<br/><hr/>
**Only public methods**: Spring's proxy-based <b><code>AOP only applies @Transactional to public methods</code></b>. Annotating <code>private, protected, or package-private methods has no effect</code>.
<ul> ⚠️ Important Spring Behavior (Proxy Limitation) In Spring:
 <li> Transactions work through AOP proxies.
 <li> Only public methods are transactional by default.
 <li> Self-invocation does NOT trigger transactions.
</ul>
Self-invocation doesn't work:

```java
@Transactional
public class OrderService {
    public void placeOrder() {
        this.cancelOrder();  // ❌ transaction NOT applied — bypasses proxy
    }

    public void cancelOrder() { ... }
}
```
**Interface vs. implementation**: It's recommended to annotate the implementation class, not the interface, since **Spring AOP proxies** the implementation.


<table>
  <tr>
    <th><code>Class-Level</code></th>
    <th><code>Method-Level</code></th>
  </tr>
 
<tr>
<td>
Applying @Transactional at the class level sets the default transaction behavior for all public methods in that class. Every public method gets wrapped in a transaction with the same settings.
<pre lang="java">
@Service
//@Transactional
@Transactional( // Common class-level defaults:
    propagation = Propagation.REQUIRED,   // default
    isolation  = Isolation.DEFAULT,       // default
    readOnly   = false,                   // default
    rollbackFor = RuntimeException.class  // default
)
public class OrderService {
    public void placeOrder() { ... }   // transactional
    public void cancelOrder() { ... }  // transactional
    public void getOrder() { ... }     // transactional
}
</pre></td>
<td>
Only the annotated method participates in a transaction. Other methods are unaffected.
<pre lang="java">
@Service
public class OrderService {
<br/>
    @Transactional
    public void placeOrder() { ... }   // transactional
    @Transactional
    public void cancelOrder() { ... }  // transactional
<br/>
    public void getOrder() { ... }     // NOT transactional
}
</pre></td>
</tr>
<tr>
<td colspan="2">
Best Practice: A widely used pattern is to put <code>@Transactional(readOnly = true)</code> at the class level (safe default for queries), then override with <code>@Transactional (readOnly = false)</code> on write methods:
<pre lang="java">
@Service
//@Transactional                               // default for all methods
@Transactional(readOnly = true)       // safe default — optimizes read queries
public class OrderService {
<br/>
    public void placeOrder() { ... }         // uses class-level default
<br/>
    //@Transactional(readOnly = true) // if @Transactional(readOnly = false) to overrides use this
    public Order getOrder(Long id) { ... }
<br/>
    @Transactional(propagation = Propagation.REQUIRES_NEW)  // overrides
    public void auditOrder() { ... }
<br/>
    @Transactional(rollbackFor = Exception.class)           // overrides
    public void refundOrder() { ... }
}
</pre>
This gives you a performance benefit on reads (Hibernate skips dirty checking) while ensuring writes are properly transactional.
</td>
</tr>
</table>
<hr/>

</details>

| Application Flow | Transaction Flow |
| :--: | :--: |
| ![image](https://github.com/user-attachments/assets/2723553b-c3c1-4e78-bc6d-09d528d23a71) | ![image](https://github.com/user-attachments/assets/8f061ffa-b4f9-4c95-bb60-19f20d747b6d) |

If due to any reason any one of the above action fails then the other action should also be roll backed. So if Employee Information gets inserted but suppose due to some reason persist HealthInsurance is not successful, then Employee Information should also be rollbacked. It means it is all or none for a logical unit of work. Similar will be the case for exitOrganization Method which will be considered as one unit of work.
Spring Boot Transaction Unit


Initially we will not be using any transaction management. By default the spring boot transaction is auto commit. But this is not a good practice we will see why in the next section.

-----

#### [Transaction Propagation](https://www.javainuse.com/spring/boot-transaction-propagation)

```java
@Transactional(propagation=Propagation.REQUIRES_NEW)
@Transactional(propagation=Propagation.SUPPORTS)
```

What is Transaction Propagation?

Any application involves a number of services or components making a call to other services or components. Transaction Propagation indicates if any component or service will or will not participate in transaction and how will it behave if the calling calling component/service already has or does not have a transaction created already.

![](https://www.javainuse.com/static/boot-66-18.JPG)

<!--StartFragment-->
Propagation | Behaviour
-- | --
REQUIRED | Always executes in a transaction. If there is any existing transaction it uses it. If none exists then only a new one is created
SUPPORTS | It may or may not run in a transaction. If current transaction exists then it is supported. If none exists then gets executed with out transaction.
NOT_SUPPORTED | Always executes without a transaction. If there is any existing transaction it gets suspended
REQUIRES_NEW | Always executes in a new transaction. If there is any existing transaction it gets suspended
NEVER | Always executes with out any transaction. It throws an exception if there is an existing transaction
MANDATORY | Always executes in a transaction. If there is any existing transaction it is used. If there is no existing transaction it will throw an exception.

<!--EndFragment-->

-----

#### [Transaction Rollback](https://www.javainuse.com/spring/boot-rollback)

For an application transaction if any action fails then all other actions gets rolled back. Previous [Transaction Management Example](https://www.javainuse.com/spring/boot-transaction) we had tested the **rollback by throwing an unchecked exception**.
 **However in real time scenarios it is the checked exception that gets thrown. These are business exceptions based on some logic**

So how will our transactions behave? **in case of Checked Exceptions? In case of checked exceptions the previously executed transactions do not get rolled back automatically even if we have used transaction annotation**. We need to inform the application how to handle roll back in event of checked exception. This is achieved using the **RollbackFor** annotation.

```java
@Transactional(rollbackFor = InvalidInsuranceAmountException.class)
```

Transaction gets rollback automatically when the exception is of type `unchecked`. For `checked exceptions`/`Business specific checked exception` we need to inform the transaction to get rollback.

| Transaction with checked exceptions, `not informed` to get Rollback<br/>`@Transactional` |  Transaction with checked exceptions, `informed` to get Rollback<br/>`@Transactional(rollbackFor = InvalidInsuranceAmountException.class)` |
| :-- | :-- |
| ![](https://www.javainuse.com/static/roll2-min.JPG) | ![](https://www.javainuse.com/static/roll4-min.JPG) |

-----

#### [Transaction Isolation](https://www.javainuse.com/spring/boot-transaction-isolation)

```java
// Using Transactional annotation we can define any isolation level supported by the underlying database.
@Transactional(isolation = Isolation.SERIALIZABLE)
```

What is Transaction Isolation?

Transaction Isolation defines the database state when two transactions concurrently act on the same database entity. It involves locking of database records. So it describes the behaviour or state of the database when one transaction is working on database entity and then some other concurrent transaction tries to simultaneously access/edit the same database entity.
The ANSI/ISO standard defines four isolation levels. Isolation is one of the ACID (Atomicity, Consistency, Isolation, Durability) properties. So transaction isolation level is not something specific to Spring Framework. Using Spring we can change the isolation level to suit our business logic.

![](https://www.javainuse.com/static/boot-69-5-min.JPG)

Before implementing Isolation Level using Spring, let us first understand isolation levels at Database level.
We will be create a table name employee and using this table try understand the isolation levels-
```sql
CREATE TABLE employee (
  empId VARCHAR(10) NOT NULL,
  empName VARCHAR(100) NOT NULL
);
```
Some of the SQL commands I have used for implementing Isolation Levels are

```sql
//Show existing transaction isolation level if mysql version >= 8
SELECT @@TRANSACTION_ISOLATION;

//Show existing transaction isolation level if mysql version < 8
SELECT @@TX_ISOLATION;

//Set transaction isolation level to serializable. Using same syntax 
//we can set it to other isolation level.
SET SESSION TRANSACTION ISOLATION LEVEL SERIALIZABLE;

//By default auto commit is enabled for mysql transaction. So we will disable it.
SET AUTOCOMMIT=0;

//Start transaction
BEGIN

//Commit transaction
COMMIT
```

The following are the types of Transaction Isolation Levels-

| SERIALIZABLE | REPEATABLE_READ | READ_COMMITTED | READ_UNCOMMITTED |
| :-- | :-- | :-- | :-- |
| _If two transactions are executing concurrently then it is as if the transactions get executed serially i.e the first transaction gets committed only then the second transaction gets executed. This is **total isolation**. So a running transaction is never affected by other transactions. However this may cause issues as **performance will be low and deadlock might occur**._ | _If two transactions are executing concurrently - **till the first transaction is committed the existing records cannot be changed by second transaction but new records can be added.** After the second transaction is committed, the new added records get reflected in first transaction which is still not committed. For MySQL the default isolation level is REPEATABLE_READ.<br/><br/>However the REPEATABLE READ isolation level behaves differently when using mysql. When using MYSQL we are not able to see the newly added records that are committed by the second transaction._ | _If two transactions are executing concurrently - **before the first transaction is committed the existing records can be changed as well as new records can be changed by second transaction.** After the second transaction is committed, the newly added and also updated records get reflected in first transaction which is still not committed._ | _If two transactions are executing concurrently - before the first transaction is committed the existing records can be changed as well as new records can be changed by second transaction.<br/><br/>**Even if the second transaction is not committed the newly added and also updated records get reflected** in first transaction which is still not committed._ |
| ![](https://www.javainuse.com/static/boot-69-2-min.jpg) | ![](https://www.javainuse.com/static/boot-69-1-min.jpg) | ![](https://www.javainuse.com/static/boot-69-4-min.jpg) | ![](https://www.javainuse.com/static/boot-69-6-min.jpg) |

Summary

* **Dirty Reads** - Suppose two transactions - Transaction A and Transaction B are running concurrently. If Transaction A modifies a record but not commits it. Transaction B reads this record but then Transaction A again rollbacks the changes for the record and commits it. So Transaction B has a wrong value.
* **Non-Repeatable Reads** - Suppose two transactions - Transaction A and Transaction B are running concurrently. If Transaction A reads some records. Transaction B modifies these records before transaction A has been committed. So if Transaction A again reads these records they will be different. So same select statements result in different existing records.
* **Phantom Reads** - Suppose two transactions - Transaction A and Transaction B are running concurrently. If Transaction A reads some records. Transaction B adds more such records before transaction A has been committed. So if Transaction A again reads there will be more records than the previous select statement. So same select statements result in different number records to be displayed as new records also get added.


Isolation Level | Dirty Reads | Non-Repeatable Reads | Phantom Reads
-- | -- | -- | --
SERIALIZABLE | This scenario is not possible as the second transaction cannot start execution until the first is committed. They never execute parallelly but only sequentially | This scenario is not possible as the second transaction cannot start execution until the first is committed. They never execute parallelly but only sequentially | This scenario is not possible as the second transaction cannot start execution until the first is committed. They never execute parallelly but only sequentially
REPEATABLE_READ | This scenario is not possible as any existing record change gets reflected only if the transaction is committed. So other transaction will never read wrong value. | This scenario is not possible since any record can be changed only after a transaction has been committed. So multiple select statements before transaction commit will always return same existing records. | This scenario is possible as other transactions can insert new records even if first transaction commit has not taken place.
READ_COMMITTED | This scenario is not possible as any existing record change gets reflected only if the transaction is committed. So other transaction will never read wrong value. | This scenario is possible as other transactions can modify existing records even if first transaction commit has not taken place. | This scenario is possible as other transactions can insert new records even if first transaction commit has not taken place.
READ_UNCOMMITTED | This scenario is possible as any record can be read by other transactions even if the first transaction is not committed. So if first transaction rollbacks the record changes then other transactions will have wrong values | This scenario is possible since any record can be changed even if a transaction is not committed. | This scenario is possible as any record can be inserted even if a transaction is not committed.





-----
