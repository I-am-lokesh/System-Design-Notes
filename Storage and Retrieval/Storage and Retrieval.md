**Chapter 3: Storage and Retrieval — Designing Data-Intensive Applications**

## **1. The big picture: What is this chapter about?**

Imagine you're building an e-commerce application.

You have:

- 10 million users.
    
- 100 million products.
    
- 500 million orders.
    
- Thousands of users searching for products simultaneously.
    

When a user opens an order, you need to retrieve one particular record quickly.

When an analyst asks how much revenue you generated last year, you need to scan millions of records and calculate the total.

These are two very different problems.

The central idea of Chapter 3 is:

**Different workloads require different storage engines and data structures.**

The chapter divides storage engines into two major categories:
OLTP

**Online Transaction Processing**

Optimized for application operations: inserting, updating, deleting and retrieving individual records.

Example: A user checking their transaction history.

OLAP

**Online Analytical Processing**

Optimized for analysing large amounts of historical data.

Example: Calculating monthly revenue across millions of transactions.
# **Part 1 — Storage engines for OLTP**

## **2. How does a database store data?**

Suppose you have a simple key-value database:

|Key|Value|
|---|---|
|user_101|Lokesh|
|user_102|Rahul|
|user_103|Amit|

You perform two operations:

```
INSERT INTO users VALUES ('user_101', 'Lokesh');

SELECT * FROM users WHERE id = 'user_101';
```

The database needs an efficient way to:

1. Write the data somewhere.
    
2. Find the data later.
    
3. Update existing records.
    
4. Delete records.
    

A naive approach would be to store everything in a file and scan the entire file whenever someone requests a record.

This is called a full table scan.

If you have 100 million records, scanning all of them to find one user is expensive.

This is why databases use **indexes**.

## **3. Hash indexes**

A hash index is one of the simplest indexing techniques.

You probably already know hash maps from JavaScript or Java.

```
const users = new Map();

users.set("user_101", "Lokesh");
users.set("user_102", "Rahul");

console.log(users.get("user_101"));
```

A database can use the same underlying idea.

**How a hash index works**

**Key: user****_****101**

Hash function

**Hash: 4582**

**Storage location: byte offset 1200**

**Read Lokesh from disk**

The hash index maps a key to the location of the corresponding value in a data file.

**Why is this useful?**

- Very fast lookups by exact key.
    
- Simple implementation.
    
- Efficient for workloads with frequent reads and writes.
    

**But there are limitations:**

- Hash indexes don't support efficient range queries.
    
- They require additional memory for the index.
    
- Managing deleted and updated records becomes complicated.
    
- A hash table cannot efficiently answer questions such as: Give me all users whose IDs fall between 100 and 200.
    

### **Real-world example: Bitcask and Redis**

The book discusses Bitcask, a log-structured key-value storage engine.

Redis also uses hash tables for its in-memory key-value data structures, although Redis is not simply a Bitcask-style disk database.

The important takeaway: hash indexes are excellent when you know the exact key you want.

## **4. SSTables and LSM Trees**

This is one of the most important concepts in the chapter.

First, understand SSTable.

SSTable stands for **Sorted String Table**.

Imagine storing data like this:

```
user_101 -> Lokesh
user_105 -> Rahul
user_109 -> Amit
user_115 -> Priya
```

The records are sorted by key.

Why does sorting matter?

Because when data is sorted, you can use binary search and efficiently locate records. You can also perform range queries and merge sorted files.

But how do we maintain sorted data when incoming writes arrive in random order?

This is where LSM Trees come in.

### **How an LSM Tree works**

LSM stands for Log-Structured Merge Tree.

It uses a combination of memory and disk storage.

**LSM Tree write path**

**1. Incoming write**

user_101 → Lokesh

**2. WAL (Write-Ahead Log)**

Append the write to a durable log

**3. Memtable**

Store data in an in-memory sorted structure

**4. SSTable**

Flush the sorted memtable to disk when it reaches a threshold

**5. Compaction**

Merge files, remove obsolete versions and discard deleted records

Let's understand each component.

**A. WAL (Write-Ahead Log)**

Before storing a change in the in-memory structure, the database appends it to a sequential log on disk.

Why?

Suppose the server crashes before the in-memory data is flushed to disk.

Without the WAL, those writes could be lost.

When the database restarts, it replays the log to recover the memtable.

**B. Memtable**

An in-memory data structure that keeps incoming records sorted.

Typically implemented using a balanced tree.

**C. SSTable**

When the memtable becomes sufficiently large, the database writes it to disk as an immutable, sorted file.

Immutable means the existing SSTable is not modified in place.

**D. Compaction**

Over time, many SSTables accumulate.

For example:

```
SSTable 1: user_101 -> Rahul
SSTable 2: user_101 -> Lokesh
SSTable 3: user_101 -> Amit
```

Only the latest value is relevant.

Compaction merges files, keeps the latest version and removes obsolete data.

### **Why use LSM Trees?**

The biggest advantage is write performance.

Instead of performing random disk writes, the database can write data sequentially and merge files in the background.

The trade-off is that reads might need to check multiple SSTables, and compaction consumes resources.

Remember

LSM Trees are particularly useful for write-heavy workloads.

Modern examples include RocksDB, LevelDB, and storage engines used by Cassandra.

## **5. B-Trees**

B-Trees are another fundamental database storage structure.

Unlike LSM Trees, B-Trees generally update existing data pages in place.

Think of a B-Tree as a sorted tree designed to work efficiently with disk pages.

A simplified example:

**50 | 100**

**10 | 20**

Values below 50

**60 | 80**

50–100

**120 | 150**

Above 100

Simplified illustration of a B-Tree, not a complete production tree.

Each node contains keys and pointers to child nodes.

When you search for a key, the database navigates through the tree instead of scanning every record.

### **How does it work?**

Suppose you search for user ID 80.

1. Start at the root node.
    
2. Compare 80 with 50 and 100.
    
3. Since 80 lies between them, follow the middle pointer.
    
4. Find 80 in the child node.
    

B-Trees are designed to keep the tree balanced, so searches, insertions and deletions take approximately logarithmic time.

### **Why are B-Trees popular?**

- Efficient reads.
    
- Efficient range queries.
    
- Support for updates and deletes.- 
- Well-understood transactional behaviour.
    
- Good integration with database page management.
### **The trade-off**

Updating a B-Tree can involve modifying disk pages, maintaining indexes and writing additional information to the write-ahead log.

This can create more random I/O than an append-oriented LSM design.

### **Real-world examples**

- PostgreSQL uses B-Tree indexes by default.
    
- MySQL InnoDB uses B+Tree structures for its indexes.
    
- SQLite also uses B-Tree-based storage.
    

## **6. LSM Trees vs B-Trees**

This is a very important system design comparison.

|Feature|LSM Tree|B-Tree|
|---|---|---|
|Writes|Sequential/append-oriented|Page updates|
|Reads|May check multiple files|Tree traversal|
|Range queries|Good with sorted data|Excellent|
|Compaction|Required|Not the same kind|
|Write amplification|Can be significant|Can be significant|
|Typical strength|Write-heavy workloads|Balanced read/write workloads|

Neither is universally better.

The correct choice depends on workload, latency requirements, write amplification, storage medium and operational constraints.

For system design interviews, you should be able to explain why a database might choose one over the other.

## **7. Other indexing structures you should know**

The book also introduces several important indexing concepts.

### **A. Secondary indexes**

Suppose you have a transactions table:

|transaction_id|user_id|amount|
|---|---|---|
|T101|U1|500|
|T102|U2|1000|
|T103|U1|750|

Your primary key is `transaction_id`.

But what if you frequently execute:

```
SELECT *
FROM transactions
WHERE user_id = 'U1';
```

You need an index on `user_id`.

This is called a secondary index.

Unlike a unique primary key, a secondary index can point to multiple records.

### **B. Clustered and non-clustered indexes**

A database can store the actual row inside the index, or store a pointer to the actual row.

- **Clustered index:** The index determines how the actual records are organized.
    
- **Non-clustered index:** The index stores references to records elsewhere.
    
- **Covering index:** The index contains all the columns required by a particular query, potentially avoiding a lookup of the original row.
    

For example:

```
CREATE INDEX idx_user_amount
ON transactions(user_id, amount);
```

A query that only needs `user_id` and `amount` might be answered directly from this index, depending on the database and query plan.

### **C. Multi-column indexes**

Consider:

```
SELECT *
FROM transactions
WHERE user_id = 'U1'
AND created_at > '2026-01-01';
```

You could create:

```
CREATE INDEX idx_user_date
ON transactions(user_id, created_at);
```

The order of columns matters.

A composite index on `(user_id, created_at)` is particularly useful for filtering by user and then by date.

However, it is not necessarily equally useful for filtering by `created_at` alone.

This is why understanding query patterns is essential before creating indexes.

### **D. Full-text indexes**

Suppose you want users to search products by their descriptions:

```
Search: "wireless bluetooth headphones"
```

A normal B-Tree index is not designed to solve every kind of text search efficiently.

Full-text search engines use inverted indexes.

An inverted index maps words to the documents containing those words.

For example:

```
wireless  -> Product 1, Product 3
bluetooth -> Product 1, Product 2
headphones -> Product 1, Product 2, Product 3
```
This is the foundation of technologies such as Elasticsearch and Apache Lucene.

### **E. In-memory databases**

The book also discusses databases that keep data primarily in memory.

Examples include Redis and VoltDB.

Why is this useful?

RAM is much faster to access than persistent storage. Keeping frequently accessed data in memory can reduce latency significantly.

However, in-memory doesn't automatically mean that data is non-persistent. Modern systems can use snapshots, logs and other persistence mechanisms.

# **Part 2 — Storage engines for analytics**

## **8. OLTP vs OLAP: Why not use one database for everything?**

Let's return to the e-commerce example.

Imagine these two queries:

**Query A: Application request**

```
SELECT *
FROM transactions
WHERE transaction_id = 'T101';
```

You need one particular transaction.

**Query B: Business analytics**

```
SELECT
    DATE_TRUNC('month', created_at) AS month,
    SUM(amount)
FROM transactions
GROUP BY month;
```

You need to process millions of transactions.

These queries have completely different access patterns.

|Characteristic|OLTP|OLAP|
|---|---|---|
|Purpose|Run application|Analyse business|
|Records accessed|Usually few|Millions or billions|
|Queries|Frequent, small|Fewer, expensive|
|Operations|Insert, update, delete, lookup|Scan, aggregate, group|
|Main concern|Low-latency access|High-throughput scanning|
|Storage|Usually row-oriented|Often column-oriented|

### **Data warehouses**

A data warehouse is a separate system designed for analytics.

A typical architecture looks like this:

**Operational databases**

Orders DB

Users DB

Payments DB

ETL / ELT

Extract, transform and load data

**Data warehouse**

Historical and analytical data

**BI dashboards and analytics**

Revenue, trends, customer behaviour

The important point is that analytical queries shouldn't unnecessarily slow down your application's transactional database.

The book calls the process of moving and transforming data into a warehouse ETL (Extract, Transform, Load).

Modern architectures also frequently use ELT (Extract, Load, Transform), where raw data is loaded first and transformed inside the analytical platform.

## **9. Star schema and Snowflake schema**

The book introduces two common data warehouse models.

### **Star schema**

Suppose you want to analyse sales.

You have one central fact table surrounded by dimension tables.

**fact****_****sales**

date_key · product_key · store_key · customer_key · sales_amount

dim_date

When?

dim_product

What?

dim_store

Where?

dim_customer

Who?

Conceptual star-schema layout.

The fact table stores events and measurable values.

Dimension tables store descriptive information about those events.

For example:

- Fact: A customer purchased a product for ₹2,000.
    
- Date dimension: 15 December 2026.
    
- Product dimension: Laptop.
    
- Customer dimension: Customer 101.
    
- Store dimension: Bangalore.
    

### **Snowflake schema**

Snowflake schema takes normalization further.

For example, instead of storing the brand and category directly inside `dim_product`, you create separate tables for brands and categories.

|Star|Snowflake|
|---|---|
|Fewer joins|More joins|
|Simpler queries|More normalized|
|Some duplicated descriptive data|Less duplication|
|Easier for analysts|More complex structure|

The star schema is commonly preferred when simplicity and analytical usability matter.

## **10. Column-oriented storage**

One of the most important OLAP concepts

This is the other major concept you should understand deeply.

Traditional relational databases often store records row by row.

Suppose you have this table:

|ID|Name|City|Salary|
|---|---|---|---|
|1|Amit|Delhi|50,000|
|2|Rahul|Mumbai|60,000|
|3|Priya|Bangalore|70,000|

### **Row-oriented storage**

The physical representation is conceptually:

```
1, Amit, Delhi, 50000
2, Rahul, Mumbai, 60000
3, Priya, Bangalore, 70000
```

All values belonging to a row are stored together.

This is useful when you want to retrieve an entire record.

### **Column-oriented storage**

Instead, imagine storing each column separately:

```
ID:     1, 2, 3

Name:   Amit, Rahul, Priya

City:   Delhi, Mumbai, Bangalore

Salary: 50000, 60000, 70000
```

Now imagine running:

```
SELECT AVG(salary)
FROM employees;
```

In a row-oriented database, the system may need to read the entire rows, including names and cities.

In a column-oriented database, it can read only the salary column.

**Physical storage comparison**

**Row store**

1 · Amit · Delhi · 50k

2 · Rahul · Mumbai · 60k

3 · Priya · Bangalore · 70k

Complete rows together

**Column store**

ID: 1, 2, 3

Name: Amit, Rahul, Priya

City: Delhi, Mumbai, Bangalore

Salary: 50k, 60k, 70k

Values grouped by column

### **Why is columnar storage faster for analytics?**

There are three main reasons.

**1. Read only the columns you need**

Less unnecessary data is read from storage.

**2. Better compression**

Values in the same column tend to have similar data types and patterns.

For example:

```
India, India, India, India, India...
```

This can be compressed very efficiently using techniques such as run-length encoding.

**3. Vectorized processing**

Modern CPUs can process multiple values using SIMD (Single Instruction, Multiple Data) instructions.

Instead of processing every value through a separate high-overhead operation, the query engine can process batches of values efficiently.

### **What about sorting?**

The book also explains that sorting rows by frequently queried columns can improve performance.

For example, if most queries filter by date, sorting data by `date` makes it possible to skip large portions of storage.

You should understand that sorting and compression work together to reduce the amount of data that needs to be scanned.

### **What happens when you insert data into a column store?**

Columnar storage makes reads efficient, but individual row updates can be expensive.

Imagine inserting a new employee into the middle of a sorted dataset. Multiple column files need to be updated consistently.

The book discusses using an LSM-style approach:

1. Accept recent writes in memory.
    
2. Accumulate them.
    
3. Merge them with the existing columnar data in batches.
    
4. Make the updated data available to queries.
    

This is an important example of combining storage-engine ideas.

## **11. Materialized views and data cubes**

The final important concept in this chapter is materialized aggregation.

Suppose you repeatedly run:

```
SELECT
    city,
    SUM(sales)
FROM sales
GROUP BY city;
```

If you have billions of sales records, calculating the same result repeatedly can be expensive.

A materialized view stores the result of a query so it can be reused.

Unlike a regular SQL view, which generally stores the query definition, a materialized view stores the computed result.

**Data cubes** take this idea further by precomputing aggregates across different dimensions.

For example:

- Revenue by city.
    
- Revenue by product.
    
- Revenue by month.
    
- Revenue by city and month.
    

The advantage is faster analytical queries.

The disadvantage is that when the underlying data changes, the aggregates must be maintained or refreshed.

This introduces a trade-off between faster reads and more expensive writes/storage.

# **Part 3 — What has changed since the book was written?**

The book was published in 2017. The good news is that **the fundamental storage-engine concepts are still relevant in 2026.**

What has changed significantly is the hardware, cloud infrastructure, database architecture, and the number of specialized storage technologies available.

Let's look at the important developments.

## **12. Modern database technologies**

Here are the technologies I would recommend understanding alongside this chapter.

[Homepage | DAO Systems Latino América](https://images.openai.com/static-rsc-4/S5rfUWpdahNrwuWj5WLrEglYfYQvGIihldTZtMXN3rhPAz_mzayK7AxRC9-_byOkD6dL65Y3EHx7iVS75PihiX34gaj0l8Dg2MOftoc5qTVT_Yie_nrO0ZAKPUEmmZ0hNjxtiqFUvnpqbHXBoJrQDmWvrpzzPSZUtb2UU8KpMPw?purpose=inline)

**1.** **PostgreSQL**

Learn this first

- Uses B-Tree indexes by default.
    
- Supports Hash, GiST, GIN, SP-GiST and BRIN indexes.
    
- Supports partial, composite and expression indexes.
    
- Provides transactions, MVCC and sophisticated query planning.
    

**Why learn it?** It gives you practical exposure to indexing, query execution and transactional storage.

[PostgreSQL indexing documentation](https://www.postgresql.org/docs/current/indexes.html?utm_source=chatgpt.com)

[File:Rocksdb-icon.svg - Wikimedia Commons](https://images.openai.com/static-rsc-4/VSkTXGjHwi--bQlZyyP_sMv-FbA_gTBzdIaT8MBzQVyqAadsaCDruObC7-wnPh-5uenh3I3t3mcmsGuKiaOUSrIz3auL-wvvDRlCJcli49sKTFZ0yBQkwatlrxp4eYP-itwToFgsQ-5p0wmzzE5v-MpIK3bnpv3ia84Psbkj02w?purpose=inline)

**2.** **RocksDB**

- LSM-tree-based storage engine.
    
- Optimized for high-throughput storage workloads.
    
- Supports background compaction.
    
- Used as a storage building block in larger database systems.
    

**Why learn it?** It helps you understand how modern write-optimized storage works.

[🚀 Why Apache Cassandra is Super Fast | by Mayank Mishra | Medium](https://images.openai.com/static-rsc-4/WgwiZVFkO2LOzlD0w-P4h9mO4WC0l7KON-kUOiggwtK57Kl5vepvU66WZZ12TZfRWgTcgvqXD39tg21S_a4I5znXG4WOVlRH18ZmHw3gzFlyptqP79xQC2UQFg8meQIRQuZY3ek6lojEkje7iKRF4y2pefXZ1sgGlEiAm4CYVTA?purpose=inline)

**3.** **Apache Cassandra**

- Distributed database.
    
- LSM-tree-based storage.
    
- Designed for high availability and large-scale workloads.
    
- Supports partitioning and replication across nodes.
    

**Why learn it?** It connects the storage-engine concepts in this chapter to distributed system design.

[Deploy ClickHouse on Northflank — Stack Templates — Northflank](https://images.openai.com/static-rsc-4/QfsWEWh_6_MNhTary-f9GRoQhxVFPx4bpwdD2q_EkXoFFoIg5X0wTiJp8rvkG8pNEOguuZNtLQKssaJpr9-kDGs95czZvzCisx0829cj7RiUQYaU91WlUbnWdsm72wmNW0pzvh-QFPsNkPsJ_xV3BUMfEfC4RT2p7x0j7_73_w8?purpose=inline)

**4.** **ClickHouse**

Learn for OLAP

- Column-oriented storage.
    
- Compression and vectorized query execution.
    
- MergeTree storage engines.
    
- Efficient analytical queries over large datasets.
    

**Why learn it?** It is an excellent practical example of the columnar concepts in this chapter.

[ClickHouse MergeTree documentation](https://github.com/ClickHouse/ClickHouse/blob/master/docs/get-started/quickstarts/create-your-first-mergetree-table.mdx?utm_source=chatgpt.com)

[Remote Jobs at Snowflake](https://images.openai.com/static-rsc-4/rQHZywb9fi_Hrqgk0_mLlwn1VcxLPB3eT-5_8cR4R5VGNi2hdlriHrUETIIJjln56CzhxUFNUL8i_6V2O_wXSheND_iATyMvJCvqI0HyKs0J-wLv06CR0IoLy6I3j5HFzb4h4BKjO-19_ldVsUu9YJzm1edYLiRwFI8s4b0d_tM?purpose=inline)

**5.** **Snowflake** **and** **Google BigQuery**

- Managed cloud data warehouses.
    
- Columnar analytical storage.
    
- Large-scale parallel query execution.
    
- Separation of storage and compute resources.
    

**Why learn them?** They demonstrate how modern cloud infrastructure has changed analytical database architecture.

[BigQuery architecture](https://docs.cloud.google.com/bigquery/docs/introduction?utm_source=chatgpt.com)

## **13. Modern developments worth knowing**

Beyond individual database products, there are five important developments.

### **A. Storage and compute separation**

Traditionally, databases ran storage and query processing on the same machines.

Modern cloud warehouses can separate these responsibilities.

**Modern cloud warehouse architecture**

**Compute layer**

Query execution · Parallel processing · Aggregations

**Storage layer**

Persistent data · Columnar files · Metadata

Why is this useful?

Imagine you have 10 TB of analytical data.

During the day, you need relatively little computing power. At night, your analytics team runs expensive reports.

You can scale compute resources independently without moving the underlying data.

BigQuery is a good example of this architecture.

Google Cloud Documentation+1

### **B. Modern columnar file formats**

The book discusses column-oriented databases. Today, you should also know these file formats:

- **Apache Parquet:** Columnar file format commonly used in analytical systems.
    
- **Apache ORC:** Another columnar format optimized for analytical workloads.
    
- **Apache Avro:** Row-oriented serialization format often used in data pipelines.
    

An important distinction:

Parquet is a file format, not a database. ClickHouse is a database system that can work with Parquet files.

### **C. Lakehouse architecture**

This is an important development after the book.

A data lake stores large quantities of data, often in object storage.

But managing tables, transactions, schema changes and consistency directly on files can be difficult.

Modern table formats such as:

- Apache Iceberg.
    
- Delta Lake.
    
- Apache Hudi.
    

Add table-management capabilities over data files.

For example, Iceberg supports:

- Snapshot-based table management.
    
- Schema evolution.
    
- Partition evolution.
    
- Hidden partitioning.
    

This means you can change how data is physically partitioned without forcing every query to understand the new physical layout.

Apache Iceberg™+2

### **D. Vector indexes and AI databases**

This is particularly relevant if you want to work with AI systems.

Traditional indexes search for exact values or ranges.

But suppose you build an AI application where users ask:

"What are the best documents related to distributed caching?"

You might convert documents into numerical embeddings (vectors) and search for semantically similar vectors.

This requires a different kind of indexing.

Two important algorithms are:

- **HNSW:** Uses a multilayer graph to perform approximate nearest-neighbour searches.
    
- **IVFFlat:** Divides vectors into clusters and searches selected clusters.
    

You can explore these through pgvector.

The important trade-off is that approximate nearest-neighbour indexes can exchange some search accuracy for faster retrieval.

GitHub+1

### **E. Modern hardware**

The book discusses disk seek time and mechanical hard drives quite extensively.

Today, SSDs and NVMe storage are much more common.

This has changed storage performance characteristics:

- Random reads are much faster than on HDDs.
    
- Sequential writes and batching are still valuable.
    
- Memory caching remains important.
    
- CPU efficiency, network bandwidth and data movement are increasingly significant bottlenecks.
    

The algorithms haven't become irrelevant. Their performance trade-offs have evolved.

# **14. What should you remember for system design?**

If I were preparing for a system design interview, these are the concepts from this chapter I would expect to explain confidently.

| Concept            | Question you should be able to answer                                 |
| ------------------ | --------------------------------------------------------------------- |
| Hash index         | How do you retrieve data using an exact key?                          |
| B-Tree             | How does a database efficiently search and update records?            |
| LSM Tree           | How can a database optimize heavy write workloads?                    |
| WAL                | How does a database recover after a crash?                            |
| SSTable            | Why store immutable sorted files?                                     |
| Compaction         | Why merge storage files?                                              |
| Secondary index    | How do you efficiently query a non-primary-key column?                |
| Composite index    | Why does column order matter?                                         |
| OLTP vs OLAP       | Why do transactional and analytical workloads need different storage? |
| Columnar storage   | Why is it efficient for analytical queries?                           |
| Materialized views | How can precomputed results speed up queries?                         |
| Data warehouse     | Why separate analytics from transactional workloads?                  |