[![Gwen logo](img/gwen-attractor.png)](The-Gwen-Logo)
Accessing and Working with Database Data
========================================

As of version [2.1.0](https://github.com/gwen-interpreter/gwen/releases/tag/v2.1.0), SQL queries can be used to access and bind database data to named attributes in Gwen. The following DSL has been provided for this purpose:

`<attribute> <is|will be> defined by sql "<selectStmt>" in the <dbName> database`

Where:

- `<attribute>` = the name of the attribute to bind the SQL result to
- `<selectStmt>` = the SQL select statement that will fetch the data
- `<dbName>` = the name of the database to execute the query on. This name is also used to configure the database connection (as described below)

This DSL will bind the result of an SQL select query to a named attribute in Gwen. The query should return a result in one field only. If more than one record is returned, then the result in the first record will be returned and the others discarded. If more than one column is returned, then the value in the first column will be returned and all trailing columns will be discarded. For best results, you should narrow the query using a where clause to ensure that only one record and column is returned. If no records are returned, then an error stating that no records were found will be reported. The query will be executed and the result will be bound to the attribute when it is referenced by a step at evaluation time.

## DB Connection Configuration

Before you can bind to any data in a database, you need to first configure the database connection and link it to a name (`<dbName>`).

1. A `gwen.db.<dbName>.driver`[setting](https://github.com/gwen-interpreter/gwen-web/wiki/Runtime-Settings) must be set to the name of the JDBC driver implementation class
2. A `gwen.db.<dbName>.url` [setting](https://github.com/gwen-interpreter/gwen-web/wiki/Runtime-Settings) must be set to the JDBC URL of the database. This vendor dependant URL should include all required connection properties including credentials. See the JDBC documentation for your database.
- Here are some example URL structures:
  - MySQL: 
    - `jdbc:mysql://host/database?user=myUser&password=myPassword` (port: 3306)
    - `jdbc:mysql://host:port/database?user=myUser&password=myPassword`
  - Oracle: 
    - `jdbc:oracle:thin:user/password@host:port:sid` (SID)
    - `jdbc:oracle:thin:user/password@host:port/serviceName` (Service name)
    - `jdbc:oracle:thin:user/password@tnsName` (TNS Name)
3. The `GWEN_CLASSPATH` [environment variable](Runtime-Settings#environment-variables) must be set to include a path to the JDBC driver JAR

## A MySQL Database Example:

The following example configures a MySQL database connection, adds the MySQL JDBC driver to the Gwen classpath, and binds the result of an SQL query to an attribute in Gwen and then uses that value. Step 1 and 2 only need be performed once per database. 

1. Configure the database connection in your [Gwen settings](https://github.com/gwen-interpreter/gwen-web/wiki/Runtime-Settings). In this example, we name our database 'feedback' and use that name in two settings to configure the connection (`<dbName>=feedback`).
    - `gwen.db.feedback.driver = com.mysql.jdbc.Driver`
    - `gwen.db.feedback.url = jdbc:mysql://localhost/feedback?user=myUser&password=myPassword&serverTimezone=UTC&useSSL=false`
2. Set your `GWEN_CLASSPATH` [environment variable](Runtime-Settings#environment-variables) to include the JDBC driver JAR for your database. Multiple JAR entries can be added to this variable if required using the standard classpath delimiter for your platform.
    - Unix: export GWEN_CLASSPATH=/path-to-driver/mysql-connector-java-5.1.40-bin.jar
    - Windows: set GWEN_CLASSPATH c:/path-to-driver/mysql-connector-java-5.1.40-bin.jar
3. Bind a database field and use it in your feature. The example below binds an email address in a database to an attribute named `my email` in Gwen.  The first step defines the SQL binding (ideally, this binding should be defined in [Meta](Meta-Features)) and the second step executes the query and compares the returned value with an expected value.
    - `Given my email is defined by sql "select email from subscribers where name='gweninterpreter'" in the feedback database`
    - `Then my email should be "gweninterpreter@gmail.com"`

## SQL Update Operations

As of [2.10.0](https://github.com/gwen-interpreter/gwen/releases/tag/v2.10.0), SQL inserts, updates, and deletes are supported through the following DSL:
- [`I update the <dbName> database by sql "<updateSmt>"`](https://github.com/gwen-interpreter/gwen-web/wiki/Supported-DSL#i-update-the-dbname-database-by-sql-updatesmt)
---

See also: Associated [blog entry](https://gweninterpreter.wordpress.com/2017/02/13/sql-data-bindings-for-gwen/)

