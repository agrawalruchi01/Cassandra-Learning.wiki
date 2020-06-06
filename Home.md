#  Learning Cassandra from Basics

### Prerequisite

**What is a Database?**
Database is an integral part of an application [1], it has the ability to store, organize, and serve data.
With advancements in technology, the amount of data that is needed to be stored is increasing compared to earlier
decades and developers are trying to innovate new ideas to make the database more efficient. Broadly, there are two types of databases: SQL database and NoSQL database.

**What is the difference between SQL and NoSQL?** 
**SQL**(Structured Query Language) is the standard language used with table-based databases. Typically, they are called SQL databases. These databases are also referred as **relational databases** as they store data items with pre-defined relationships between them. With SQL Programming, we can easily insert, update, search, and delete data in these databases. We need to have a predefined schema for SQL databases. Database schema are skeleton structure that are logical representation of database.
***
*For example: employee_table(employee_id int, employee_name string, salary int, address string)*
***
Employee table can have only four fields as defined in above schema. Popular examples of SQL databases are MySQL, PostgreSQL, Microsoft SQL Server, Oracle Express Edition etc.

**NoSQL** (Not Structured Query Language) doesn't have any predefined structure or schema, most of the time data is document-based with key-value pairs and don't have any schema. They are also referred to as non-relational databases. They are generally stored as flat files. Popular NoSQL databases: MongoDB, BigTable, Cassandra, hbase etc.

| SQL  | NoSQL |
| ------------- | ------------- |
| Table Based Databases | Document-based databases |
| Predefined Schema  | No Predefined Schema  |
| Use SQL language | Focused on a collection of document |
| Vertically scalable - means increase the database capacity and power by adding more resources like CPU, RAM to the existing machine | Horizontal Scaling - means increase database capacity and power by adding more machines to the existing pool of hardware|
| Follow **ACID Properties**[2]: * **Atomicity** - All changes are performed as single operation, either all are applied or none are applied, **Consistency** - Data is in a consistent state when transaction start and end, **Isolation** -The intermediate state of a transaction is invisible to other transactions, transactions that run concurrently appear to be serialized,  **Durability** - After a transaction successfully completes, changes to data persist and are not undone, even in the event of a system failure. | Follows **CAP theorem**:  **Consistency** - All the machines in the database network should have the same data, **Availability**- Data is available 100% of the time, **Partition Tolerance** - the system does not fail, regardless of if messages are dropped or delayed between nodes in a system, CAP theorem says that a distributed database system can only guarantee two out of these three characteristics.

**Note:** It's not that SQL can't be used for a distributed system, it can be made to run for the distributed system but the eventual consistency and partition tolerance, availability has to be maintained by database administrator, but NoSQL databases are designed for distributed system, they have these inbuilt capabilities for handling above properties.

## Cassandra
Cassandra is a NoSQL database used for distributed systems. It's maintained by Apache Software Foundation, hence referred to as Apache Cassandra. It was developed at Facebook for inbox search and later incubated by Apache.

The design goal of Cassandra is to handle huge amounts of data across multiple machines without any single point of failure. Data is distributed across various machines.

### Terminology Used
**Node** - Its the place where data is stored. For simplicity, node is a fully functional machine which is having data stored on it and is connected to other machines in the system.

**Cluster** - Cluster is a collection of related nodes. For simplicity, its collection of machines having data stored on them.

When I say a collection of machines, it's not necessary that they have to be in the same physical location, it can be distributed across locations. To better understand, lets first understand what is a Data Center?

**Data Center(DC)** - Datacenter is basically a physical location, a room/building where machines are kept.
We might have multiple such locations lets say one in India, US and Germany. These data centers have many machines. Let's say to create cassandra cluster with 9 nodes, we picked up 3 nodes(machines) each from India, US and Germany data centers. Now this cluster is collection of 9 nodes(machines)from 3 different datacenters.

Cluster can be reiterated as a collection of nodes related to each other that consist of one or more datacenters.

https://24b4dt1v60e526bo2p349l4c-wpengine.netdna-ssl.com/wp-content/uploads/2020/03/pasted-image-0.png





**CQL** - Cassandra query language, like SQL, CQL is the query language to query the data in cassandra database. (we will discuss it in detail later)

References
1. https://www.educative.io/edpresso/a-comparison-sql-or-nosql-databases?affiliate_id=5082902844932096&utm_source=google&utm_medium=cpc&utm_campaign=platform2&utm_content=ad-1-dynamic&gclid=Cj0KCQjw_ez2BRCyARIsAJfg-ksatUg3jAuI086RAvYa4mXOHzo4Ad8kxol85o4uBdKW9lh5Dnvt7N8aAhxBEALw_wcB
2. https://www.ibm.com/support/knowledgecenter/SSGMCP_5.4.0/product-overview/acid.html
