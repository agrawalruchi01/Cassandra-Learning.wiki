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


### Introduction

Cassandra is a NoSQL database used for distributed systems. It's maintained by Apache Software Foundation, hence referred to as Apache Cassandra. It was developed at Facebook for inbox search and later incubated by Apache.

The design goal of Cassandra is to handle huge amounts of data across multiple machines without any single point of failure. Data is distributed across various machines.

### Terminology Used
**Node** - Its the place where data is stored. For simplicity, node is a fully functional machine which is having data stored on it and is connected to other machines in the system.

**Cluster** - Cluster is a collection of related nodes. For simplicity, its collection of machines having data stored on them.

When I say a collection of machines, it's not necessary that they have to be in the same physical location, it can be distributed across locations. To better understand, lets first understand what is a Data Center?

**Data Center(DC)** - Datacenter is basically a physical location, a room/building where machines are kept.
We might have multiple such locations lets say one in India, US and Germany. These data centers have many machines. Let's say to create cassandra cluster with 9 nodes, we picked up 3 nodes(machines) each from India, US and Germany data centers. Now this cluster is collection of 9 nodes(machines)from 3 different datacenters.

**Note: Data Center is physical location that may not hold true in all cases, but for simplicity/understanding it we can consider it, as while working what we will see is just ip address.**

A cluster can be reiterated as a collection of nodes related to each other that consist of one or more data centers. Refer below image for cluster of 5 Nodes.

![](https://www.plantuml.com/plantuml/svg/SoWkIImgAStDuUBAoqz9LL1oJYmkJinBAKhq0t8D5JGyyr8o4pML51AB5HmLb7CoqpDAqejIK_EmAJTIq0WDXgXrWggjJCt9oI_7fjWOeTYPe68J1GttrABSnBnAY0uNg8wadD9KREfDKHpkYk9mHmKRNJi59oudCEtCvGocNRXSmBGhbokOTkG20eVKl1HWs000)

**Rack**- Logical distribution of nodes within a single data center.

![](https://www.plantuml.com/plantuml/svg/VP7B2i9034Nt-OfGDtNXeWzTYVGjRbmeVa2qGorEfz87KiH_TvmMPAGrcvl0oRs1U7L3LTCM7EvqkL76q3Z8nZBm2Q9CvHXINPD8AzhBqK9p9zASvWPIZJxEU9vTcwnYJ8pXImsFDVob9zeJYJQQfsE_7mpx7UEyV8p1pXSETVWdpPb8Msa79_yETYSiN3Ith2f8TBr9D9YSUSka1u2FwyK6OmYKXX0gZI1Ica2iD814gG-VyfX8vPFU)

***

### Data Replication in Cassandra

**Need for Data Replication?** Let's say I have a File(file1.txt) and it's stored only in CassandraNode1 and for some reason, CassandraNode1 is down, we won't be able to get the data which is stored in file1. So to save us from data loss, Cassandra has Data Replication policy, using which data will be replicated on multiple Cassandra nodes, which means the same data will be saved at multiple nodes lets say we store file1 at CassandraNode1 and CassandraNode3. So if one of the nodes goes down, its replica(copy) can be used.

**Different Replica Strategy Supported By Cassandra**
1. Simple Strategy
2. Local Strategy
3. Network Topology Strategy

* **Simple Strategy** - Data will be replicated across nodes in the same datacenter only
* **Local Strategy** - Used for Cassandra internal storage, we can never configure this strategy for external data. It is not permissible to create a database with LocalStrategy class if we will try to create such a database then it would give an error like “LocalStrategy is for Cassandra’s internal purpose only”.
* **Network Topology Strategy** - Data will be replicated across nodes in different data centers.Highly recommended for most deployments.

**Replication factor** - Number of replicas across the cluster is referred to as the replication factor.
A replication factor of 1 means that there is only one copy of data. A replication factor of 2 means two copies of data, where each copy is on a different node. All replicas are equally important; there is no primary or master replica. As a general rule, the replication factor should not exceed the number of nodes in the cluster. However, you can increase the replication factor and then add the desired number of nodes later. When replication factor exceeds the number of nodes, writes are rejected, but reads are served as long as the desired consistency level can be met[3].

(We will see later how to configure Replicaton Strategy and Replication Factor while creating database)

***

### Cassandra Data Model and CQL

#### Terms
**KeySpace** - Keyspace is the entity/namespace that is used to store the data, it is analogous to the database in SQL(relation database).

**Column Family** - Column Family is the collection of rows

**Row**- Row is collection of columns

**Column** - Column is Key Value Pair

![](https://www.plantuml.com/plantuml/svg/hPB12i8m38RlUugyW8VDdMKWUF4eUAzRd8Mq6JL5nzYxkofgPTrDA1I-B-GF8TLLb1DlA2Cy2mY3q-r5eD4EQz5iC-4ku1EBi8bu-9Lj2M5B_YheO8ZO7lj3fseSCe2eaicRdJAQ-Xo2WjWwlkKpM3FDuREFdJBIugZ8uqjzAc6rcTinaLOig6cw8ZNTEi7ARuznQG75Um6_6MKguvvW_R_d7BFfLMYRS0qF)

For each column family, don’t think of a relational table. Instead, think of a nested sorted map data structure. A nested sorted map is a more accurate analogy than a relational table, and will help you make the right decisions about your Cassandra data model[4].

Map<RowKey, SortedMap<ColumnKey, ColumnValue>>

![](https://teddyma.gitbooks.io/learncassandra/content/assets/sortedmap.jpg)

**CQL** - Cassandra query language, like SQL, CQL is the query language to query the data in cassandra database. (we will discuss it in detail later)

**What is data modeling?** Data modeling is the process of identifying entities and their relationships. In relational databases, the relationship between tables is determined using foreign keys but in Cassandra, there is no way to create a relationship between two tables(column family). Hence all the data which is required by a particular query is kept in a single table. Hence we can say that the Cassandra data model is **query-driven**,

***
### Cassandra Installation 

Prerequisite 

**Install Java** 

Check existence of java by using below command
```
java -version

openjdk version "1.8.0_252"
OpenJDK Runtime Environment (AdoptOpenJDK)(build 1.8.0_252-b09)
OpenJDK 64-Bit Server VM (AdoptOpenJDK)(build 25.252-b09, mixed mode)

```
**Install Java** https://www.oracle.com/java/technologies/javase/javase7-archive-downloads.html``
Note: Cassandra is not supported on all the versions of java, in case of issues check for compatible java version
(a simple google search will help)

Set JAVA_HOME

**On MAC**
```
 export JAVA_HOME=/Library/Java/JavaVirtualMachines/adoptopenjdk-8.jdk/Contents/Home/
 echo $JAVA_HOME
 export PATH=$PATH:$JAVA_HOME/bin
```

**On Linux**
```
export JAVA_HOME = /usr/local/jdk1.7.0_71
export PATH = $PATH:$JAVA_HOME/bin
```

**On Windows(temporarily for a command prompt)**
```
set JAVA_HOME="C:\Program Files\Java\jdk1.7.0_71"
set PATH=%PATH%:%JAVA_HOME%/bin
echo %PATH%
```
**Permanent Path set Refer below**
Setting JAVA_HOME path in windows - https://confluence.atlassian.com/doc/setting-the-java_home-variable-in-windows-8895.html

### Download Cassandra
https://cassandra.apache.org/download/

Unzip Cassandra using 
tar zxvf apache-cassandra-3.0.20-bin.tar.gz.

Create a new directory named cassandra and move the contents of the downloaded file to it as shown below.
```
$ mkdir Cassandra
$ mv apache-cassandra-3.0.20/* cassandra.
```

**Inside Cassandra there will be bin folder**
```
/Users/<UserName>/cassandra/apache-cassandra-3.0.20
cd /Users/<UserName>/cassandra/apache-cassandra-3.0.20
```
**Start Cassandra Server**
```
./bin/cassandra
```

Inside bin directory there will be cqlsh (Cassandra query language shell), we can run commands on this shell to create, edit, search database
```
:bin $ ls
cassandra          cassandra.in.sh    cqlsh.bat          debug-cql.bat      source-conf.ps1    sstablescrub       sstableupgrade.bat sstableverify      stop-server.bat
cassandra.bat      cassandra.ps1      cqlsh.py           nodetool           sstableloader      sstablescrub.bat   sstableutil        sstableverify.bat  stop-server.ps1
cassandra.in.bat   cqlsh              debug-cql          nodetool.bat       sstableloader.bat  sstableupgrade     sstableutil.bat    stop-server
:bin $ pwd
/Users/<UserName>/cassandra/apache-cassandra-3.0.20/bin
:bin$ ./cqlsh
Connected to Test Cluster at 127.0.0.1:9042.
[cqlsh 5.0.1 | Cassandra 3.0.20 | CQL spec 3.4.0 | Native protocol v4]
Use HELP for help.
cqlsh> 
```

***
### How data is stored in Cassandra?

All Cassandra data is persisted inside the data directory[5]. Default location of data directory is $CASSANDRA_HOME/data/data. On a fresh setup, here’s what data directory looks like:
```
ls -l
system 
system_auth        
system_distributed
system_schema 
system_traces  
```
Each directory in data represents a keyspace. These are internal keyspaces used by Cassandra.

**Important: While using CQL, don't get confused with its similarity with SQL as it looks similar but the internal data model and way data is stored are completely different. For making it easy for the user, the similar syntax is used for CQL**

### Lets create a new keyspace 
CREATE KEYSPACE keyspace1 WITH replication={'class':'SimpleStrategy','replication_factor':1};

Since we have not yet created any table, so you will not see keyspace1 named directory yet in data dir, but you can check Cassandra's system_schema.keyspace table. (**Note: I said earlier that NoSQL database has no schema in general, but Cassandra do have flexible schema support but not fixed schema like SQL, it even supports ACID property**)

```
select * from system_schema.keyspaces where keyspace_name = 'keyspace1';

 keyspace_name | durable_writes | replication
---------------+----------------+-------------------------------------------------------------------------------------
     keyspace1 |           True | {'class': 'org.apache.cassandra.locator.SimpleStrategy', 'replication_factor': '1'}

(1 rows)
```
**(will explain durable_writes meaning in a while)**

**Lets Create Column Family ( table ) in cassandra**

Use the existing created keyspace "keyspace1" for creating table(column family)
```
use keyspace1;

CREATE TABLE user_tracking (
      user_id text,
      action_category text,
      action_id text,
      action_detail text,
 
      PRIMARY KEY(user_id)
);

```
After creating a table in keyspace1, we will an entry in the data directory with the name "keyspace1".
```
ls
keyspace1          system             system_auth        system_distributed system_schema      system_traces
```
***

### Concepts
**Mem tables** When performing write operations, Cassandra stores values inside in-memory data structures called Memtables. These Memtables are flushed to disk whenever one of the configurable thresholds is exceeded.
 
**SSTable (Sorted String Table)** When memtables are flushed, data is written to persistent table structure called an SSTable.

**Commit Log** Its an append only log on disk, Cassandra writes are first written to a commit log (for durability), and then to an in-memory table structure called a memtable. 

![](https://teddyma.gitbooks.io/learncassandra/content/assets/flush_memtable.png)

Cassandra is optimized for write throughput. Cassandra writes are first written to a commit log (for durability), and then to an in-memory table structure called a memtable. A write is successful once it is written to the commit log and memory, so there is very minimal disk I/O at the time of write. Writes are batched in memory and periodically written to disk to a persistent table structure called an SSTable (sorted string table). Memtables and SSTables are maintained per column family. Memtables are organized in sorted order by row key and flushed to SSTables sequentially (no random seeking as in relational databases). Data in the commit log is purged after its corresponding data in the memtable is flushed to the SSTable. The commit log is for recovering the data in memtable in the event of a hardware failure.

SSTables are immutable, not written to again after the memtable is flushed. Consequently, a partition is typically stored across multiple SSTable files So, if a row is not in memtable, a read of the row needs look-up in all the SSTable files. This is why read in Cassandra is much slower than write.

**durable_writes** - If durable_writes property is set to true, then only data will be written to commit log
otherwise it is set to false, data will not be written to commit log, it will be written only to mem table. By default, the property is set to true for keyspace.

### Partitions, Partition Key and Clustering key
Cassandra is a distributed database that stores data across a cluster of nodes. Data which we store in cassandra is partitioned across various nodes in cluster. For determining how data will be partitioned/distributed across nodes, cassandra uses hashing for data distribution.Hashing is a technique used to map data with which given a key, a hash function generates a hash value (or simply a hash) that is stored in a hash table.

**Let's consider example for better understanding**

Four Nodes: Node1, Node2 , Node3, Node4

Consider our hash value range from 1 - 26 and Key with hash value 1 - 7 will be stored in Node1, hash value 8 - 15 in Node2, 16 -22 in Node3 , 23- 26 in Node4.

Consider below key data for magazine
* Magazine1 -> hash_function(Magazine1) = 2 
* Magazine2 -> hash_function(Magazine2) = 17
* Magazine3 -> hash_function(Magazine3) = 6
* Magazine4 -> hash_function(Magazine4) = 26 
* Magaxine5 -> hash_function(Magazine5) = 8

Data for Magazine1 and Magazine 3 will be stored in Node1, Magazine2 in Node3, Magazine 4 in Node4..

### **Partition Key** 

Key which is used in Cassandra for calculating hash to determine on which node data should be stored is called partition key.

In Cassandra a table(column family) is distributed across multiple nodes based on partition key, how to create partition key for table

**Example1**
For below table, the primary key "id" of the table will be used as partition key
```
CREATE TABLE t (
   id int,
   k int,
   v text,
   PRIMARY KEY (id) //=> partition key
);
```
**Example2**
Consider a variation of above table that has two fields constituting the primary key to make a composite or compound primary key.
```
CREATE TABLE t (
   id int,
   c text,
   k int,
   v text,
   PRIMARY KEY (id,c) => only id will be used as partition key
);
```

**Only the first field of primary key that is "id" will be used as partition key.**

**Example3**

**The partition key could be generated from multiple fields if they are grouped as the first component of a primary key.** As another variation of the table, consider a table with the first component of the primary key made of two fields grouped using parentheses.
```
CREATE TABLE t (
   id1 int,
   id2 int,
   c1 text,
   c2 text
   k int,
   v text,
   PRIMARY KEY ((id1,id2),c1,c2) // => both id1 and id2 will be used as partition key
);
```

### Clustering key
Clustering keys are used to sort data within a partition(node).

**How to create clustering key for a table?**
All attributes of PRIMARY KEY other than the first field of PRIMARY KEY constitute clustering key
* In Example 1, PRIMARY KEY (id) => there is no clustering key
* In Example 2, PRIMARY KEY (id,c) => c is the clustering key
* In Example 3, PRIMARY KEY ((id1,id2),c1,c2)  => c1, c2 is the clustering key


### Comparing with Relational Data Model

Relational databases store data in tables that have relations with other tables using foreign keys. A relational database’s approach to data modeling is table-centric. Queries must use table joins to get data from multiple tables that have a relation between them. Cassandra does not have the concept of foreign keys. Cassandra’s data model is based around designing efficient queries; queries that don’t involve multiple tables. Relational databases normalize data to avoid duplication. Apache Cassandra in contrast de-normalizes data by duplicating data in multiple tables for a query-centric data model. If a Cassandra data model cannot fully integrate the complexity of relationships between the different entities for a particular query, client-side joins in application code may be used[6].

### Examples of Data Modeling
As an example, a magazine data set consists of data for magazines with attributes such as magazine id, magazine name, publication frequency, publication date, and publisher. A basic query (Q1) for magazine data is to list all the magazine names including their publication frequency. As not all data attributes are needed for Q1 the data model would only consist of id ( for partition key), magazine name, and publication frequency as shown in Figure.

![](https://cassandra.apache.org/doc/latest/_images/Figure_1_data_model.jpg)

Another query (Q2) is to list all the magazine names by publisher. For Q2 the data model would consist of an additional attribute publisher for the partition key. The id would become the clustering key for sorting within a partition. The data model for Q2 is illustrated in the Figure below.

![](https://cassandra.apache.org/doc/latest/_images/Figure_2_data_model.jpg)

**Data Model Analysis**
The two measures of partition size are the number of values in a partition and partition size on disk. Though requirements for these measures may vary based on the application a general guideline is to keep number of values per partition to below 100,000 and disk space per partition to below 100MB.

References
1. https://www.educative.io/edpresso/a-comparison-sql-or-nosql-databases?affiliate_id=5082902844932096&utm_source=google&utm_medium=cpc&utm_campaign=platform2&utm_content=ad-1-dynamic&gclid=Cj0KCQjw_ez2BRCyARIsAJfg-ksatUg3jAuI086RAvYa4mXOHzo4Ad8kxol85o4uBdKW9lh5Dnvt7N8aAhxBEALw_wcB
2. https://www.ibm.com/support/knowledgecenter/SSGMCP_5.4.0/product-overview/acid.html
3. https://teddyma.gitbooks.io/learncassandra/content/replication/replication_strategies.html
4. https://teddyma.gitbooks.io/learncassandra/content/model/internal_data_structure.html
5. https://saumitra.me/blog/how-cassandra-stores-data-on-filesystem/
6. https://cassandra.apache.org/doc/latest/data_modeling/intro.html#comparing-with-relational-data-model
