#### 🧠 JpaEntityUtils — Utility for Entity State Debugging

JpaEntityUtils is a utility class to help inspect and debug the state of JPA entities (`Managed`, `Detached`, or `Transient`) at runtime, particularly useful when troubleshooting issues like:
 * Multiple representations of the same entity...
 * Entity is detached... (Check whether a JPA entity is `managed`, `detached`, or `new`.)
 * Not-null property references a `null` or `transient` value

> 🛠️ API : 📁 `com.github.yash777.myworld.jpa.JpaEntityUtils.java` - `checkEntityState(EntityManager em, Object entity, Long entityId)`

```java
import jakarta.persistence.EntityManager;

@lombok.extern.slf4j.Slf4j
public final class JpaEntityUtils {

    private JpaEntityUtils() {
        // Prevent instantiation
    }

    /**
     * Enable or disable console printing of entity state.
     * Set to false to suppress System.err output.
     */
    public static boolean toPrintSysout = true;

    /**
     * Checks the persistence state of a given JPA entity and logs/prints status.
     *
     * @param em        The EntityManager used to check managed state.
     * @param entity    The JPA entity instance to inspect.
     * @param entityId  The ID of the entity (can be null).
     */
    public static void checkEntityState(EntityManager em, Object entity, Long entityId) {
        if (entity == null) {
            if (toPrintSysout) System.err.println("❌ Provided entity is null.");
            log.warn("❌ Provided entity is null.");
            return;
        }

        Class<?> clazz = entity.getClass();
        String fullClassName = clazz.getName();
        int identityHash = System.identityHashCode(entity);

        boolean isManaged = em.contains(entity);
        boolean hasId = entityId != null;

        if (isManaged) {
            String msg = String.format("✅ %s is MANAGED (fetched from DB) @ %d", fullClassName, identityHash);
            if (toPrintSysout) System.err.println(msg);
            log.debug(msg);
        } else if (hasId) {
            String msg = String.format("⚠️ %s is DETACHED with ID: %d @ %d", fullClassName, entityId, identityHash);
            if (toPrintSysout) System.err.println(msg);
            log.warn(msg);
        } else {
            String msg = String.format("🆕 %s is NEW (transient) @ %d", fullClassName, identityHash);
            if (toPrintSysout) System.err.println(msg);
            log.info(msg);
        }
    }
}
```

⚙️ **Configuring Console Output**: By default, logs and `System.err` are both used.

```
JpaEntityUtils.toPrintSysout = false;
JpaEntityUtils.checkEntityState(entityManager, productCategory, productCategory.getId());
```

🔍 When to Use

 * Before calling `.save(...)` to ensure no detached duplicates are present
 * During debugging of complex object graphs with nested shared entities
 * When resolving issues like:
   * **IllegalStateException**: Multiple representations of the same entity
   * `javax.persistence.EntityExistsException`
   * Hibernate `merge()` inconsistencies

📌 Notes

 * The identityHashCode is used to differentiate different object references even if they represent the same database row (i.e., same ID).
 * Always pair this utility with proper entity resolution logic (e.g., use `EntityManager.merge()`, or resolve shared entities via cache/map).

<details>
  <summary>Example Usage of <code>compRateCardChannelUnits (2) - baseValueChainMaterial - productCategories</code></summary>

<br/>
> ✅ Use Case Recap :  You have a list of `CompRateCardChannelUnit`, each pointing to a `ValueChainMaterial`, which in turn contains a list of `ProductCategory` objects.

These ProductCategory instances are:
 * Sometimes fetched from DB
 * Sometimes mapped manually using MapStruct (i.e., detached)
 * And must be `de-duplicated` and resolved from DB before saving, otherwise Hibernate throws:

```
Multiple representations of the same entity [ProductCategory#83] are being merged
```

📁 `com.github.yash777.myworld.jpa.ValueChainMaterialHandler.java`

```java
package com.github.yash777.myworld.jpa;

import com.---.entities.ProductCategory;
import com.---.entities.ValueChainMaterial;
import jakarta.persistence.EntityManager;
import lombok.RequiredArgsConstructor;
import org.apache.commons.collections4.CollectionUtils;

import java.util.*;
import java.util.stream.Collectors;

@RequiredArgsConstructor
public class ValueChainMaterialHandler {

    private final EntityManager entityManager;
    private final ProductCategoryRepository productCategoryRepository;
    private final ProductCategoryMapper productCategoryMapper;

    /**
     * Resolves and replaces detached ProductCategory entities within a ValueChainMaterial.
     */
    public void resolveProductCategories(ValueChainMaterial valueChainMaterial,
                                         Map<Long, ProductCategory> productCategoryMap) {

        if (CollectionUtils.isEmpty(valueChainMaterial.getProductCategories())) return;

        List<Long> idsToFetch = new ArrayList<>();

        // 1. Detect which IDs aren't already in map
        for (ProductCategory pc : valueChainMaterial.getProductCategories()) {
            if (pc != null && pc.getId() != null && !productCategoryMap.containsKey(pc.getId())) {
                idsToFetch.add(pc.getId());
            }
        }

        // 2. Fetch missing ProductCategories
        if (!idsToFetch.isEmpty()) {
            List<ProductCategory> fetched = productCategoryRepository.findByIdIn(idsToFetch)
                .stream()
                .map(productCategoryMapper::productCategoryModelToProductCategoryEntity)
                .toList();

            for (ProductCategory pc : fetched) {
                productCategoryMap.put(pc.getId(), pc);
            }
        }

        // 3. Replace all with managed instances from the map
        List<ProductCategory> resolvedList = valueChainMaterial.getProductCategories().stream()
            .map(pc -> productCategoryMap.get(pc.getId()))
            .filter(Objects::nonNull)
            .collect(Collectors.toList());

        // Optional: log state
        for (ProductCategory pc : resolvedList) {
            JpaEntityUtils.checkEntityState(entityManager, pc, pc.getId());
        }

        valueChainMaterial.setProductCategories(resolvedList);
    }
}
```
✅ Example Usage in Service Layer

```java
@Autowired
private EntityManager entityManager;

@Autowired
private ProductCategoryRepository productCategoryRepository;

@Autowired
private ProductCategoryMapper productCategoryMapper;

public void processChannelUnits(List<CompRateCardChannelUnit> channelUnits) {
    Map<Long, ProductCategory> productCategoryMap = new HashMap<>();

    ValueChainMaterialHandler handler = new ValueChainMaterialHandler(
        entityManager,
        productCategoryRepository,
        productCategoryMapper
    );

    for (CompRateCardChannelUnit channelUnit : channelUnits) {
        ValueChainMaterial vcm = channelUnit.getBaseValueChainMaterial();
        if (vcm != null) {
            handler.resolveProductCategories(vcm, productCategoryMap);
        }
    }

    // Now safe to save root entity, no detached ProductCategory errors
    compRateCardRepository.save(compRateCard);
}
```

📌 **Real Output (Sample)** - A DB-fetched entity is mapped to a model using MapStruct, but repeated calls inside a loop create separate instances (via **new**), causing multiple representations of the same entity.

```
org.springframework.dao.InvalidDataAccessApiUsageException: Multiple representations of the same entity [com.---.entities.ProductCategory#83] are being merged. Detached: [com.---.entities.ProductCategory@1507998641]; Detached: [com.---.entities.ProductCategory@1498089679]; 
nested exception is java.lang.IllegalStateException: Multiple representations of the same entity [com.---.entities.ProductCategory#83] are being merged. Detached: [com.---.entities.ProductCategory@1507998641]; Detached: [com.---.entities.ProductCategory@1498089679]

ValueChainMaterial :-1.0
⚠️ com.---.entities.ValueChainMaterial is DETACHED with ID: 52 @ 594732926
⚠️ com.---.entities.ProductCategory is DETACHED with ID: 83 @ 1507998641
⚠️ com.---.entities.ProductCategory is DETACHED with ID: 98 @ 1982752910
ValueChainMaterial :null
⚠️ com.---.entities.ValueChainMaterial is DETACHED with ID: 154 @ 1307307756
⚠️ com.---.entities.ProductCategory is DETACHED with ID: 83 @ 1498089679
⚠️ com.---.entities.ProductCategory is DETACHED with ID: 98 @ 108635086

Directly fetched from DB:
✅ com.---.entities.ProductCategory is MANAGED (fetched from DB) @ 187634902
```

🧠 Pro Tip: Also include this in your mapper config:

```java
@Mapper(componentModel = "spring")
public interface ProductCategoryMapper {
    ProductCategory productCategoryModelToProductCategoryEntity(ProductCategoryModel model);
}
```

And ensure that `ProductCategoryRepository.findByIdIn(List<Long>)` returns managed entities (or explicitly merged into context).

</details>

----

#### 📘 JPA ID Generation with MySQL: Full Guide with Transaction & Batch Uploads

🔍 Overview: This document explains how JPA/Hibernate handles ID generation with different strategies, especially in MySQL. It covers:

 * ID strategies (`IDENTITY` vs `SEQUENCE`)
 * Transactions and rollback behavior
 * Batch uploads
 * Sequence mismatch problems
 * Common exceptions
 * Best practices and real-world examples

🧾 ID Generation Strategies in JPA <sup>[**Hibernate ORM Documentation**](https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html#identifiers-generators)</sup>

Strategy | Annotation<br/>`@GeneratedValue(strategy = ? )` | Description | DB Support | Use in MySQL
-- | -- | -- | -- | --
IDENTITY | 🔹 `GenerationType.IDENTITY`<br/> * _Uses the database's auto-increment feature (like `AUTO_INCREMENT` in MySQL)._<br/> * _ID is generated by the database at insert time._<br/> * _No preallocation, so Hibernate can’t batch inserts._ | Uses DB’s `AUTO_INCREMENT` feature | ✅ MySQL,<br/>Oracle (12c+),<br/>PostgreSQL | ✅ Best choice<br/>Native support, best transaction behavior
SEQUENCE | 🔹 `GenerationType.SEQUENCE`<br/> * _Uses a database sequence object (supported by databases like PostgreSQL, Oracle)._<br/> * _Hibernate can pre-fetch IDs, enabling insert batching._<br/> * _Not supported in MySQL (unless emulated)._ | Uses DB `sequence` object | ✅ Oracle, PostgreSQL<br/>🚫 MySQL (emulated via table) | ⚠️ Emulated, not recommended
TABLE | 🔹 `GenerationType.TABLE`<br/> * _Simulates sequence behavior using a special table to store the next ID._<br/> * _Portable across all databases, including MySQL._<br/> * _Slower due to extra reads/writes; avoids native DB features._ | Uses a `separate table` to manage IDs | All DBs (portable, slow) | 🚫 Not used in production

> ⚠️ Problem Scenario: **Using SEQUENCE Strategy in MySQL Can Lead to ID Mismatches and Errors**

 * Since MySQL doesn’t support sequences, Hibernate emulates sequences for MySQL, but this can cause inconsistencies in ID values.
 * **In transactional rollbacks**, sequence values might increase but the actual record insertion rolls back, causing gaps and mismatches.
 * This can trigger exceptions like `DataIntegrityViolationException` or `duplicate key violations`.

👇 Given:

```java
@Id
@GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "idGeneratorSeq")
@SequenceGenerator(
  name = "idGeneratorSeq",
  sequenceName = "adhocpayment_sequence",
  allocationSize = 1,
  initialValue = 6500
)
@Column(name = "Id")
private Long id;
```

👇 DB Data:
```sql
CREATE TABLE `adhocpayment_sequence` (
  `next_val` bigint DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
INSERT INTO `adhocpayment_sequence` VALUES (5);

SELECT MAX(Id) FROM adhocpayment; -- 6311
SELECT * FROM adhocpayment_sequence; -- next_val = 6409
```
❌ Exception Thrown:
```csharp
org.hibernate.exception.ConstraintViolationException: could not execute statement; 
nested exception is javax.persistence.PersistenceException:  Duplicate entry '6223' for key 'adhocpayment.PRIMARY'
```

🧠 Root Cause

Problem | Why It Happens
-- | --
Duplicate entry error | Hibernate tries to use a manually set or stale ID
**next_val > MAX(id)** | Hibernate emulates sequence using a table; values increase even on rollback
Missing inserts | Batch operation failed mid-way but sequence continued
Manual ID setting | Using setId(someId) bypasses JPA's generator

✅ Solution Summary

Problem | Solution | Recommended?
-- | -- | --
next_val ahead of actual ID | Manually reset the sequence table | ⚠️ Temporary fix only
Mismatch from batch failures | Use `IDENTITY` strategy and `AUTO_INCREMENT` | ✅ Best for MySQL
Manually setting ID causes duplicates | Set id = null before persist | ✅ Yes
Emulated sequence in MySQL leads to mismatch | Avoid `SEQUENCE` strategy in MySQL | ✅ Strongly recommended

----

> using `GenerationType.IDENTITY` with MySQL prevents Hibernate from `batching INSERT` statements, because it has to wait for the database to return each generated ID before moving on. This can significantly `reduce performance for bulk inserts`.


When you use `IDENTITY` to automatically generate IDs in your database (like letting the database auto-increment a number for each new row), Hibernate **can't group multiple insert operations together**. This is called **batching—sending many inserts at once**, which is faster.

Why? Because with `IDENTITY`, Hibernate has to wait for the database to give back the ID of each inserted row before it can move to the next one. That slows things down and prevents batching.

But how important this is **depends on your app**:

 * If your app is **not creating lots of new rows** of the same type at once, then this isn’t a big deal.
 * If your app **does create a lot of new rows quickly**, then this could hurt performance.

✅ Problem Recap:
 * `IDENTITY` (`AUTO_INCREMENT`): Hibernate can’t preallocate IDs.
 * Result: `No JDBC batching for inserts` → `slower performance` when inserting many rows.

✅ Workaround Idea (Manual ID Pre-Assignment for Batch Insert)

Instead of letting MySQL generate the IDs via AUTO_INCREMENT (GenerationType.IDENTITY), you:

 * Manually fetch the next available ID (e.g. Get the current max ID from the existing table), then
 * Assign new IDs in memory, and
 * Batch insert all at once using `.saveAll()` or `EntityManager.persist()`.
Yes, this approach can work, with some caveats and best practices.


✅ TL;DR (Simple Summary):
 * `ALTER TABLE ... AUTO_INCREMENT = 100` is native MySQL behavior.
 * `UPDATE ... SET next_val = MAX(id)+1` is used in systems that manually manage IDs, like Hibernate with sequence tables.

✅ 1. **`ALTER TABLE tbl AUTO_INCREMENT = 100;`** (MySQL/MariaDB)
 * This sets the next auto-increment value for a table.
 * For example, if you're inserting rows into a table and it has an AUTO_INCREMENT column (like an id), the next inserted row will get id = 100.

➡️ This is native to MySQL/MariaDB and only works with auto-increment columns.

✅ 2. **`UPDATE adhocpayment_sequence SET next_val = (SELECT MAX(Id) + 1 FROM adhocpayment);`**
 * This is manually updating a sequence table.
 * It’s often used in systems where auto-increment behavior is simulated by the application or framework (like Hibernate’s TABLE generator strategy).
 * Here, you're manually setting the next value for a sequence by checking the max ID already used.

➡️ This is not database-native auto-increment—it's more of an application-managed workaround.

Example: Works only in MySQL/MariaDB (not standard SQL).
```sql
CREATE TABLE adhocpayment (
    id INT AUTO_INCREMENT PRIMARY KEY,
    amount DECIMAL(10,2)
);

INSERT INTO adhocpayment (amount) VALUES (50.00), (75.00); -- IDs 1 and 2

ALTER TABLE adhocpayment AUTO_INCREMENT = 100;

INSERT INTO adhocpayment (amount) VALUES (100.00); -- ID will be 100
```

---

Why Use `AUTO_INCREMENT` (`IDENTITY`) Instead of `SEQUENCE` in MySQL?

> [!IMPORTANT]
> Recommended Setup for MySQL(the best, safest, and most consistent strategy): Use `GenerationType.IDENTITY` with native `AUTO_INCREMENT` instead of emulated sequences.

1. MySQL Does Not Support SEQUENCE Natively

 * MySQL (up to version 8.x) does not have native support for sequence generators like Oracle or PostgreSQL.
 * The `@SequenceGenerator` annotation is mostly used with databases supporting sequences (`Oracle, PostgreSQL`).
 * In MySQL, **ID generation is handled via `AUTO_INCREMENT` columns** (i.e., `GenerationType.IDENTITY in JPA`)

Reference:

> Hibernate documentation:
> "The SEQUENCE strategy requires the underlying database to support sequences. MySQL does not support sequences natively, so using GenerationType.SEQUENCE will not work properly."
> [**Hibernate ORM Documentation**](https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html#identifiers-generators)

🛠 Entity Class (Java)
```java
@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
@Column(name = "Id")
private Long id;
```
🛠 MySQL Table
```sql
SET FOREIGN_KEY_CHECKS=0;

ALTER TABLE adhocpayment 
MODIFY COLUMN Id BIGINT NOT NULL AUTO_INCREMENT;
```
This ensures IDs are generated atomically and natively by MySQL, avoiding transaction and rollback inconsistencies.

This setup ensures:

 * No need for separate `adhocpayment_sequence table`
 * Auto-handling of IDs by MySQL
 * No risk of mismatches on `rollback` or `batch failure`

---

Using SEQUENCE Strategy in MySQL Can Lead to ID Mismatches and Errors

> [!IMPORTANT]
> ⚒️ If you must continue using the current setup (not recommended for MySQL) (_`Temporary Fix: Sequence mismatch, gaps, batch rollback issues`_)

 * Since MySQL doesn’t support sequences, Hibernate emulates sequences for MySQL, but this can cause **inconsistencies in ID values**.
 * In transactional rollbacks, sequence values might increase but **the actual record insertion rolls back, causing gaps and mismatches**.
 * This can trigger exceptions like `DataIntegrityViolationException` or `duplicate key violations`.

🔄 Manually Sync Sequence Table 

```sql
UPDATE adhocpayment_sequence
SET next_val = (SELECT MAX(Id) + 1 FROM adhocpayment);
```
Use this after failed uploads or when `next_val` is clearly ahead of actual data.

> Note: This is only a temporary fix. **The mismatch will return on failed inserts or rollbacks**.

---


> [!IMPORTANT]
> 🧪 Always Set `id = null` Before Persist

```java
AdhocPayment payment = new AdhocPayment();
//payment.setId(6223); // ❌ Bad: Hibernate will try to use this ID directly
payment.setId(null); // ✅ Let Hibernate generate ID via sequence or auto-increment

entity.setAmount(100.00);
entityManager.persist(entity);
```

> [!TIP]
> 🔥 Why?
> If `id != null`, Hibernate assumes it’s an update, or tries to insert with that ID, bypassing auto-generation.
> Real Example: Batch Upload Causing Mismatch - If you manually set id or copy it from another object (e.g., from DTO), you may bypass the generator logic.


----

🔄 Batch Insert Behavior by Strategy

Behavior | IDENTITY (MySQL) | SEQUENCE (MySQL Emulated)
-- | -- | --
ID Generation | DB `auto-increment` | Hibernate queries sequence table
Transaction-safe | ✅ Yes | ❌ No — sequence still increments on rollback
Gaps in ID | ❌ Rare | ✅ Frequent due to rollbacks/failures
Batch support | ✅ Full | ⚠️ Risky, causes mismatch

🧾 Use Case Comparison

Use Case | Best Strategy | Why
-- | -- | --
MySQL Database | `GenerationType.IDENTITY` <br/>`(AUTO_INCREMENT)` | Native support, best transaction behavior
Oracle or PostgreSQL | `SEQUENCE` | Native sequence support
Batch processing (MySQL) | `IDENTITY` | Avoids sequence mismatch
Data migration with known ID ranges | `SEQUENCE` with initialValue | Set starting point after migration
Legacy system needing ID control | `SEQUENCE` (Oracle/PostgreSQL only) | Allows custom ID ranges

🧼 Best Practices

✅ ALWAYS:

 * Set `id = null` before persisting a new entity, `Let DB handle ID generation wherever possible`
 * Use `IDENTITY` for MySQL and `SEQUENCE` for Oracle/PostgreSQL
 * Sync sequence table manually only if using `SEQUENCE` in MySQL (not recommended)

❌ NEVER:

 * Copy or reuse existing IDs when creating new entities
 * Use `GenerationType.SEQUENCE` in MySQL unless you understand the emulation risks
 * Ignore `sequence/table` sync after a batch failure or rollback

----

> Batch Inserts with MySQL: **Workaround Idea (Manual ID Pre-Assignment for Batch Insert)**

using `GenerationType.IDENTITY` with MySQL prevents Hibernate from batching `INSERT` statements, because it has to wait for the database to return each generated ID before moving on. This can significantly reduce performance for bulk inserts.

 1. Get the Current Max ID

Use a query to find the current max value in the target table:

```java
@PersistenceContext
private EntityManager em;

public Long getCurrentMaxId() {
    return em.createQuery("SELECT COALESCE(MAX(e.id), 0) FROM MyEntity e", Long.class)
             .getSingleResult();
}
```
> You can also use a native SQL query if performance matters.

 2. Assign IDs in Memory

Let’s say you want to insert 100 new records:

```java
List<MyEntity> entities = ... // your list of new entities
Long baseId = getCurrentMaxId() + 1;

for (int i = 0; i < entities.size(); i++) {
    entities.get(i).setId(baseId + i);
}
```

 3. Batch Insert

Use Spring Data JPA:

```java
repository.saveAll(entities);  // Hibernate can batch this now
```

Or with JPA manually:

```java
for (int i = 0; i < entities.size(); i++) {
    em.persist(entities.get(i));
    if (i % batchSize == 0) {
        em.flush();
        em.clear();
    }
}
```

⚠️ Important Considerations

🔹 Concurrency Risk

If **multiple threads/processes do this at the same time**, they might assign overlapping IDs (since MAX(id) doesn’t lock rows). To avoid this:
 * ⚙️ Use synchronization at the application level (e.g. synchronized method or lock).

you can `adjust the next auto-increment value after the batch`:

```sql
ALTER TABLE my_entity AUTO_INCREMENT = <max_inserted_id> + 1;
```


----

🧪 Example Entity (Corrected)
```java
@Entity
@Table(name = "User")
public class User extends BaseEntity implements Serializable {

  private static final long serialVersionUID = 1L;
// Implicit sequence
  @Id @Column(name = "Id")
  @GeneratedValue(strategy = GenerationType.SEQUENCE)
  private Long id;

// Named sequence
  @Id @Column(name = "Id")
  @GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "User_Sequence") // generator = sequence-generator
  private Long id;

// Simple @SequenceGenerator with configuration
  @Id @Column(name = "Id")
  @GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "idGeneratorSeq")
// generator = sequence-generator - reference to generator defined below
  @SequenceGenerator(name = "idGeneratorSeq", sequenceName = "User_Sequence", initialValue = 6000, allocationSize = 1) // sequenceName = explicit_user_sequence
  private Long id;

  @ManyToMany
  @JoinTable(
      name = "user_address",
      joinColumns = @JoinColumn(name = "user_id"),
      inverseJoinColumns = @JoinColumn(name = "address_id")
  )
  private List<Address> address;
}
```
Again the mapping specifies `explicit_user_sequence` as the physical sequence name, but it also specifies an explicit allocation-size ("increment by").
