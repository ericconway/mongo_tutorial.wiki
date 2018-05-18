
**1.  Create (or download) a data file that is structured as a JSON Array of objects.  The format for this is:**

`[`

  `{json-object},`

`{json-object},`

`{json-object},`

`{json-object}`

`]`

* Note that a JSON array is wrapped in square brackets...[  ]
* A single JSON object is wrapped in curly brackets...{  }
* Multiple JSON objects within a JSON Array are listed in a comma-separated list

For example for my Customers collection here is a formatted array of Customer objects that I can import into the mongoDb.  This should be copied into a file.

`[`
`{ "name" : "Bart Simpson", "email" : "simpsons@gmail.com" },`

`{ "name" : "Jimmy Page", "email" : "zeppelin@gmail.com" },`

`{ "name" : "John Mayer", "email" : "guitar@gmail.com" },`

`{ "name" : "Chevy Chase", "email" : "snl@gmail.com" },`

`{ "name" : "Mick Jagger", "email" : "stones@gmail.com" },`

`{ "name" : "Johnny Depp", "email" : "pirates@gmail.com" },`

`{ "name" : "Bill the Cat", "email" : "billthecat@gmail.com" },`

`{ "name" : "Calvin Hobbes", "email" : "cartoon@gmail.com" },`

`{ "name" : "Sam Shepherd", "email" : "actor@gmail.com" },`

`{ "name" : "Martin Short", "email" : "notfunnyguy@gmail.com" },`

`{ "name" : "Steven Martin", "email" : "banjo@gmail.com" },`

`{ "name" : "Jim Beam", "email" : "whiskey@gmail.com" },`

`{ "name" : "Jim Morrison", "email" : "doors@gmail.com" },`

`{ "name" : "Al Pacino", "email" : "godfather@gmail.com" },`

`{ "name" : "Serena Williams", "email" : "tennis@gmail.com" },`

`{ "name" : "Kelly Anne Conway", "email" : "liar@gmail.com" }`
`]`

**2.  use mongoimport to import the records into the database.**

 - My database is named customers.  The collection is ALSO named customers.
 - The import file is named customers.json and is at c:\Users\eric\customers.json

Open up a NEW windows cmd.exe shell
`  Run cmd.exe from Windows Start Menu`

switch to the directory where mongoimport sits
`  cd c:\Program Files\MongoDB\Server\3.6\bin`
  
Use the mongoimport command below. 
-c = the collection name (customers)

-d = database name (customers)

--jsonArray tells the command to treat the json file as a json array

--file requires the full path to the import file

`c:\Program Files\MongoDB\Server\3.6\bin> mongoimport -c customers -d customers --jsonArray --file c:\Users\eric\customers.json`

`2018-05-17T22:58:09.185-0400    connected to: localhost`

`2018-05-17T22:58:09.335-0400    imported 16 documents`

3.  Connect to mongoDb with the mongo shell and view contents of the collection.

`c:\Program Files\MongoDB\Server\3.6\bin>mongo`

`MongoDB Enterprise > db`
`test`

`MongoDB Enterprise > use customers`
`switched to db customers`

`MongoDB Enterprise > db.customers.find()`
`{ "_id" : ObjectId("5afb8bc8e0ad819dbe70af5f"), "name" : "Crissy Conway", "email" : "crisconway@gmail.com" }`
`{ "_id" : ObjectId("5afb8c7fe0ad819dbe70af60"), "name" : "Kara Conway", "email" : "kbc917@gmail.com" }`
`{ "_id" : ObjectId("5afb8c7fe0ad819dbe70af61"), "name" : "Jessica Conway", "email" : "jlconway113@gmail.com", "cell" : "440-769-7757" }`
`{ "_id" : ObjectId("5afe4141ed0745c0a2ea43f2"), "name" : "Chevy Chase", "email" : "snl@gmail.com" }`
`{ "_id" : ObjectId("5afe4141ed0745c0a2ea43f3"), "name" : "Mick Jagger", "email" : "stones@gmail.com" }`
`{ "_id" : ObjectId("5afe4141ed0745c0a2ea43f4"), "name" : "Johnny Depp", "email" : "pirates@gmail.com" }`
`{ "_id" : ObjectId("5afe4141ed0745c0a2ea43f5"), "name" : "Bill the Cat", "email" : "billthecat@gmail.com" }`
`{ "_id" : ObjectId("5afe4141ed0745c0a2ea43f6"), "name" : "Calvin Hobbes", "email" : "cartoon@gmail.com" }`
`{ "_id" : ObjectId("5afe4141ed0745c0a2ea43f7"), "name" : "Sam Shepherd", "email" : "actor@gmail.com" }`
`{ "_id" : ObjectId("5afe4141ed0745c0a2ea43f8"), "name" : "Martin Short", "email" : "notfunnyguy@gmail.com" }`
`{ "_id" : ObjectId("5afe4141ed0745c0a2ea43f9"), "name" : "Steven Martin", "email" : "banjo@gmail.com" }`
`{ "_id" : ObjectId("5afe4141ed0745c0a2ea43fa"), "name" : "Jim Beam", "email" : "whiskey@gmail.com" }`
`{ "_id" : ObjectId("5afe4141ed0745c0a2ea43fb"), "name" : "Jim Morrison", "email" : "doors@gmail.com" }`
`{ "_id" : ObjectId("5afe4141ed0745c0a2ea43fc"), "name" : "Al Pacino", "email" : "godfather@gmail.com" }`
`{ "_id" : ObjectId("5afe4141ed0745c0a2ea43fd"), "name" : "Serena Williams", "email" : "tennis@gmail.com" }`
`{ "_id" : ObjectId("5afe4141ed0745c0a2ea43fe"), "name" : "Bart Simpson", "email" : "simpsons@gmail.com" }`
`{ "_id" : ObjectId("5afe4141ed0745c0a2ea43ff"), "name" : "Jimmy Page", "email" : "zeppelin@gmail.com" }`
`{ "_id" : ObjectId("5afe4141ed0745c0a2ea4400"), "name" : "John Mayer", "email" : "guitar@gmail.com" }`
`{ "_id" : ObjectId("5afe4141ed0745c0a2ea4401"), "name" : "Kelly Anne Conway", "email" : "liar@gmail.com" }`