## cap any two out of 3 

CP = mongoDb, Hbase
AP = Cassandra , Amanzon DynamoDB
CA = sql 

Data models 

key:value => name :'Aditya'  ->  Redish, Amazon Dynamo Db
document => 'name':'Aditya' - > MongoDB, CouchDB
column-oriented => Apache Cassandra, Hbase
graph = Neo4j



##        MongoDB Architecture

    interface(shell(mongosh), compass, application)

           |
     server(mongod)
            |
        Database


## In advance MongoDB Architecture 
there is additional layer called mongos(Router) directs to right shard
 

## BSON 
It extends JSON by supporting additional data types such as Date, ObjectId, and Binary Data. 

## A newly selected database will not appear in show dbs until data is inserted into it.


## 
_id is the unique identifier of a document within a collection.
Every document must have a unique _id.
If we don't provide one, MongoDB generates it automatically.


### basic commands
show dbs
show collections
use database_name
db.createCollection('colleciton_name')
db.dropDatabase()
db.dropCollection('student')




## Suppose we want students who are:
studying BCA 
and aged 21 
We can write:
db.students.find({
    course: "BCA",
    age: 21
})



## Find students older than 20:
db.students.find({
    age: { $gt: 20 }
})


## 
db.students.find({
    course: { $ne: "BCA" }
})


## Instead of writing separate conditions, use $in.
db.students.find({
    course: {
        $in: ["BCA", "MCA"]
    }
})


## 
db.students.find({
    course: {
        $nin: ["BCA", "MCA"]
    }
})


## Projection (Select Specific Fields)
To display selected fields only:
db.students.find(
    { },
    {
        name: 1,
        course: 1
    }
)


The first { } means: No filtering condition — consider all documents.
Note that _id is included by default.
If we don't want _id, then write _id:0


## Update Operation – updateMany
db.students.updateMany(
  {branch:"CSE"},
  {$set:{dept:"Computer Science"}}
)

## Delete operation 

db.students.deleteMany({branch:"IT"})


## Date data type
ISODate()                                                         // current date & time
ISODate("2023-08-01")                                // date only
ISODate("2023-08-01T00:00:00Z“)            // date + time

{
  name: "Aryan Maan",                                           // String
  rollNo: 101,                                                            // Integer
  cgpa: 8.5,                                                                // Double
  isActive: true,                                                         // Boolean
  admissionDate: ISODate("2023-08-01"),          // Date
  subjects: ["AI", "ML"],                                          // Array
  address: {                                                               // Object
    city: "Delhi",
    pincode: 110001
  }
}


## Logical Operators
$and
$or
$nor
$not

## $and

db.students.find({
    $and: [
        { course: "BCA" },
        { age: { $gt: 20 } }
    ]
})

## $not 
db.student.find({
    age:{ $not:{$gt:20} }
})

## data mode types = 4;
## data modelling types = 2

## Data Modeling in MongoDB
Data modeling is the process of deciding how data should be structured and stored in a database.

MongoDB data modeling approaches:
Embedding 
Referencing


## Embedded Data Model
Data stored inside a document.

{
    name: "Amit",
    age: 20,
    course: "BCA",

    address: {
        city: "Delhi",
        state: "Delhi",
        pincode: 110001
    }
}


## Referenced Data Model
Data stored in separate documents.

db.departments.insertOne({
    _id: 1,
    departmentName: "Computer Science"
})


db.students.insertOne({
    name: "Amit",
    age: 20,
    departmentId: 1
})


db.employees.aggregate([
    {
        $lookup: {
            from: "departments",
            localField: "department_Id",
            foreignField: "_id",
            as: "departmentInfo"
        }
    }
])

## indexing 
db.students.createIndex({
    age: 1
})
1 represents ascending order.

## To see all indexes on a collection:
db.students.getIndexes()


## Delete indexes:
db.employees.dropIndex(“department_1”)

## stats 
MongoDB provides the explain() method to check how MongoDB executes a query

db.students.find({roll:101}).explain("executionStats")





