The essential operations we can do once connected to the Mongo Database are a)finding, b)inserting, c)updating, d)deleting, and e)indexing.

In most any operation we perform, we will want the collection to do work on it.
 - const collection = db.collection(collection_name);

In my Greenmap context, we have a collection called 'hold':
 - const collection = db.collection('hold');

With the object 'collection', we can perform a multitude of functions: deleteOne/Many, updateOne/Many, insertOne/Many, and find. (More as well, but the API are hard to find; check this for a good start, though: https://www.npmjs.com/package/mongodb)

a) Finding
 - collection.find({}).toArray(function(err, docs){ console.log(docs); }

This function will return all documents within the collection as an array and print it to the console. We can specify a subset of those documents within the ({ }) part of the collection.find.
 - collection.find({'a': 2}).toArray(function(err, docs){ console.log(docs); }

In this example, only documents that, for the field 'a', contain the value 2 will be in the set of documents 'docs'.

b) Inserting
 - collection.insertMany([{a:1},{a:2},{a:3}], function(err, result) { <code here> }

This function inserts several documents into the collection as specified in the list [ {a:1}, {a:2}, {a:3} ]. There also exists a variation:
 - collection.insertOne({c:43}, function(err, result){ <code here> }

This is for only one insertion. The object specified in the `function(err, result)` called 'result' contains information about the process, result.result.n and result.ops.length which both check for the number of inserted documents. By and large using the 'results' object does not seem necessary, but do check the API for more information if interested.

c) Updating
 - collection.updateOne({a:2}, { $set: {b:1} }, function(err, result) { <code here> }

This function updates an existing document in a format <query>, <update>, <function>. Query will be the defining feature in finding what documents to update, Update decides what changes to make ($set, for example, sets a field 'b' to 1), and the Function being a response we can describe using 'err' and 'result'.

As always, there is also the option:
 - collection.updateMany({a:2}, {$set: {b:1} }, function(err, result) { <code here> }

The Many modifier permits all found documents matching that term to be affected as later specified instead of just the first. However, in either case, we can add additional terms within the Query to further specify:
 - collection.updateOne({a : 2, b : 1}, {$set: {b : 1} }, function(err, result) { <code here> }

Additionally, the Update we perform can have multiple components, albeit each labeled with the $set prefix (or whatever other specifier we use.)
 - collection.updateMany({a : 2, b : 1}, {$set: {b : 1}, $set: {c : 4} }, function(err, result) { <code here> }

d) Deleting
 - collection.deleteOne({a:3}, function(err, result){ <code here> }

This function removes documents from the specified collection with the One/Many modifiers (deleteOne/deleteMany) explained previously. A term matching that in the Query is removed from the collection, with resulting information included in the 'result' object.

e) Indexing
 - db.collection(collectionName).createIndex({a : 1}, null, function(err, results) { });

This function selects an index for the specified collection; it functions slightly different than the other functions described previously. Having selected a collection, we can specify a certain term for it that an exhaustive search will check instead of delving into each document within that collection, speeding up read operations.

This last part is less familiar to me conceptually, but:
 - https://docs.mongodb.com/manual/indexes/#index-types
 - https://docs.mongodb.com/manual/tutorial/analyze-query-plan/

This all describes basics of using the javascript mongodb library for manipulating a Mongo database, as described here:
 - https://www.npmjs.com/package/mongodb