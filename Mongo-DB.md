
It is no sql document data base and it uses a structered way to store and access data. (Ledger book)

**Document:**
A way to organize and store data as a set of field value pairs.

**Mongo DB Atlas:**
MongoDB Atlas is a fully-managed cloud database developed by the same people that build MongoDB. 
Atlas handles all the complexity of deploying, managing, and healing your deployments on the cloud service provider of your choice (AWS, Azure, and GCP).

* Atlas: https://cloud.mongodb.com/v2/5fbe56b9cd3fab68c99facc1#clusters
* username: m001-student
* password: m001-mongodb-basics
* mongodb+srv://m001-student:<password>@shastry.ttomw.mongodb.net/test

**Data Storing**
* MongoDB store data in JSON format.
* JSON is friendly, readable but it is text based, space and time consuming, limited data types.
* In order to avoid cons of JSON mongodb stores data in BSON format( Binary JSON) and it is not human readable. 

**Commands:**

* View collections in the active db:
`show collections`

* Switch the active db to training:
`use training`

* View all available databases:
`show dbs`

syntax : `db.{collection}.{query}`

_**FIND:**_
Find the documents with _id: 1

`db.inspections.findOne({ "_id": 1 })`

`db.zips.find({"state": "NY", "city": "ALBANY"}).pretty()` -> returns data in user readable JSON format

_**INSERT:**_

Insert three test documents:

`db.inspections.insert([ { "test": 1 }, { "test": 2 }, { "test": 3 } ])`

Insert three test documents but specify the _id values:

`db.inspections.insert([{ "_id": 1, "test": 1 },{ "_id": 1, "test": 2 },`
                       `{ "_id": 3, "test": 3 }]) `  

Insert multiple documents specifying the _id values, and using the "ordered": false option.

`db.inspections.insert([{ "_id": 1, "test": 1 },{ "_id": 1, "test": 2 },`
                       `{ "_id": 3, "test": 3 }],{ "ordered": false })`
					   
Insert multiple documents with _id: 1 with the default "ordered": true setting

`db.inspection.insert([{ "_id": 1, "test": 1 },{ "_id": 3, "test": 3 }])`

_**UPDATE:**_

Update all documents in the zips collection where the city field is equal to "HUDSON" by adding 10 to the current value of the "pop" field.

`db.zips.updateMany({ "city": "HUDSON" }, { "$inc": { "pop": 10 } }) `

$inc is used to increment the value.

Update a single document in the zips collection where the zip field is equal to "12534" by setting the value of the "pop" field to 17630.

`db.zips.updateOne({ "zip": "12534" }, { "$set": { "pop": 17630 } })`

$set is used to update the value to particular value.

Update a single document in the zips collection where the zip field is equal to "12534" by setting the value of the "popupation" field to 17630.

`db.zips.updateOne({ "zip": "12534" }, { "$set": { "population": 17630 } })`

Update one document in the grades collection where the student_id is ``250`` *, and the class_id field is 339 , by adding a document element to the "scores" array.

`db.grades.updateOne({ "student_id": 250, "class_id": 339 },`
                    `{ "$push": { "scores": { "type": "extra credit",`
                                             `"score": 100 }`
                                `}`
                     `})`

$push is used to add a new value to already existing object.

_**DELETE:**_

Delete all the documents that have test field equal to 1.

`db.inspections.deleteMany({ "test": 1 })`

Delete one document that has test field equal to 3.

`db.inspections.deleteOne({ "test": 3 })`

Drop the inspection collection.

`db.inspection.drop()`

_**LOGICAL OPERATORS:**_

`$eq `-> equal 

`$neq` -> not equal 

`$lt `-> less than 

`$gt` -> greater than  

`$lte` -> less than or equal to 

`$gte` -> greater than or equal to

syntax: `{ field : { operator : value }}`

Find all documents where the tripduration was less than or equal to 70 seconds and the usertype was not Subscriber:

`db.trips.find({ "tripduration": { "$lte" : 70 },`
                `"usertype": { "$ne": "Subscriber" } }).pretty()`
				
Find all documents where the tripduration was less than or equal to 70 seconds and the usertype was Customer using a redundant equality operator:

`db.trips.find({ "tripduration": { "$lte" : 70 },`
                `"usertype": { "$eq": "Customer" }}).pretty()`
				
Find all documents where the tripduration was less than or equal to 70 seconds and the usertype was Customer using the implicit equality operator:

`db.trips.find({ "tripduration": { "$lte" : 70 },`
                `"usertype": "Customer" }).pretty()`

syntax: `{ field: { operator : [{statement 1, statement 2...}]}}`
				
`$and` -> match all of the specified query class

`$or` -> atleast one of the query clause matches

`$nor` -> Fail to match both the clause

syntax: `{ field: { operator : {statement}}`

`$not` -> Negates the query requirement

`$and` operator is used when you want to apply and more than once in an explicit query

Find all documents where airplanes CR2 or A81 left or landed in the KZN airport:

`db.routes.find({ "$and": [ { "$or" :[ { "dst_airport": "KZN" },
                                    { "src_airport": "KZN" }
                                  ] },
                          { "$or" :[ { "airplane": "CR2" },
                                     { "airplane": "A81" } ] }
                         ]}).pretty()`

**Expressive Query Language**: `$expr`
* It allows the use of aggregation expressions within the query language.
* Allows to use variables and conditional expressions.
* Used to compare same field of same document.

Find all documents where the trip started and ended at the same station:

`db.trips.find({ "$expr": { "$eq": [ "$end station id", "$start station id"] }
              }).count()`
 
Find all documents where the trip lasted longer than 1200 seconds, and started and ended at the same station:

`db.trips.find({ "$expr": { "$and": [ { "$gt": [ "$tripduration", 1200 ]},
                         { "$eq": [ "$end station id", "$start station id" ]}
                       ]}}).count()`

NOTE : When comparing with value use syntax `field : { operator : value }` 

when comparing with field use `$expr` syntax `$expr  : { operator : [ field1, field2]} 

**Array operations:**

* `$push` allows to add an element to array.
* Turns field to an array field if it was a previously a different value.

Returns all documents in which a particular value present in an array:

`db.airbnb.find({"amenties": "wifi"})`

Returns all documents that matches all the specified values with same order:

`db.airbnb.find({"amenties": ["wifi", "Internet", ... ]})`

Returns all documents that matches all the specified values without order:

`db.airbnb.find({"amenties":{"$all": ["wifi", "Internet", ... ]}})`

Returns all documents that matches specified size:

`db.airbnb.find({"amenties":{"$size": 20}})`

Find all documents with exactly 20 amenities which include all the amenities listed in the query array:

`db.listingsAndReviews.find({ "amenities": {
                                  "$size": 20,
                                  "$all": [ "Internet", "Wifi",  "Kitchen",
                                           "Heating", "Family/kid friendly",
                                           "Washer", "Dryer", "Essentials",
                                           "Shampoo", "Hangers",
                                           "Hair dryer", "Iron",
                                           "Laptop friendly workspace" ]
                                         }
                            }).pretty()`

**Projection Syntax:**

`db.<collection>.find({ <query> },{ <projection> })`

1 -> include the field
0 -> exclude the field

You cannot use both include and exclude in the same query

Exception: for id field

`db.<collection>.find({ <query> }, { <field> : 1, "_id": 0 })`

`$elemMatch`: Matches documents that contain an array field with at least one element that matches the specified query criteria.

or

Projects only the array elements with at least one element that matches the specified criteria.

Find all documents with exactly 20 amenities which include all the amenities listed in the query array, and display their price and address:

`db.listingsAndReviews.find({ "amenities":
        { "$size": 20, "$all": [ "Internet", "Wifi",  "Kitchen", "Heating",
                                 "Family/kid friendly", "Washer", "Dryer",
                                 "Essentials", "Shampoo", "Hangers",
                                 "Hair dryer", "Iron",
                                 "Laptop friendly workspace" ] } },
                            {"price": 1, "address": 1}).pretty()`
 
Find all documents that have Wifi as one of the amenities only include price and address in the resulting cursor:

`db.listingsAndReviews.find({ "amenities": "Wifi" },
                           { "price": 1, "address": 1, "_id": 0 }).pretty()`
 
Find all documents that have Wifi as one of the amenities only include price and address in the resulting cursor, also exclude ``"maximum_nights"``. **This will be an error:*

`db.listingsAndReviews.find({ "amenities": "Wifi" },
                           { "price": 1, "address": 1,
                             "_id": 0, "maximum_nights":0 }).pretty()`
 
 
Find all documents where the student in class 431 received a grade higher than 85 for any type of assignment:

`db.grades.find({ "class_id": 431 },
               { "scores": { "$elemMatch": { "score": { "$gt": 85 } } }
             }).pretty()`
 
Find all documents where the student had an extra credit score:

`db.grades.find({ "scores": { "$elemMatch": { "type": "extra credit" } }
               }).pretty()`

**Querying array and sub documents:**
* MQL uses dot-notation to specify the address of nested elements in a document.
* To use dot notation in arrays specify the position of the elements in the array.

`db.collection.find({"field1.other field.also a field": "value"})`
* Regex is used to match the elements

`db.companies.find({ "relationships.0.person.first_name": "Mark",
                    "relationships.0.title": { "$regex": "CEO" } }`
* To check every elements in the array use `$elematch`

`db.companies.find({ "relationships":
                      { "$elemMatch": { "is_past": true,
                                        "person.first_name": "Mark" } } },
                  { "name": 1 }).count()`