1.  Review the following Reference:  
https://docs.mongodb.com/manual/tutorial/write-scripts-for-the-mongo-shell/

2.  Write a simple script using Notepad++ or a simple text editor.  Save the file with a .js extension.

Example:  The following script first creates a connection to Mongo.  This format looks on localhost/default port for a running MongoDb server.  It then uses the connection to get the 'Customers' data collection.  It then uses find() to retrieve all records from that collection, iterates through the list and uses the Mongo-specific printjson to print it to screen.

* I named the file listCustomers.js
* I saved it to c:\Users\eric\scripts

Contents of listCustomers.js...

`conn = new Mongo();`

`db = conn.getDB("customers");`

`cursor = db.customers.find();`

`while ( cursor.hasNext() ){`

    `printjson(cursor.next());`

`}`

3.  Run this from a regular Windows cmd.exe shell.  Do not run it from within the mongo shell.

c:\Program Files\MongoDB\Server\3.6\bin>mongo localhost:27017/customers c:\Users\eric\scripts\listCustomers.js

Output:

`MongoDB shell version v3.6.4`
`connecting to: mongodb://localhost:27017/customers`
`MongoDB server version: 3.6.4`
`{`
        `"_id" : ObjectId("5afb8bc8e0ad819dbe70af5f"),`
        `"name" : "Crissy Conway",`
        `"email" : "crisconway@gmail.com"`
`}`
`{`
        `"_id" : ObjectId("5afb8c7fe0ad819dbe70af60"),`
        `"name" : "Kara Conway",`
        `"email" : "kbc917@gmail.com"`
`}`
`{`
        `"_id" : ObjectId("5afb8c7fe0ad819dbe70af61"),`
        `"name" : "Jessica Conway",`
        `"email" : "jlconway113@gmail.com",`
        `"cell" : "440-769-7757"`
`}`
`{`
        `"_id" : ObjectId("5afe4141ed0745c0a2ea43f2"),`
        `"name" : "Chevy Chase",`
        `"email" : "snl@gmail.com"`
`}`
`{`
        `"_id" : ObjectId("5afe4141ed0745c0a2ea43f3"),`
        `"name" : "Mick Jagger",`
        `"email" : "stones@gmail.com"`
`}`
`{`
        `"_id" : ObjectId("5afe4141ed0745c0a2ea43f4"),`
        `"name" : "Johnny Depp",`
        `"email" : "pirates@gmail.com"`
`}`
`{`
        `"_id" : ObjectId("5afe4141ed0745c0a2ea43f5"),`
        `"name" : "Bill the Cat",`
        `"email" : "billthecat@gmail.com"`
`}`
`{`
        `"_id" : ObjectId("5afe4141ed0745c0a2ea43f6"),`
        `"name" : "Calvin Hobbes",`
        `"email" : "cartoon@gmail.com"`
`}`
`{`
        `"_id" : ObjectId("5afe4141ed0745c0a2ea43f7"),`
        `"name" : "Sam Shepherd",`
        `"email" : "actor@gmail.com"`
`}`
`{`
        `"_id" : ObjectId("5afe4141ed0745c0a2ea43f8"),`
        `"name" : "Martin Short",`
        `"email" : "notfunnyguy@gmail.com"`
`}`
`{`
        `"_id" : ObjectId("5afe4141ed0745c0a2ea43f9"),`
        `"name" : "Steven Martin",`
        `"email" : "banjo@gmail.com"`
`}`
`{`
        `"_id" : ObjectId("5afe4141ed0745c0a2ea43fa"),`
        `"name" : "Jim Beam",`
        `"email" : "whiskey@gmail.com"`
`}`
`{`
        `"_id" : ObjectId("5afe4141ed0745c0a2ea43fb"),`
        `"name" : "Jim Morrison",`
        `"email" : "doors@gmail.com"`
`}`
`{`
        `"_id" : ObjectId("5afe4141ed0745c0a2ea43fc"),`
        `"name" : "Al Pacino",`
        `"email" : "godfather@gmail.com"`
`}`
`{`
        `"_id" : ObjectId("5afe4141ed0745c0a2ea43fd"),`
        `"name" : "Serena Williams",`
        `"email" : "tennis@gmail.com"`
`}`
`{`
        `"_id" : ObjectId("5afe4141ed0745c0a2ea43fe"),`
        `"name" : "Bart Simpson",`
        `"email" : "simpsons@gmail.com"`
`}`
`{`
        `"_id" : ObjectId("5afe4141ed0745c0a2ea43ff"),`
        `"name" : "Jimmy Page",`
        `"email" : "zeppelin@gmail.com"`
`}`
`{`
        `"_id" : ObjectId("5afe4141ed0745c0a2ea4400"),`
        `"name" : "John Mayer",`
        `"email" : "guitar@gmail.com"`
`}`
`{`
        `"_id" : ObjectId("5afe4141ed0745c0a2ea4401"),`
        `"name" : "Kelly Anne Conway",`
        `"email" : "liar@gmail.com"`
`}`