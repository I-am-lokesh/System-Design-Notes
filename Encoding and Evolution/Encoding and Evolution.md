# **Chapter 4: Encoding and Evolution — Designing Data-Intensive Applications**

This chapter is about a problem you'll encounter in almost every backend system:

**How can we change our application's data format without breaking older versions of the application, other services, or data that was already stored?**

Let's use a payment/DCC application as our running example.

Imagine your application stores transaction records. Initially, a transaction contains:

```
{
  "transactionId": "TXN101",
  "amount": 1000,
  "currency": "INR"
}
```

A few months later, the business asks you to add `cardNetwork`, `exchangeRate`, and `merchantCountry`.

That sounds like a simple code change. But what happens if:

- Some application servers are still running the old code?
    
- A message created yesterday is read by today's application?
    
- An older service receives a message containing fields it doesn't understand?
    
- A database contains millions of records in the old format?
    

These are the problems this chapter teaches you to solve.

## **1. Why do we need encoding?**

Your application works with data in memory, but data stored on disk or sent over a network must be represented as bytes.

For example, in Java, you might have an object:

```
class Transaction {
    String transactionId;
    double amount;
    String currency;
}
```

Your Java application understands this object directly. But if you want to send it to another service, you need to convert it into a format that can travel over the network.

For example:

```
{
  "transactionId": "TXN101",
  "amount": 1000,
  "currency": "INR"
}
```

That JSON is ultimately converted into bytes before transmission.

There are two operations:

**In-memory object**

Java object, JavaScript object, etc.

Encoding / Serialization

**Sequence of bytes**

Can be stored or transmitted

Decoding / Deserialization

**In-memory object on the receiving side**

- **Encoding:** Convert an in-memory data structure into bytes.
    
- **Decoding:** Convert those bytes back into a data structure.
    

You may also hear the terms serialization and deserialization. Kleppmann uses _encoding_ and _decoding_ to avoid confusion with transaction serializability, which is a different database concept.

Martin-Kleppmann---Designing-Data-Intensive-Applications_-O’Reilly-Media-(2017).pdf

## **2. Different encoding formats**

The book discusses three broad approaches.

### **A. Language-specific encoding**

Languages often provide their own serialization mechanisms.

Examples:

- Java: `Serializable`
    
- Python: `pickle`
    
- Ruby: `Marshal`
    

For example, Java can serialize an object and later restore it.

The problem is that the format is often tightly coupled to the programming language.

Imagine:

- Your Java service writes a serialized Java object.
    
- Your Node.js service wants to read it.
    

That can be difficult because the format was designed around Java's object model.

**Main takeaway:** Avoid tying long-lived data or cross-service communication to a programming-language-specific serialization format unless you have a specific reason.

### **B. Textual formats: JSON, XML and CSV**

These formats are widely used because they are readable and language-independent.

Example JSON:

```
{
  "transactionId": "TXN101",
  "amount": 1000,
  "currency": "INR"
}
```

Advantages:

- Human-readable.
    
- Easy to debug.
    
- Supported by almost every programming language.
    
- Convenient for REST APIs.
    

But there are some problems:

**1. Numbers can be tricky**

JavaScript uses a `Number` type for ordinary numeric values. Very large integers can lose precision.

For example, a database identifier or a financial reference represented as a large JSON number may not survive a JavaScript round trip accurately.

**2. JSON has limited built-in data types**

JSON supports strings, numbers, booleans, null, arrays and objects. It doesn't have native date, binary or decimal types.

For example, a date is usually represented as a string:

```
{
  "createdAt": "2026-12-23T10:30:00Z"
}
```

The receiving application must understand what that string means.

**3. Schema isn't automatically enforced**

Two services might interpret the same JSON field differently unless they agree on its meaning and validation rules.

JSON Schema can help define and validate the expected structure, but the format itself doesn't force every producer and consumer to follow the same contract.

XML and CSV have their own trade-offs, but the same broad lesson applies: textual formats are convenient, but compatibility depends on how you define and use them.

Martin-Kleppmann---Designing-Data-Intensive-Applications_-O’Reilly-Media-(2017).pdf

## **3. Schema evolution: the most important concept**

A **schema** describes the structure of your data: field names, data types, which fields are optional, and so on.

**Schema evolution** means changing that structure over time while keeping old data and different application versions working.

Consider two application versions.

**Version 1 — old application**

```
{
  "transactionId": "TXN101",
  "amount": 1000
}
```

**Version 2 — new application**

```
{
  "transactionId": "TXN101",
  "amount": 1000,
  "cardNetwork": "VISA"
}
```

Now, here's where things get interesting.

Imagine you have 10 application servers. You deploy the new version gradually:

- Server 1 gets Version 2.
    
- Server 2 gets Version 2.
    
- Server 3 still runs Version 1.
    
- The remaining servers are updated gradually.
    

This is called a **rolling upgrade** (or staged rollout).

You don't shut down the entire application to deploy the new version. Both versions temporarily coexist.

This creates two compatibility requirements.

### **Backward compatibility**

New code reads old data

The new application must understand data written by the old application.

Example: Version 2 receives a transaction that doesn't have `cardNetwork`.

It should handle the missing field safely, perhaps using `null` or a suitable default.

### **Forward compatibility**

Old code reads new data

The old application must be able to handle data written by the new application.

Example: Version 1 receives a transaction containing `cardNetwork`, which it doesn't know about.

It should ignore that additional field instead of crashing.

|Compatibility|Meaning|
|---|---|
|Backward|New code reads old data|
|Forward|Old code reads new data|

Remember these definitions. They are central to the chapter.

Martin-Kleppmann---Designing-Data-Intensive-Applications_-O’Reilly-Media-(2017).pdf

## **4. Binary encoding formats: Thrift and Protocol Buffers**

JSON is easy to read, but it repeats field names in every record.

Imagine sending millions of records like this:

```
{
  "transactionId": "TXN101",
  "amount": 1000,
  "currency": "INR"
}
```

Every record contains the field names `transactionId`, `amount`, and `currency`.

That adds overhead.

Binary encoding formats can make data smaller and more efficient by representing fields in a compact way.

The book discusses two formats:

- Apache Thrift
    
- Protocol Buffers (Protobuf), developed by Google
    

Both use a schema to define the structure of the data and assign numbers to fields.

For example, a Protobuf schema could look like this:

```
message Transaction {
    string transaction_id = 1;
    int64 amount = 2;
    string currency = 3;
}
```

Notice the numbers `1`, `2`, and `3`.

These are called **field tags**.

Instead of repeatedly storing field names, the encoded record identifies fields using their tag numbers and data types.

### **Why are field tags important?**

Suppose you later add a field:

```
message Transaction {
    string transaction_id = 1;
    int64 amount = 2;
    string currency = 3;
    string card_network = 4;
}
```

The old application knows tags 1, 2 and 3. It doesn't know tag 4.

But because the encoded data includes enough type information for the decoder to skip an unknown field, the old application can ignore tag 4 and continue reading the rest.

That's forward compatibility.

There are some important rules:

1. Never change an existing field's tag number.
    
2. Give every newly added field a new tag number.
    
3. New fields should be optional or have defaults, so new code can read older records that don't contain them.
    
4. When removing a field, don't reuse its old tag number. Old data may still contain it.
    
5. Be careful when changing data types because values may be truncated or lose precision.
    

For example, changing a 32-bit integer to a 64-bit integer may be readable by new code, but old code might truncate a large value that doesn't fit into 32 bits.

Martin-Kleppmann---Designing-Data-Intensive-Applications_-O’Reilly-Media-(2017).pdf

### **Thrift vs Protocol Buffers**

They are conceptually similar, but differ in details.

|Feature|Thrift|Protocol Buffers|
|---|---|---|
|Schema|Yes|Yes|
|Field tags|Yes|Yes|
|Code generation|Yes|Yes|
|Repeated fields|Uses list type|Uses `repeated`|
|Binary encoding|BinaryProtocol, CompactProtocol|Protobuf binary format|

The practical lesson is that binary encoding is not just about saving bytes. The schema and field identifiers also help maintain compatibility across application versions.

## **5. Avro: a different approach to schema evolution**

Now the book introduces Apache Avro.

Avro is especially interesting because it doesn't use field tag numbers like Protobuf and Thrift.

Instead, it relies on two schemas:

- **Writer's schema:** The schema used when data was originally written.
    
- **Reader's schema:** The schema expected by the application reading that data.
    

Imagine the old application writes this record:

```
{
  "transactionId": "TXN101",
  "amount": 1000
}
```

Its writer schema contains:

```
{
  "fields": [
    {"name": "transactionId", "type": "string"},
    {"name": "amount", "type": "long"}
  ]
}
```

Later, a new application expects:

```
{
  "fields": [
    {"name": "transactionId", "type": "string"},
    {"name": "amount", "type": "long"},
    {"name": "cardNetwork", "type": ["null", "string"], "default": null}
  ]
}
```

When the new application reads the old record, Avro compares the writer's schema with the reader's schema.

It finds that `cardNetwork` wasn't present in the old schema, so it uses the default value `null`.

This is how Avro supports schema evolution.

**Avro reading process**

**Old encoded data**

Written using the old schema

**Writer schema**

What fields existed when writing?

**Reader schema**

What fields does the new code expect?

**Schema resolution**

Match fields and apply defaults

**Decoded record**

Missing cardNetwork becomes null

One important detail: Avro's binary data doesn't carry field names or field types for every value. The schema is needed to decode it correctly.

This is why knowing the writer's schema matters.

Avro is particularly useful when schemas are generated dynamically, for example when exporting database tables into files. The schema can be generated from the database structure, without manually assigning field tag numbers.

Martin-Kleppmann---Designing-Data-Intensive-Applications_-O’Reilly-Media-(2017).pdf

Martin-Kleppmann---Designing-Data-Intensive-Applications_-O’Reilly-Media-(2017).pdf

## **6. Data flow through databases**

This is a particularly important section because we often think database compatibility only matters when changing database tables.

But think about what actually happens:

1. Version 1 of your application writes a transaction to PostgreSQL.
    
2. You deploy Version 2.
    
3. Version 2 reads that old transaction.
    

The database has effectively become a communication channel between two different versions of your application.

The book describes this as sending a message to your future self.

There is another interesting problem.

Imagine Version 2 adds a new field called `cardNetwork`.

Version 2 writes:

```
{
  "transactionId": "TXN101",
  "amount": 1000,
  "cardNetwork": "VISA"
}
```

Now an older Version 1 application reads this record. It doesn't understand `cardNetwork`.

It updates the amount and writes the record back:

```
{
  "transactionId": "TXN101",
  "amount": 1200
}
```

**The new field has disappeared!**

Even though the old application didn't intend to remove it, the read-modify-write operation lost the unknown field.

This is an important practical problem when different versions of services access the same data.

The book also discusses how relational databases can add nullable columns without necessarily rewriting all existing rows. When old rows are read, the database can supply `NULL` for the new column.

Martin-Kleppmann---Designing-Data-Intensive-Applications_-O’Reilly-Media-(2017).pdf

Martin-Kleppmann---Designing-Data-Intensive-Applications_-O’Reilly-Media-(2017).pdf

## **7. Data flow through services: REST and RPC**

Now let's move from database communication to service-to-service communication.

Imagine your architecture looks like this:

**RM Portal**

Frontend application

**RM Backend**

Service A

**JPTS Service**

Service B

**PostgreSQL**

The RM Backend sends a request to JPTS. JPTS processes it and sends a response.

This is the client-server model.

### **REST**

REST is an architectural style built around HTTP.

Example:

```
GET /api/transactions/TXN101
```

Response:

```
{
  "transactionId": "TXN101",
  "amount": 1000,
  "currency": "INR"
}
```

REST generally uses:

- HTTP methods such as GET, POST, PUT and DELETE.
    
- URLs to identify resources.
    
- JSON as a common data format.
    
- HTTP features for caching, authentication and content negotiation.
    

The advantage is that REST is easy to understand, debug and integrate with different programming languages.

### **RPC — Remote Procedure Call**

RPC tries to make calling a remote service look like calling a local function.

For example, imagine calling:

```
transactionService.getTransaction("TXN101");
```

It looks like an ordinary Java method call.

But internally, the request travels over a network to another server.

This creates a fundamental problem.

A local function call and a network request are NOT the same thing.

|Local function call|Network request|
|---|---|
|Usually very fast|Can take milliseconds or seconds|
|Usually returns or throws an exception|Can time out|
|No network failure|Network can fail|
|Runs within one process|Runs on another machine|
|Uses local objects|Must encode data into bytes|

Here's a particularly important example.

Suppose your backend sends a payment request to another service.

The payment service processes it successfully, but its response gets lost because of a network issue.

Your backend times out.

Should you retry?

If you retry without protection, you might process the same payment twice.

This is why distributed systems need concepts such as **idempotency**, retries and timeouts. The book explores the implications of network failures further in Chapter 8.

### **Modern RPC examples**

|Technology|Encoding / approach|
|---|---|
|gRPC|Protocol Buffers|
|Apache Thrift|Thrift encoding|
|Avro RPC|Avro|
|REST|Commonly JSON over HTTP|

A useful distinction:

- REST is particularly common for public APIs.
    
- RPC frameworks are often used for communication between services owned by the same organization.
    

The book also explains why breaking API changes are difficult: a service provider cannot always force external clients to upgrade. Sometimes multiple API versions must be maintained side by side.

Martin-Kleppmann---Designing-Data-Intensive-Applications_-O’Reilly-Media-(2017).pdf

Martin-Kleppmann---Designing-Data-Intensive-Applications_-O’Reilly-Media-(2017).pdf

Martin-Kleppmann---Designing-Data-Intensive-Applications_-O’Reilly-Media-(2017).pdf

## **8. Asynchronous message passing**

This is the final major section of the chapter.

So far, we've discussed synchronous communication:

- Service A sends a request.
    
- Service B processes it.
    
- Service A waits for the response.
    

But what if Service A doesn't need an immediate response?

For example, after a transaction is completed, you might need to:

- Generate a settlement report.
    
- Send a notification.
    
- Update an analytics system.
    
- Record an audit event.
    

Should the transaction service wait for all these operations to finish?

Usually not.

Instead, you can use a message broker.

**Transaction Service**

Producer

**Message Broker**

Stores and delivers messages

**Settlement**

Consumer

**Notification**

Consumer

**Analytics**

Consumer

The transaction service publishes a message:

```
{
  "eventType": "TRANSACTION_COMPLETED",
  "transactionId": "TXN101",
  "amount": 1000,
  "currency": "INR"
}
```

The broker stores the message temporarily and delivers it to interested consumers.

The transaction service doesn't have to wait for the settlement, notification and analytics services to finish their work.

Examples of message brokers discussed in the book include:

- RabbitMQ
    
- ActiveMQ
    
- Apache Kafka
    
- NATS
    

### **Why use a message broker?**

1. **Buffering:** If a consumer is temporarily unavailable or overloaded, messages can wait.
    
2. **Redelivery:** Messages can be delivered again after failures, depending on broker configuration.
    
3. **Decoupling:** The producer doesn't need to know the consumer's IP address or location.
    
4. **Multiple consumers:** One message can be delivered to multiple subscribers.
    
5. **Asynchronous processing:** The producer doesn't need to wait for the consumer's response.
    

However, there is an important difference between RPC and message passing:

- RPC generally expects a response.
    
- Message passing is usually one-way and asynchronous.
    

Martin-Kleppmann---Designing-Data-Intensive-Applications_-O’Reilly-Media-(2017).pdf

### **Why does encoding evolution matter here?**

Imagine your Kafka producer starts publishing this new event:

```
{
  "eventType": "TRANSACTION_COMPLETED",
  "transactionId": "TXN101",
  "amount": 1000,
  "currency": "INR",
  "cardNetwork": "VISA"
}
```

But your settlement consumer is still running the old version.

It doesn't know about `cardNetwork`.

Your message format must allow the old consumer to handle the new event safely.

This is exactly why schema evolution matters in event-driven architectures.

## **9. How the chapter connects to modern technologies**

The book was published in 2017. Its underlying concepts remain important, but the ecosystem has developed.

|Chapter concept|Modern technology / example|
|---|---|
|Text-based encoding|JSON, XML|
|Schema-based binary encoding|Protobuf, Avro|
|RPC|gRPC|
|Schema management|Confluent Schema Registry, Apicurio Registry|
|Message passing|Kafka, RabbitMQ, Pulsar|
|API documentation and contracts|OpenAPI, JSON Schema|
|Database migrations|Flyway, Liquibase|
|Data storage and analytics formats|Avro, Parquet|

A few useful distinctions:

- **Protobuf** is commonly used with gRPC for strongly defined service contracts.
    
- **Avro** is widely used in data pipelines and Kafka-based architectures.
    
- **Schema Registry** helps manage schema versions and enforce compatibility policies.
    
- **OpenAPI** describes HTTP API contracts; it is not itself a serialization format.
    
- **Flyway and Liquibase** manage relational database schema migrations; they solve a related but different problem from message-schema evolution.
    

These are modern examples extending the book's concepts, not all technologies covered in the original chapter.

## **10. Practical example: evolving a DCC transaction event**

Let's put the whole chapter together.

Suppose you initially publish this event:

```
{
  "transactionId": "TXN101",
  "amount": 1000,
  "currency": "INR"
}
```

Later, your business wants to include the exchange rate.

A safe evolution might look like this:

**Version 1**

```
{
  "transactionId": "TXN101",
  "amount": 1000,
  "currency": "INR"
}
```

**Version 2**

```
{
  "transactionId": "TXN101",
  "amount": 1000,
  "currency": "INR",
  "exchangeRate": 83.25
}
```

Your rollout strategy should be:

1. Update consumers so they can tolerate the new optional field.
    
2. Deploy the consumers.
    
3. Update the producer to publish the new field.
    
4. Verify that old and new records can both be processed.
    
5. Remove old compatibility code only when you're confident no older data or consumers still need it.
    

This is an example of an expand-and-contract migration strategy.

It is a practical way to apply the chapter's compatibility principles.

## **11. Chapter 4 — what you should remember**

If you remember only these concepts, you've understood the chapter's core:

|Concept|What it means|
|---|---|
|Encoding|Convert objects into bytes|
|Decoding|Convert bytes into objects|
|Schema|Structure and types of data|
|Schema evolution|Changing a schema safely|
|Backward compatibility|New code reads old data|
|Forward compatibility|Old code reads new data|
|Protobuf|Binary encoding using numbered fields|
|Avro|Binary encoding using writer and reader schemas|
|REST|HTTP-based service communication|
|RPC|Calling a remote service through a procedure-like interface|
|Message broker|Intermediate system for asynchronous message delivery|

**The central idea of Chapter 4:**

A good distributed system should allow different parts of the application to evolve independently. Your database, APIs, services and message consumers shouldn't all need to be upgraded at exactly the same time.

That is what encoding and schema evolution help you achieve.