#### Flyway is an open-source database-migration tool <sup>[Redgate Flyway Documentation](https://documentation.red-gate.com/fd/redgate-flyway-documentation-138346877.html)</sup>

There are 2 approaches when it comes to a database build:

 * Full build from scratch [**`flyway:clean`**, **`flyway:migrate`**] – spin up a new, empty database or clean a database dedicated for builds and then apply all the migration scripts to take it from 0 to the latest version

 * Incremental builds [**`flyway:migrate`**] – have an existing database dedicated for builds. Do not clean it. Just run flyway migrate to apply the new migration scripts

All These Migrations file history is maintained in [**`flyway_schema_history`**](https://documentation.red-gate.com/fd/getting-started-with-flyway-184127223.html) table. It will only execute the latest migration file and add its entry in `flyway_schema_history` table.

```sql
select * from flyway_schema_history;
```

| Command & Description | Image |
| :-- | :-- |
|  [**Clean**](https://documentation.red-gate.com/fd/clean-184127458.html): Drops all objects in the configured schemas. If Flyway automatically created them, then the schemas themselves will be dropped when cleaning. | ![image](https://github.com/user-attachments/assets/8151b376-1615-4ee5-b90b-cf42fd436676) |
| [**Migrate**](https://documentation.red-gate.com/fd/migrate-184127460.html):Migrates the schema to the latest version. Flyway will create the schema history table automatically if it doesn't exist. | ![image](https://github.com/user-attachments/assets/ea328763-1cd6-4d33-a227-5d871e27a0ec) |


[Flyway Naming Patterns](https://www.red-gate.com/blog/database-devops/flyway-naming-patterns-matter):
The default naming patterns within Flyway are [documented clearly](https://github.com/Yash-777/MyWorld/wiki/_new#naming). You have a prefix that determines the type of file, whether a **versioned migration** (**`V`**), an undo migration (**`U`**), or a repeatable migration (**`R`**).

Flyway adheres to the following naming convention for migration scripts: `<Prefix><Version>__<Description>.sql`. Example: `V1_1__My_description.sql`											

| Naming Patterns | Description |
| :-- | :-- |
| **`<Prefix>`**     | The default prefix is V, which we can change in the above configuration file using the flyway.sqlMigrationPrefix property. |												
| **`<Version>`**     | Migration version number. Major and minor versions may be separated by an underscore.<br/>The migration version should always start with 1. |												
| **`<Description>`** | Textual description of the migration. A double underscore separates the description from the version numbers.	|
												
Specifying the naming conventions

<!--StartFragment-->

|  |  |
| -- | -- |
| flyway.sqlMigrationPrefix | File name prefix for versioned SQL migrations (default: V), For example, V1_1__My_description.sql if the default naming is used. |
| flyway.sqlMigrationSeparator | File name separator for SQL migrations. The default is a double underscore (__) which would look like V1_1__My_description.sql |
| flyway.sqlMigrationSuffixes | This is a comma-separated list of file name suffixes for SQL migrations. (default: .sql). Using the defaults, this looks like V1_1__My_description.sql. This allows several different suffixes (like .sql, .pkg, .pkb) for easier compatibility with other tools that require specific file types for use. |

<!--EndFragment-->


-----

[Configuration Order](https://documentation.red-gate.com/fd/cli-configuration-order-224919668.html)
Settings are loaded in the following order (higher items in the list take precedence over lower ones): Flyway provides several ways to configure the necessary properties such as `flyway.url`, `flyway.user`, and `flyway.password` for database migrations. These configurations can be provided through

<details>
  <summary>Flyway read the necessary properties in several ways</summary>


1. **Command-line arguments**
    
     You can specify Flyway configuration properties directly in the command-line using -D flags. This is useful when you want to override configuration files or set properties for a single migration run.

    Default Configuration Behavior: Flyway will look for the following default properties:

    ```cmd
    mvn --non-recursive 
    	-Dflyway.url=jdbc:mysql://localhost:3306/ \
    	-Dflyway.user=databaseUser \
    	-Dflyway.password=databasePassword \
    	-Dflyway.schemas=schemaName \
    	flyway:clean flyway:migrate
    ```

    * flyway.url: The JDBC connection URL to the database.
    * flyway.user: The username for database authentication.
    * flyway.password: The password for database authentication.
    * flyway.schemas: The default schemas Flyway will use

2. **Environment variables**
    
    You can configure Flyway using environment variables, which is useful for keeping sensitive data (like passwords) out of the command line or configuration files. Flyway automatically detects certain environment variables for configuration.
    ```env
    export FLYWAY_URL=jdbc:mysql://localhost:3306/mydb
    export FLYWAY_USER=root
    export FLYWAY_PASSWORD=root
    export FLYWAY_SCHEMAS=mydb
    ```
    After setting these variables, you can run Flyway commands without specifying them explicitly:
    ```
    flyway migrate
    ```
    Alternatively, if you're running the migrations with Maven, you can set environment variables before the Maven command to pass them to Flyway:

    ```cmd
    export FLYWAY_URL=jdbc:mysql://localhost:3306/mydb
    mvn flyway:migrate
    ```

3. [**Custom config files**](https://documentation.red-gate.com/fd/flyway-cli-and-api/configuration/configuration-files)
   Flyway allows you to specify custom configuration files for more advanced and persistent configuration management. A custom config file lets you keep your Flyway settings in a separate file that Flyway will read at runtime.

   Example of flyway.conf File: You can create a custom configuration file (e.g., flyway.conf or any other name you specify) and set the necessary properties inside that file:
    ```properties
    flyway.url=jdbc:mysql://localhost:3306/
    flyway.user=root
    flyway.password=root
    flyway.schemas=mydb
    flyway.locations=filesystem:db/migrations
    ```
    You can tell Flyway to use this file by specifying it in the command:

    ```cmd
    mvn flyway:migrate -Dflyway.configFiles=resources/config/flyway.conf
    ```

5. Flyway command-line defaults
    
    Flyway has built-in defaults for many properties. If no value is provided for a specific property, Flyway will fall back on default values.

> This means that if flyway.url is both present in a config file and passed as -url= from the command-line, the command-line argument will take precedence and be used.

</details>

----

> Flyway + Maven [setup](https://documentation.red-gate.com/fd/quickstart-maven-184127578.html) 👇

⚙️ Plugin configuration :  `pom.xml` (plugin + dependencies) with driver specific dependencies `quarkus-jdbc-postgresql, flyway-sqlserver, flyway-mysql, flyway-database-oracle, flyway-database-postgresql, flyway-database-db2, flyway-database-derby, flyway-database-hsqldb`

```xml
<properties>
    <flywaydb.flyway.maven>8.5.13</flywaydb.flyway.maven>
    <mysql.connector.j>8.0.33</mysql.connector.j>
</properties>

<plugin>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-maven-plugin</artifactId>
    <version>${flywaydb.flyway.maven}</version>

    <!-- mvn -Dskip.flyway=true clean install -->
    <executions>
        <execution>
            <id>default-cli</id>
            <phase>none</phase> <!-- Disable default binding -->
            <goals>
                <goal>migrate</goal>
            </goals>
            <configuration>
                <skip>${skip.flyway}</skip> <!-- Skips Flyway when -Dskip.flyway=true -->
            </configuration>
        </execution>
    </executions>

    <!-- Optional inline config (better in .conf file) -->
    <!--
    <configuration>
        <url>jdbc:mysql://localhost:3306/</url>
        <user>root</user>
        <password>root</password>
        <schemas>myapp</schemas>
    </configuration>
    -->

    <dependencies>
        <!-- Core Flyway runtime -->
        <dependency>
            <groupId>org.flywaydb</groupId>
            <artifactId>flyway-core</artifactId>
            <version>${flywaydb.flyway.maven}</version>
        </dependency>
        <!-- JDBC driver MariaDB/MySQL specific support -->
        <dependency>
            <groupId>org.flywaydb</groupId>
            <artifactId>flyway-mysql</artifactId>
            <version>${flywaydb.flyway.maven}</version>
        </dependency>
        <!-- MySQL JDBC driver -->
        <dependency>
            <groupId>com.mysql</groupId>
            <artifactId>mysql-connector-j</artifactId>
            <version>${mysql.connector.j}</version>
        </dependency>
    </dependencies>
</plugin>
```

📄 flyway.conf (external config file)

[Configuration Files](https://documentation.red-gate.com/fd/configuration-files-224003079.html)
See [configuration](https://documentation.red-gate.com/fd/flyway-cli-and-api/configuration/parameters) for a full list of supported configuration parameters.

The default configuration file name is `flyway.conf` and by default it loads configuration files from:

 * `installDir/conf/flyway.conf`
 * `userhome/flyway.conf`
 * `workingDir/flyway.conf`

If we use any other name (e.g `customConfig.conf/myFlywayConfig.conf`) as the configuration file, then we have to specify this explicitly when invoking the Maven command: {[workingDirectory](https://documentation.red-gate.com/fd/flyway-cli-and-api/configuration/parameters/flyway/working-directory)}/`resources/config/local/  flyway.conf / myFlywayConfig.conf`

```properties
# Enable schema creation (if the schema doesn't already exist)
flyway.createSchemas=true
# Database connection settings
flyway.url=jdbc:mysql://localhost:3306/
flyway.user=root
flyway.password=root
# Define the schema(s) Flyway should work with (flyway.schemas=schema1,otherschema)
flyway.schemas=schema1
# Optional: Default schema to use for migrations
flyway.defaultSchema=schema1
# Disable placeholder replacement (if not using placeholders in scripts)
flyway.placeholderReplacement=false
```

🚀 Your Current Build Command: Maven command to run:

**Maven Build:** `Flyway (Non-Recursive Clean & Migrate)`
 * **Base Directory:** `${workspace_loc:/my-parent}`
 * **Goals:**

```mvn
mvn --non-recursive \
  -Dclient=IN \
  -Dskip.flyway=true \
  -Dmaven.test.skip=true \
  -Dflyway.configFiles=resources/config/local/flyway.conf \
  -Dflyway.locations=filesystem:resources/mySqlDB/migration/common,filesystem:resources/mySqlDB/migration/env \
  flyway:clean flyway:migrate
```

Notes:
 * Flyway execution is skipped via `-Dskip.flyway=true`
 * Tests are skipped via `-Dmaven.test.skip=true` to bypass migrations during normal builds.
 * Flyway config and migration paths are manually specified

OutPut:
```
[INFO] --- flyway-maven-plugin:8.5.13:migrate (default-cli) @ MyApp ---
[INFO] Flyway Community Edition 8.0.5 by Redgate
[INFO] Database: jdbc:mysql://localhost:3306/ (MySQL 8.0)
[INFO] Creating schema `schema1` ...
[INFO] Creating Schema History table `schema1`.`flyway_schema_history` ...
[INFO] Current version of schema `schema1`: null
```


----

On upgrading flyway core module faced following issue: Add **`JDBC driver MySQL specific dependencies`**

> Failed to execute goal `org.flywaydb:flyway-maven-plugin:8.5.13:clean (default-cli) on project MyApp: org.flywaydb.core.api.FlywayException: No database found to handle jdbc:mysql://localhost:3306/` -> [Help 1]

To resolve this we have added dependency `flyway-mysql` in plugin.


---

The filenames `V1.1.1__schema.sql` and `V1.1.2__migration.sql` are valid for Flyway, as long as you're using **`Flyway 5.0 or later`**, which supports semantic versioning (e.g., `1.1.1`).

✅ Common File Naming Pattern

```php-template
V<version>__<action_or_description>.sql
```

So descriptive in the filename: `__schema`, `__migration` are okay, but better to name by purpose:
`__create_users_table`, `__update_user_roles`, etc.

 * `V1.1.1__schema.sql` → ✔ valid     
 * `V1.1.2__migration.sql` → ✔ valid  - Avoid generic names like: `V1__migration.sql` ❌ (Too vague)

`V1.1.1__schema.sql`
```sql
-- Create 'users' table
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    email VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Alter 'users' table to add 'is_active' column
ALTER TABLE users ADD COLUMN is_active BOOLEAN DEFAULT TRUE;

-- Optionally delete any existing dummy or unwanted user records
DELETE FROM users WHERE username = 'temp_user';
```
`V1.1.2__migration.sql`
```sql
-- Insert new user records
INSERT INTO users (username, email) VALUES 
('john_doe', 'john@example.com'),
('jane_doe', 'jane@example.com');

-- Update existing user record
UPDATE users 
SET email = 'john_updated@example.com' 
WHERE username = 'john_doe';
```

🛠 Best Practices

 * Use Semantic Versioning only if needed:
   * Keep it simple with `V1, V2, V3` unless multiple migrations are released per feature or sprint.
   * Use `V1.1.1` only if you want very granular version tracking.
 * Be descriptive in the filename:
   * `__schema`, `__migration` are okay, but better to name by purpose: `__create_users_table`, `__update_user_roles`, etc.
 * Avoid generic names like:
   * `V1__migration.sql` ❌ (Too vague)
   * `V1.2__changes.sql` ❌ (Unclear what the change is)
 * Keep file names lowercase with underscores:
   * This avoids inconsistencies across platforms and keeps Git diffs clean.

📁 Directory Example

```pgsql
flyway/sql/
├── V1__init_schema.sql
├── V1.1__create_users_table.sql
├── V1.2__insert_seed_data.sql
├── V1.3__alter_users_table.sql
├── V1.4__update_emails.sql
```