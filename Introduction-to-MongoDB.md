***
### Scope: 
1. Install MongoDB
2. Overview of MongoDB basics
3. Using MongoDB Compass
***
### 1. Install MongoDB and MongoDB Compass:<br>
* MongoDB: https://www.mongodb.com/download-center/community
* MongoDB Compass: https://www.mongodb.com/download-center/compass

#### Installing on a Mac

* Remove all previous references to mongodb
* Make sure you have homebrew installed
* Run `brew tap mongodb/brew`
* Run `brew info mongodb` to make sure mongodb is available on tap
* Run `brew install mongodb-community` to install mongdb
* Run `brew services start mongodb-community` to start mongodb and also set it up to run at startup
* Run `brew services stop mongodb-community` to stop mongodb and remove it from starting at startup


### 2. Overview of MongoDB basics
a. **SQL vs NoSQL**: <br>
* SQL databases are primarily Relational Databases (RDBMS); whereas NoSQL database is primarily non-relational or distributed database.
* SQL is table-based whereas NoSQL can be either of document-based, key-value pairs, graph databases or wide-column stores.
* Schema: SQL databases have predefined schema whereas NoSQL databases have a dynamic schema for unstructured data.
* Scalability: SQL databases are vertically scalable whereas the NoSQL databases are horizontally scalable.

b. **Types of NoSQL databases**: <br>
* **Document Based**:  Pair each key with a complex data structure known as a document. Documents can contain many different key-value pairs, or key-array pairs, or even nested documents. MongoDB is the most popular of these databases.
* **Key-Value Pairs**: Are the simplest. Every item in the database is stored as an attribute name (or "key") together with its value. Riak, Voldemort, and Redis are the most well-known in this category.
* **Graph Databases**: Are used to store information about networks, such as social connections. Examples are Neo4J and HyperGraphDB.
* **Wide Column Stores**: Store data together as columns instead of rows and are optimized for queries over large datasets. The most popular are Cassandra and HBase.



c. **MongoDB**:
<br> MongoDB is a document database with the scalability and flexibility that you want with the querying and indexing that you need. <br>
   
![RDBMS terminology with MongoDB](https://i.ibb.co/ZBF4H4s/Lab1.png)

d. **MongoDB Queries**: <br>
* Database
   * Create database: <br>
		`use DATABASE_NAME`<br>
         Ex:`use Workshop1`
   * Currently selected database: <br>
        `db`
   * Drop database: <br>
        `db.dropDatabase()` 
   * Show databases: <br>
         `show dbs`
* Collections
   * Create collection: <br>
		`db.createCollection(COLLECTION_NAME)`<br>
        Ex:`db.createCollection("Students")` 
   * Drop collection: <br>
        `db.COLLECTION_NAME.drop()`<br>
        Ex:`db.Students.drop()`
   * Show collections: <br>
         `show collections`
* Documents
   * Insert document: <br>
		`db.COLLECTION_NAME.insert(document)` <br>
         Ex (Single Insert):`db.Students.insert({"Name":"John Wu","Email":"jhon@cmu.edu"})`<br>
         Ex (Multi Insert):`db.Students.insert([{"Name":"Alex","Email":"alex@cmu.edu"},{"Name":"Sam","Email":"sam@cmu.edu","Address":"90 Evandale Ave"}])`
   * Query documents: <br>
      * Display all the documents in a non-structured way: <br>
         `db.COLLECTION_NAME.find()` <br>
          Ex:`db.Students.find()`
      * Display all the documents in a structured way: <br>
         `db.COLLECTION_NAME.find().pretty()` <br>
          Ex:`db.Students.find().pretty()`
      * AND & OR queries: <br>
         `db.COLLECTION_NAME.find({$and: [{key1: value1}, {key2:value2}]}).pretty()` <br>
          Ex:`db.Students.find({$and: [{"Name": "Sam"}, {"Email":"sam@cmu.edu"}]}).pretty()`
      * 'Likes' queries: <br>
         `db.COLLECTION_NAME.find({"FIELD":{$lt:VALUE}}).pretty()` <br>
          Ex:`db.Students.find({"Age":{$lte:23}}).pretty()`          

   * Update documents: <br>
		* The update() method updates the values in the existing document:<br>
           `db.COLLECTION_NAME.update(SELECTION_CRITERIA, UPDATED_DATA)`<br>
            Ex:`db.Students.update("Name":"Sam",{$set:{"Age":23}})`
        * The save() method replaces the existing document with the new document passed in the save() method:<br>
           `db.COLLECTION_NAME.save({_id:ObjectId(),NEW_DATA})`<br>
            Ex:`db.Students.save({"_id" : ObjectId("5d646e92a0bb48c5ff9daf6f"),"Name" : "Alex","Age" : "24"})` 

   * Delete documents: <br>
         `db.COLLECTION_NAME.remove(DELLETION_CRITTERIA)`<br>
          Ex:`db.Students.remove({"Name":"John Wu"})`

### 3. Using MongoDB Compass
* Tutorial: https://docs.mongodb.com/manual/tutorial/getting-started/
