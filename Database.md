Simplify Db is composed of three main components defined by these interfaces:
* Simplify_Db_DatabaseInterface: represents the DBMS
* Simplify_Db_QueryObjectInterface: defines a fluent interface for writing and executing queries
* Simplify_Db_QueryResultInterface: defines an interface for retrieving the result of a query

Together, they provide a [fluent interface](http://en.wikipedia.org/wiki/Fluent_interface) that makes it easier to write database queries.

Simplify implements these interfaces using PDO.