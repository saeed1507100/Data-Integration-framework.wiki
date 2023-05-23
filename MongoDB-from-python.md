## NoSQL & Document DB
NoSQL DB options: cassandra, couchdb, ravendb, mongoDB
How Document Databases works:
- { col list,
records: [{},{}..{}]
}

NoSQL is for operational DB. Integration DB should be Relational DB.

## Modelling data with documents
Same as RDBMS but, we do not keep data in separate tables always.
E.g. ratings are embedded in books table if needed 80% of time. if some attr are not needed that frequently, you do not want to embed it. use separate table joined by book_id.

Design your model according to the most queries to serve optimally. See official [documentation for data modelling in MongoDB](https://www.mongodb.com/docs/manual/core/data-modeling-introduction/). 

## Mongosh (MongoDB Shell)
A shell environment to interact with MongoDB Deployments (query, DB operations)

## MongoDB CRUD operations:
### 1. Create/Insert
Insert operation will create the collection(table) if not exist already. E.g.
```
db.collection_name.insertOne({name: "saeed", age: 26})
db.collection_name.insertMany([{name: "saad", age: 23}, {name: "jaid", age: 18)
```

### 2. Read/Find
Retrieve document(row) from collections(table)

```
db.collection_name.find({name:"saeed"}).limit(5) # with filtering and limit
db.collection_name.find( {} ) # select *
```

## MongoEngine (ODM) & pymongo

## RoboMongo

