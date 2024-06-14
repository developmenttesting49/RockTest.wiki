**_When comparing MongoDB and PostgreSQL, there are several key differences to consider:_**

_MongoDB organizes each document into collections, with each having a unique ObjectId, which you use to identify a document. The following table shows an example of customer data in MongoDB._

**Example:**

`customers:[`

`{`
  `customer_id: "1",`

  `name: “John Doe”,`

  `country: "United States"`

`},`

`{`
 `customer_id: "2",`

  `age: “35”`

  `email: "jane_doe@example.com"`

`}]`



PostgreSQL uses a predefined schema to store data. A schema allows for strong data consistency and integrity, as each column holds a specific data type. However, it’s less flexible. We share an example in the following table.

![image](https://github.com/developmenttesting49/RockTest/assets/168862268/3d068195-f3bb-4329-be87-6533c4733fc0)

**Data Model:**

 * MongoDB: It’s a NoSQL database that stores data in JSON-like documents with dynamic schemas, making it suitable for unstructured and evolving data.
* PostgreSQL: This is a relational database (RDBMS) that organizes data into tables with rows and columns, using a predefined schema which ensures strong data consistency and integrity.

**Performance:**

* MongoDB: Known for its high performance with large volumes of data and its ability to handle diverse data types and structures.
* PostgreSQL: Offers reliable performance, especially with complex queries and operations on structured data.

**Scalability:**

* MongoDB: Provides horizontal scalability through sharding, distributing data across multiple machines.
* PostgreSQL: Scales vertically, and while it can be scaled horizontally through partitioning and replication, it’s traditionally more complex than MongoDB’s approach.

**Consistency:**
* MongoDB: Offers eventual consistency, which can be more flexible but may not guarantee immediate consistency across all nodes.
* PostgreSQL: Provides strong consistency and supports ACID (Atomicity, Consistency, Isolation, Durability) properties for transactions.

**Use Cases:**
* MongoDB: Ideal for applications that require rapid development, flexible schema design, and the handling of large volumes of diverse data types, such as content management systems or IoT applications.
* PostgreSQL: Better suited for applications that require complex transactions, data integrity, and traditional relational database features, like financial systems or applications that rely heavily on JOIN operations.

**Community and Support:**
* Both databases have strong communities and are well-supported, but MongoDB’s community is particularly active in the NoSQL space, while PostgreSQL is a staple in the relational database community.

_**ltimately, the choice between MongoDB and PostgreSQL will depend on the specific requirements of our project, including the nature of the data we’re working with, the scalability needs, and the type of queries we’ll be running. Each has its strengths and is best suited to different types of applications. 
But in simple terms to learn and keep abreast of new technologies the most recommended is MongoDB. **_

_**MongoDB use cases**_

MongoDB is a NoSQL database with a flexible data model, high performance, and effective horizontal scaling. The following examples are use cases for MongoDB.

* Content management systems 
* Transactional data
* Stream analysis
* Data warehousing
* Ecommerce and web applications
* Flexible connections

|                         | MongoDB  | PostgreSQL|
|-------                  | -------- | ------- |
| Data modeling           | MongoDB processes data as JSON-like documents in collections.  | PostgreSQL is an object-relational database management system that uses tables, rows, and columns to store data. |
| Basic unit of storage  | Serialized JSON documents. | Rows, called tuples.    |
| Indexing                | MongoDB indexes at the field and collection level and uses B-tree, compound, text, geospatial, hashed, and clustered indexes. | PostgreSQL supports B-tree, hash, GIN, GiST, and Sp-GiST index types.     |
| Query language          | MongoDB uses MongoDB Query Language (MQL).    | PostgreSQL uses an SQL variant that is compatible with standard SQL queries.    |
| Concurrency             | MongoDB uses currency control mechanisms, document-level atomicity, optimistic locking, and MVCC to offer concurrency.    | PostgreSQL uses MVCC, data snapshots, flexible isolation levels, and deadlock detection to provide concurrency.    |
| Availability            | MongoDB uses primary node replication and secondary nodes to offer availability. It can handle transactional workflows.    | PostgreSQL uses logical and stream replication plus PAF to offer availability. It can process high data volume simultaneously.     |
| Scalability             | MongoDB uses sharding, read scalability, and automatic data balancing to offer horizontal scalability.    | PostgreSQL uses load balancing, connection pooling tools, and partitioning to offer scalability.    |


_**Connection MongoBD**_

To connect to a MongoDB database using JavaScript, you typically use the MongoDB Node.js Driver. Here’s a basic example of how to do it:

`const { MongoClient } = require('mongodb');`

`// Connection URL`

`const url = 'your-mongodb-url';`

`// Database Name`

`const dbName = 'your-database-name';`

`// Create a new MongoClient`

`const client = new MongoClient(url);`

`async function run() 
{`
  
`try {`
    `// Connect the client to the server`
    `await client.connect();`
    `console.log("Connected successfully to server");`

    `// Get the database`
    `const db = client.db(dbName);`

    `// Use the database for your operations`
    `// ...`

  `} finally {`
    `// Ensures that the client will close when you finish/error`
    `await client.close();`
  `}`
`}`

`run().catch(console.dir);`


Make sure to replace `'your-mongodb-url'` with your actual MongoDB connection string and 'your-database-name' with the name of your database.

Before running this script, you need to install the MongoDB Node.js Driver by running `npm install mongodb` in your project directory. 
This code snippet assumes you’re using a version of `Node.js` that is compatible with the MongoDB driver you’ve installed


_**For convenience we can use the mongoBD guide and video:**_

Connect to a MongoDB Database Using Node.js

https://www.mongodb.com/developer/languages/javascript/node-connect-mongodb/










