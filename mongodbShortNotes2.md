## What is Schema 
A schema defines the structure of data stored in a database. 
It specifies: 
Fields/attributes 
Data types 
Required fields 
Relationships 
Validation rules and constraints 


## Schema in Relational Databases
In a relational database, the schema is defined before data is inserted. 
Tables have predefined: 
Columns 
Data types 
Constraints 
Every row generally follows the same structure. 


## Schemaless nature of mongodb
MongoDB is schema-flexible, meaning documents in the same collection can have different structures. 
Fields do not need to be predefined before inserting data. 

## Schema-less ≠ No Structure
Schema-less does not mean “no structure.” 
MongoDB allows flexibility in the structure of documents. 
The application can still define and follow a desired structure. 
Validation rules can also be applied to maintain data consistency.


## MongoDB Validation Using $jsonSchema

validator       Defines the validation rules for document
$jsonSchema      Specifies the structure and rules that documents must follow           
bsonType: "object"   The document must be a MongoDB  object/document

## MongoDB Validation Using $jsonSch
## Example
db.createCollection("students",{
  validator: {
    $jsonSchema: {
     bsonType: "object",
    required: [“Name”],
      properties: {
        Age: {
          bsonType: "int",
          minimum: 18,
          maximum: 30
        },
        Name: {
          bsonType: "string",
          minLength: 3,
          maxLength: 20
        },
        Department: {
          enum: ["CSE", "ECE", "IT"]
        },
      }
    }
  }
})


## Patterns 
A pattern is a rule that checks whether data follows a specific format or structure

db.createCollection("students", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["Name", "Phone","Password"],
      properties: {
        Name: {
          bsonType: "string"
        },
        Phone: {
          bsonType: "string",
          pattern: "^[0-9]{10}$"
        },
        Password: {
                  bsonType: "string",
                  pattern: "^[A-Z].*[0-9]$"
        },
        
        
      }
    }
  }
})


## How to update validation rules?
It can be used to:
Update validation rules 
Modify other collection-level settings

If you change the rule to minimum: 18, that existing document is not automatically deleted or changed. The new validation mainly affects subsequent inserts and updates.

Syntax:
db.runCommand({
  collMod: "collection_name",
  validator: {
    // new validation rules
  }
})



## View existing validation rules
Use the getCollectionInfos() method:

db.getCollectionInfos({
  name: "students15"
})




### Validation levels 
strict  -> Applies validation to all inserts and updates  - not automatically deleted or modified.
moderate  -> Gives relaxation to existing documents that are already invalid
off 

Syntax:
validationLevel: "strict"


## VAlidation action update
error - Reject the invalid document 
warn  - Allow the invalid document but generate a warning


Example:
db.runCommand({
  collMod: "students",
  validationAction: "error"
})


## Add Validation Rule with strict
Suppose we now want Age to be between 18 and 60.
db.runCommand({
  collMod: "employees",
  validator: {
    $jsonSchema: {
      bsonType: "object",
      properties: {
        Age: {
          bsonType: "int",
          minimum: 18,
          maximum: 60
        }
      }
    }
  },
  validationLevel: "strict",
  validationAction: "error"
})


## Accessing Embedded Data
db.students.find(
    {"Address.City": "Jalandhar"}
)

## updating embedded data
db.students.updateOne(
    {R_no: 101},
    {$set: {"Address.City": "Ludhiana"}}
)


## Referencing

// departments
{
    _id: 1,
    departmentName: "Computer Science"
}

// students
{
    _id: 101,
    name: "Amit",
    departmentId: 1
}


db.students.aggregate([
    {
        $lookup: {
            from: "departments",
            localField: "departmentId",
            foreignField: "_id",
            as: "department"
        }
    }
])


Here, $lookup explicitly matches: students.departmentId → departments._id
Key Point: A reference in MongoDB is a logical relationship, not an automatically enforced foreign key.


## Relationships in MongoDB
1. One-to-One (1:1) Person → Passport
2. One-to-Many (1:N)  Department → Employees
3. Many-to-Many (M:N) Students ↔ Courses


## Implementing 1:1 using Embedding
db.persons.insertOne({
  Person_ID: 101,
  Name: "Aman",
  Age: 28,
  Passport: {
    Passport_No: "P1234567",
    Country: "India",
    Expiry_Year: 2034
  }
})


## One-to-Many with Referencing

/// insert Actors

db.actors.insertMany([
  {
    Actor_ID: 201,
    Actor_Name: "Actor X"
  },
  {
    Actor_ID: 202,
    Actor_Name: "Actor Y"
  },
  {
    Actor_ID: 203,
    Actor_Name: "Actor Z"
  }
])


/// Insert movies

db.movies.insertMany([
  {
    Movie_ID: 101,
    Movie_Name: "Movie A",
    Actor_IDs: [201, 202]
  },
  {
    Movie_ID: 102,
    Movie_Name: "Movie B",
    Actor_IDs: [201, 203]
  }
])

/// Retrieve Movies with Actor Details

db.movies.aggregate([
  {
    $lookup: {
      from: "actors",
      localField: "Actor_IDs",
      foreignField: "Actor_ID",
      as: "Actor_Info"
    }
  }
])

                       

