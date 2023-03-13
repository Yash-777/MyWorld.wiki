
```sql
update Orders
    set customer_id = 2
    where order_id = 1;

----


#### Introduction to Databases and SQL <sup>[programiz.com](https://www.programiz.com/sql/database-introduction)</sup>
A database is an organized collection of data so that it can be easily accessed. To manage these databases, Database Management Systems (DBMS) are used.

> Types of DBMS

In general, there are two common types of databases:

 * Non-Relational
 * Relational

---

<table>
  <tr>
    <th>Non-Relational Database Management System (Non-RDBMS)</th>
    <th>Relational Database Management System (RDBMS)</th>
  </tr>

<tr>
<td>In Non-RDBMS, data is stored in <b>key-value pairs</b>.
<br/>Commonly used Non-RDBMS: MongoDB, Amazon DynamoDB, Redis, etc.
</td>
<td>In RDBMS, data is stored in <b>tabular format</b>.
<br/>Commonly used RDBMS: MySQL, PostgreSQL, MSSQL, Oracle etc.
<br />
The first row is the attributes of the table. Each row after that contains the data of a customer.

In RDBMS, two or more tables may be related to each other. Hence the term "Relational". For example,


</td>
</tr>

<tr>
<td>
<img src="https://user-images.githubusercontent.com/17373064/224733581-68ea33d8-ed99-49b6-8ded-1684e94083e3.png" alt="image">
</td>
<td>
<img src="https://user-images.githubusercontent.com/17373064/224734519-6fb13055-72e7-4b8c-8b54-afce6e8b20e2.png" alt="image">
</td>
</tr>

</table>

> Tables: Customers, Orders, Shippings

customer_id | first_name | last_name | age | country |  |  order_id | item | amount | customer_id |  | shipping_id | status | customer
-- | -- | -- | -- | --                               | -- |  -- | -- | -- | --                    | -- | -- | -- | --
1 | John | Doe | 31 | USA                            |  |  1 | Keyboard | 400 | 4                 |  | 1 | Pending | 2
2 | Robert | Luna | 22 | USA                         |  |  2 | Mouse | 300 | 4                    |  | 2 | Pending | 4
3 | David | Robinson | 22 | UK                       |  |  3 | Monitor | 12000 | 3                |  | 3 | Delivered | 3
4 | John | Reinhardt | 25 | UK                       |  |  4 | Keyboard | 400 | 1                 |  | 4 | Pending | 5
5 | Betty | Doe | 28 | UAE                           |  |  5 | Mousepad | 250 | 2                 |  | 5 | Delivered | 1


> Note: To access data from these relational databases, SQL (**Structured Query Language**) is used.

-----


#### SQL LIMIT Clause, SQL LIMIT With OFFSET Clause

The LIMIT keyword is used with the following database systems:

 * MySQL
 * PostgreSQL
 * SQLite

The OFFSET keyword is used to specify starting rows from where to select rows.

----

#### SQL IN Operator, SQL NOT IN Operator

The **IN operator** is used with the [WHERE](https://www.programiz.com/sql/select) clause to match values in a list.

The **NOT IN operator** returns is used to exclude the rows that match values in the list. It returns all the rows except the excluded rows.

```sql
SELECT first_name, country
    FROM Customers
    WHERE country IN ('USA', 'UK');

SELECT first_name, country
    FROM Customers
    WHERE country NOT IN ('UK', 'UAE');
```
> SQL IN Operator With Subquery: Suppose we want details of customers who have placed an order. Here's how we can do that using a subquery,

```sql
SELECT customer_id, first_name FROM Customers 
    WHERE customer_id NOT IN (
      SELECT customer_id
      FROM Orders
    );   
```

customer_id | first_name
-- | --
5 | Betty

```sql
SELECT customer_id, first_name FROM Customers 
    WHERE customer_id IN (
      SELECT customer_id
      FROM Orders
    );
```

customer_id | first_name
-- | --
1 | John
2 | Robert
3 | David
4 | John

```sql

-- Descending top 3 records
select first_name, age from Customers 
    order by age 
    desc limit 0, 3; -- 0,1,2 decending records
-- Second highest record
select first_name, age from Customers 
    order by age 
    desc limit 1, 1; -- 1 decending records

-- Second highest record
SELECT first_name, MAX(age) FROM Customers 
    WHERE age < (SELECT MAX(age) FROM Customers);

select MAX(age) from Customers 
    where age NOT IN ( select MAX(age) from Customers );
```

----



