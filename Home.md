#  Learning Cassandra from Basics

### Prerequisite

**What is a Database?**
Database is an integral part of an application, it has the ability to store, organize, and serve data.
With advancements in technology, the amount of data that is needed to be stored is increasing compared to earlier
decades and developers are trying to innovate new ideas to make the database more efficient. Broadly, there are two types of databases: SQL database and NoSQL database.

**What is the difference between SQL and NoSQL?** 
**SQL**(Structured Query Language)is the standard language used with table-based databases. Typically, they are called SQL databases. These databases are also referred as **relational databases** as they storedata items with pre-defined relationships between them. With SQL Programming, we can easily insert, update, search, and delete data in these databases. We need to have a predefined schema for SQL databases. Database schema are skeleton structure that are logical representation of database.
***
*For example: employee_table(employee_id int, employee_name string, salary int, address string)*
***
Employee table can have only four fields as defined in above schema. Popular examples of SQL databases are MySQL, PostgreSQL, Microsoft SQL Server, Oracle Express Edition etc.

**NoSQL** (Not Structured Query Language) doesn't have any predefined structure or schema, most of the time data is document-based with key-value pairs and don't have any schema. They are also referred to as non-relational databases. They are generally stored as flat files. Popular NoSQL databases: MongoDB, BigTable, Cassandra, hbase etc.



References
1. https://www.educative.io/edpresso/a-comparison-sql-or-nosql-databases?affiliate_id=5082902844932096&utm_source=google&utm_medium=cpc&utm_campaign=platform2&utm_content=ad-1-dynamic&gclid=Cj0KCQjw_ez2BRCyARIsAJfg-ksatUg3jAuI086RAvYa4mXOHzo4Ad8kxol85o4uBdKW9lh5Dnvt7N8aAhxBEALw_wcB
