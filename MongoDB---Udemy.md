### INTRODUCTION 
* Mongodb is a no sql database used to store data (mostly unstructured)
* collection is collection of documents
* document is a collection of records 
* stores data in bson format since json is text based and it is not optimised
* provides data in json format (view and query)
* less relationship between the multiple collection 

### CRUD
Create:
* insertOne(data, options)
* insertMany(data, options)

Update:
* updateOne(filter, data, options)
* updateMany(filter, data, options)
* replaceOne(filter, data, options)

Read:
* find(filter, options)
* findOne(filter, options)

Delete:
* deleteOne(filter, options)
* deletMany(filter, options)

Note: if you pass {} as filter in update or delete then it will update or delete all documents