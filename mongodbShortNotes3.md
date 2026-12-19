## Indexing 
An index is a data structure that helps MongoDB locate documents more efficiently.

It stores selected field values and references to the documents containing those values

• Without a suitable index, MongoDB may perform a Collection Scan (COLLSCAN).
• With a suitable index, MongoDB may perform an Index Scan (IXSCAN).

## Types of Indexes in MongoDB
 1. Single-field index – created on one field.     
  db.students.createIndex({ roll_no: 1 })

2. Compound index – created on two or more fields  
// create the compund index   
db.students.createIndex({ department: 1, marks: -1})

db.students.find({department: "CSE"}).sort({ marks: -1})

Filter by department and sort by marks

3. Text index – supports text search on indexed string fields.

// Create the text index
db.students.createIndex({ description: "text"})

// Search for the word machine
db.students.find({ $text: { $search: "machine" }})


4. Multikey index — values stored inside an array field. 
(A Multikey Index in MongoDB is an index created on a field that contains an array of values.)

Creating a Multikey Index
db.Students.createIndex({ Skills: 1 })

db.Students.find({ Skills: "Python" })



## To see all indexes on a collection:
db.students.getIndexes()   lists indexes on a collection.


## Delete indexes:
db.employees.dropIndex(“department_1”)



## Inspect the execution plan for a query on roll_no.
db.students.find({ roll_no: 103}).explain("executionStats")





#### Pymongo

pip install pymongo
python

from pymongo import mongoClient

client = mongoClient('mongodb://localhost:27017/')

db = client['CollegeDb']
student = db['student']
student.insert_one({'name':'Aditya', 'roll':1})

for st in student.find():
    print(s)

## Validator
validator={
... '$jsonSchema':{
... 'bsonType':'object',
... 'required':['name','age'],
... 'properties':{
... 'name':{'bsonType':'string', 'minLength':3},
... 'age':{'bsonType':'int', 'minimum':18}}
... }
... ,'validationLevel':'strict',
... 'validationAction':'warn'}
>>> validator={
... '$jsonSchema':{
... 'bsonType':'object',
... 'required':['name','age'],
... 'properties':{
... 'name':{'bsonType':'string', 'minLength':3},
... 'age':{'bsonType':'int', 'minimum':18}}
... }
... }

 db.create_collection('user', validator=validator, validationLevel='strict', validationAction='warn')



### Aggregate
 user.insert_many([
...      {"name": "Aman", "age": 20},
...      {"name": "Neha", "age": 25},
...      {"name": "Rahul", "age": 30},
...      {"name": "Simran", "age": 35}
...  ])

... pipline = [{
... '$group':{
... '_id':None,
... 'total_users':{'$sum':1},
... 'avg_age':{'$avg':'$age'},
... 'max_age':{'$max':'$age'},
... 'min_age':{'$min':'$age'}
... }
... }]

... result = list(user.aggregate(pipline))
... for st in result:
...      print(st)


### Logistic Regression 
from pymongo import MongoClient
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression

client = MongoClient('mongodb://localhost:27017')
db = client['school']
collection = db['student']

 data = list(coll.find({},{'_id':0}))
... df = pd.DataFrame(data)
... df['result']= df['result'].map({'Pass':1,'Fail':0})
... x = df[['marks','attendance','study_hours']]
... y = df['result']
... x_train, x_test, y_train, y_test = train_test_split(x,y,test_size=0.2)
... model = LogisticRegression()
... model.fit(x_train,y_train)
... new_data = [[75,80,5]]
... prediction = model.predict(new_data)
... print('Prediction:','pass' if prediction[0]==1 else 'fail')
...