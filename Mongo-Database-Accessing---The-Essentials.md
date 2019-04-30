Assuming JavaScript as your language, you will need one npm library:
 - npm install mongodb --save

At the start of your JavaScript file, include:
 - const MongoClient = require('mongodb').MongoClient;

With that, we can easily connect to a Mongol database if we can specify the a) context, b) database, and c) collection.

See the file `Mongo Database Access Example.js` for reference during this guide.

A url is necessary as part of this approach, and the Mongo database generates one for its access if we can provide the a)username, b)password, and c)context.

Mongo databases have users with varying levels of permissions, for which we have to have their username and password for usage.

With the 'Greenmap' context I made and a basic account for which: username: 'patsy' and password: 'patsy', we can create a url as such:
 - "mongodb+srv://" + username + ":" + password + "@" + context + "-crohe.gcp.mongodb.net/test?retryWrites=true"
 - "mongodb+srv://patsy:patsy@greenmap-crohe.gcp.mongodb.net/test?retryWrites=true"

With that url and the MongoClient, we can attempt to connect to the database as thus:
 - MongoClient.connect(url, {useNewUrlParser: true}, function(err, client){ });

Note: We include '{useNewUrlParser: true}' because of a deprecation issue in the interpretation of the 'url'.

Whatever we put within that function will happen in the database, providing as well the err object (for error reporting if something goes wrong) and client (an entity that is connecting to the Mongo database.) We still have to do some essential work, though:
 - const db = client.db(database_name);

In the Greenmap context, there exists a database 'sample_test' that can contain a multitude of collections.
 - const db = client.db("sample_test");

At the end of our work, we need to close that client instance provided by the `function(err, client)` code:
 - client.close();

Between the creation of the 'db' object and the 'client.close()' command, we can do all of our work in manipulating/querying the database.

See the following wiki page 'Mongo Database Accessing - Functions' for information on what we can do to that database once connected.