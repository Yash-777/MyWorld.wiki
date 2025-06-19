Here's a detailed explanation of SQL indexing in relation to your example, covering performance, behavior, and how SQL engines optimize queries.

#### SQL Server index structure <sup>[sqlshack.com](https://www.sqlshack.com/sql-server-index-structure-and-concepts/) [MySQL Visual Explain Plan](https://dev.mysql.com/doc/workbench/en/wb-performance-explain.html)</sup>

SQL indexing is a crucial technique for optimizing database performance, especially for large tables and frequently executed queries. It's akin to creating an index in a book, allowing the database system to quickly locate specific data without scanning the entire table.

_Imagine a giant library without any kind of catalog or organization. If you wanted to find a specific book, you'd have to walk through every aisle, pull out every book, and check its title. This is like a database without an index._

_Now, imagine that same library with a detailed index in the front. You look up the book title, and the index tells you exactly which shelf and row it's on. This is what an index does for your database._

----

> **What is SQL Indexing?** <sup>`Youtube`: [`Key/RID lookup`](https://www.youtube.com/watch?v=C6XXKFz07D0), [Unique Index](https://www.youtube.com/watch?v=VzpVrlmoPvU), [**`Clustered/Non-Clustered Index`**](https://www.youtube.com/watch?v=YuRO9-rOgv4)</sup>

An SQL index is a special lookup table that the database search engine can use to speed up data retrieval. It's like an alphabetical list of terms, with pointers to where they can be found.

   * **Read Performance Improvement:** When you ask MySQL to find something, it first checks if there's an index that can help. If there is, it uses the index to quickly pinpoint the location of the data, instead of scanning through every single record. This is how it dramatically improves "read" (SELECT) performance.
      * How MySQL Converts SQL to Native and Fetches Records: When you write a SQL query like SELECT * FROM feature WHERE name = "Card View";, MySQL goes through several steps:
         * Parsing: MySQL first reads and understands your SQL query. It checks for syntax errors.
         * Optimization: This is where the magic happens! MySQL's "optimizer" (a smart piece of software) looks at your query and the available indexes. It tries to figure out the fastest way to get the data. It considers:
            * Which indexes exist?
            * How selective is the WHERE clause (how many rows will it likely match)?
            * What's the cost of using an index versus a full table scan?
            * Based on these factors, the optimizer generates an "execution plan." This plan is like a detailed instruction manual for fetching the data.
         * Execution: MySQL then follows the execution plan.
            * **Without an Index (`Table Scan`):** If there's no suitable index, MySQL will perform a "full table scan." This means it literally goes through every single row in the feature table, one by one, checking if name equals "Card View". This is slow for large tables.
            * **With an Index (`Index Lookup`):** If there's an index on the name column, MySQL will:
               * Go to the index.
               * Quickly find "Card View" in the index (indexes are typically stored in a highly organized way, like a B-Tree, which allows for very fast lookups).
               * The index entry for "Card View" contains "pointers" (or direct references) to the actual rows in the feature table where "Card View" exists.
               * MySQL then directly jumps to those specific rows to retrieve the data. This is significantly faster.
   * **Write Performance (Lack of Performance):** While indexes are great for reading, they come with a cost for writing (INSERT, UPDATE, DELETE).
      * Whenever you add, change, or remove a record, MySQL not only has to update the actual data in the table but also needs to update all the indexes that involve those columns.
      * This extra work means that INSERT, UPDATE, and DELETE operations can be slower on tables with many indexes. It's a trade-off: faster reads for slightly slower writes.


----

Here are the possible steps involved in SQL indexing, from planning to maintenance:

 I. Planning and Design (Before Creation)

 1. **Identify Candidate Columns:**
     * **Frequently queried columns**: Columns used in `WHERE`, `JOIN`, `ORDER BY`, and `GROUP BY` clauses are prime candidates.
     * **Columns with high selectivity**: Columns with a wide range of distinct values (e.g., `product_id`, `customer_name`) are better candidates than columns with few distinct values (e.g., `gender`).
     * **Foreign key columns**: Indexing foreign key columns significantly improves join performance.
     * **Primary keys**: A clustered index is often automatically created on primary key columns, as they uniquely identify rows and are frequently used for lookups.
     * **Columns with low `NULL` values**: Indexes generally work better on columns that don't contain many `NULL` values.

 2. **Understand Query Patterns:**

     * **What kind of queries are being run?** Are they mostly SELECT statements? Are there many `INSERT`, `UPDATE`, or `DELETE` operations? Indexes improve `SELECT` performance but can slow down write operations due to the overhead of maintaining the index structure.
     * **What are the most critical queries in terms of performance?** Focus on optimizing these first.

 3. **Choose the Right Index Type:**

     * **Clustered Index:**
         * Determines the **physical order of data in the table**.
         * **A table can have only one clustered index**.
         * Best for range queries or when data needs to be retrieved in a specific sorted order.
         * Often **created automatically on the primary key**.
     * **Non-Clustered Index:**
         * Does **not affect the physical order of data**.
         * Creates a separate data structure with pointers to the actual data rows.
         * A table **can have multiple non-clustered indexes**.
         * Good for improving performance on queries that filter or sort based on columns not included in the clustered index.
     * **Unique Index:**
         * Ensures that all values in the indexed column(s) are unique.
         * Can be clustered or non-clustered.
         * Used for data integrity as well as performance.
     * **Composite/Multi-column Index:**
         * Created on two or more columns.
         * Useful for queries that filter or sort on multiple columns together. The order of columns in the composite index matters.
     * **Filtered Index (SQL Server specific):**
         * Indexes a subset of rows in a table, based on a `WHERE` clause.
         * Reduces index size and maintenance overhead for specific queries.
     * **Other specialized index types:** (e.g., Full-text indexes for searching text, spatial indexes for geographic data, XML indexes for XML data).
 4. **Consider the Trade-offs:**
     * **Storage Space:** Indexes require additional disk space.
     * **Write Performance:** `INSERT`, `UPDATE`, and `DELETE` operations can be slower as the index needs to be updated.
     * **Maintenance Overhead:** Indexes need to be maintained (reorganized/rebuilt) over time to reduce fragmentation.

II. Creation of Indexes

 1. **Syntax: Use the CREATE INDEX statement. The basic syntax is:**
   ```sql
   CREATE [UNIQUE] [CLUSTERED | NONCLUSTERED] INDEX index_name
   ON table_name (column1 [ASC|DESC], column2 [ASC|DESC], ...);
   ```

   * **index_name:** A descriptive name for your index.
   * **table_name:** The table on which the index is to be created.
   * **column1, column2, ...:** The columns to include in the index. You can specify ascending (ASC) or descending (DESC) order.
 
 2. **Execution:** Run the `CREATE INDEX` command in your database management system (DBMS). This process can take time for large tables, especially if it's a clustered index (as it involves physically reordering the data).

III. Monitoring and Maintenance (After Creation)

 1. **Monitor Index Usage:**

   * Use database-specific tools or Dynamic Management Views (DMVs) (e.g., `sys.dm_db_index_usage_stats` in SQL Server) to track how frequently indexes are being used by queries.
   * Identify unused or underutilized indexes.
 2. **Analyze Query Execution Plans:**
   * Use **`EXPLAIN`** (`PostgreSQL`, `MySQL`) or **`SHOW PLAN`** (`SQL Server`) to see how the database optimizer is using (or not using) your indexes. This helps in understanding if your indexes are effective.
 3. **Identify and Address Fragmentation:**
   * Over time, as data is inserted, updated, and deleted, indexes can become fragmented. Fragmentation can degrade query performance.
   * Monitor fragmentation levels (e.g., `sys.dm_db_index_physical_stats` in SQL Server).
 4. **Perform Index Maintenance:**
   * **Reorganize Index:** A lighter operation that defragments the index without rebuilding it from scratch. It reorders the leaf-level pages of the index. (e.g., `ALTER INDEX ... REORGANIZE` in SQL Server).
   * **Rebuild Index:** A more intensive operation that drops and re-creates the index. This removes fragmentation completely and can improve performance more significantly. (e.g., `ALTER INDEX ... REBUILD` in SQL Server).
Automate these tasks using scheduled jobs or maintenance plans.
 5. Remove Unnecessary Indexes:
   * If an index is not being used or is providing little to no performance benefit, it's best to remove it to reduce storage overhead and improve write performance.
   * Use the `DROP INDEX` statement:
   ```sql
   DROP INDEX index_name ON table_name; -- SQL Server
   DROP INDEX index_name; -- PostgreSQL, Oracle
   ALTER TABLE table_name DROP INDEX index_name; -- MySQL
   ```
 6. Review and Re-evaluate:
   * Regularly review your indexing strategy as your data and query patterns evolve.
   * Adjust indexes as needed based on performance analysis and business requirements.
 
By following these steps, you can effectively implement and manage SQL indexes to significantly improve the performance of your database applications.

