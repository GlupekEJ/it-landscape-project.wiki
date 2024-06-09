# Wat is MongoDB

MongoDB is een no-sql database systeem waarbij data wordt opgeslagen op de document model wijze. Dit wilt zeggen dat je data vooral wordt opgeslagen in documenten in een collectie. De structuur is meestal JSON maar BSON en YAML worden ook gebruikt.
Als we verschillende mensen moeten bijhouden dan hebben die allemaal hun eigen document waarin ze worden opgeslagen. Ze moeten niet de zelfde velden hebben, zelfs niet in de zelfde collectie.

MongoDB biedt apps een heel flexibele en schaalbare databases aan. Hierdoor kun je de db snel aanpassen en krijg je geen problemen als je db groeit.

MongoDB is developer-friendly.Je kan heel veel info vinden online door de community en documentatie

MongoDB heeft goede cloud tools zoals Atlas en Realm.

De data wordt opgeslagen met {key value pairs} ook wel field-value” pairs genoemd.
Fields: Velden zijn de unieke identifiers zoals "naam" "beroep", zoals in de voorbeelden moeten ze tussen "" staan.
Value: zijn de waarden die bij een veld horen zoals "Bart","Lector" die bij de velden "naam" en "beroep" horen. de velden die een nummer type hebben moeten niet tussen "" staan.Je kan strings, arrays, nummers en nested data hebben als waarde.
{"field":value,
"field":value
}

## De nadelen van JSON
Json is niet efficient(computing), het duurt lang om te parsen

Ook niet efficiente in data-storage. Lange beschrijvingen geven gaat veel opslag ruimte vragen.
Gelimiteerd in het soort data types dat je kan opslaan, date is niet native ondersteund.

## BSON-Binary Javascript Object Notation
BSON is niet human-readable.
Het slaagt de informatie veel efficienter op, minder plaats nodig.
Meer datatypes die je kunt gebruiken t.o.v. JSON

Het is geschreven door mongoDB om een brug te vormen tussen de voordelen en de nadelen van JSON. Het wordt intern opgeslagen als BSON maar de gebruiker kan het noteren als JSON.

## Data modeling 
Data modeling gaat kijken wat de beste manier is om je data te organiseren, ga je veel data in 1 document zetten of ga je opsplitsen, dit hangt af van verschillende zaken , het kan langzamer gaan als je lange queries moet schrijven, maar door te veel samen te zetten ga je veel duplicate data krijgen.

## embedded documents
Waar je een ander document in een document gebruikt vb de nummerplaat embedden in car document.

## References
Link tussen data zodat we ze in verschillende documenten kunnen gebruiken door hun relatie.Zoals in een relationele db daarom heet het ook normalized data model.



### MongoDB shell
## mongosh

* show dbs =toont alle dbs
* use <db> = ga naar de db die je wilt gebruiken 
* db = kijk in welke db je bezig bent
* db.<collection>.find()= zoekt in een collectie in een db
* it= meer/volgende resultaten
* db.<collection>.find({"key":"value"})
* db.<collection>.find( { <field>: { $gt: <value> } } ) ook met lt lte en gte
* db.listingsAndReviews.find().sort({name:1};sorteert op naam asc voor desc -1
* db.listingsAndReviews.find({},{address: 1,grades: 1});toont adress en grades en ook id
* db.listingsAndReviews.find({},{address: 0,grades: 0});toont adress en grades niet 

* .count() telt het aantal documenten die aan de q voldoen
* .limit() stelt een limiet in van het aantal resultaten
* $exists geeft alleen reslutaten die overeenkomen met een bepaald veld
* $ne kijkt of een veld niet gelijk is aan
* $and $or voor and en or operaties
* db.books.find({ genres: ["young adult", "fantasy", "adventure"] })geeft de boeken die aan de array voldoen.
* db.listingsAndReviews.find({michelin_stars:{$all:[2018,2019]}});geeft een match voor die dat 2michelin sterren hebben of meer, dus het geeft een resultaat dat matched met wat in de array zit maar andere dingen niet uitsluit. db.<collection>.find({ <field>: { $all: [ <value1>, <value2>, … ] } })
* db.<collection>.find({ <field>: { <operator>: <value> } }) 
* db.<collection>.find({ <field>: { <operator>: <value>, <operator2>: <value2>, … } }) geeft lijst met alle waar ze aan voorwaarde 1 of 2 voldoen

* db.<collection>.find({ <filter_field>: { $elemMatch: { <array_field>: <value> }}}) 

* db.<collection>.find({ <field>: { $elemMatch: { <operator>: <value>, <operator2>: <value2>, ... } } }) geeft ten minste resultaat waar het voldoet aan de 2waarden
* db.<collection>.find({ <parent field>: { <embedded document field>: <value>, <embedded document field2>: <value2>, ... } } ) zoekt naar exacte match in embedded document
* db.listingsAndReviews.find({ "grades.grade": "C" }) als we zoeken voor match met 1 embedded field
* $size  zoekt een match met een array die de gegeven aantal elementen heeft
$in waar het in een array voorkomt en $nin waar het niet voorkomt
*mongosh # verbinden met mongodb://127.0.0.1:27017  default
*mongosh --host <host> --port <port> --authenticationDatabase admin -u <user> -p <pwd> # als je geen paswoord ingeeft vraagt een promt om je paswoord
*mongosh "mongodb://<user>:<password>@192.168.1.1:27017"
*mongosh "mongodb://192.168.1.1:27017"
*mongosh "mongodb+srv://cluster-name.abcde.mongodb.net/<dbname>" --apiVersion 1 --username <username> # MongoDB Atlas
*load("myScript.js") run een javascript file
##  crud
### Create
*db.coll.insertOne({name: "Max"})
*db.coll.insertMany([{name: "Max"}, {name:"Alex"}]) // bulk insert 
*db.coll.insertMany([{name: "Max"}, {name:"Alex"}], {ordered: false}) // ongeordende  bulk insert
*db.coll.insertOne({date: ISODate()})
*db.coll.insertOne({name: "Max"}, {"writeConcern": {"w": "majority", "wtimeout": 5000}})

## Read
db.coll.findOne() // geeft 1 resultaat
db.coll.find()    // geeft een cursor - toont 20 resultaten - "it" om er meer te zien
db.coll.find().pretty()
db.coll.find({name: "Max", age: 32}) // "AND".
db.coll.find({date: ISODate("2020-09-25T13:57:17.180Z")})
db.coll.find({name: "Max", age: 32}).explain("executionStats") // of "queryPlanner" of "allPlansExecution"
db.coll.distinct("name")

// Count
db.coll.countDocuments({age: 32}) // aggregatie gaat tellen hoeveel er zijn , nauwkeurig
db.coll.estimatedDocumentCount()  // ongeveer, gebaseerd op metadata
// Comparison
db.coll.find({"year": {$gt: 1970}})
db.coll.find({"year": {$gte: 1970}})
db.coll.find({"year": {$lt: 1970}})
db.coll.find({"year": {$lte: 1970}})
db.coll.find({"year": {$ne: 1970}})
db.coll.find({"year": {$in: [1958, 1959]}})
db.coll.find({"year": {$nin: [1958, 1959]}})

// Logical
db.coll.find({name:{$not: {$eq: "Max"}}})
db.coll.find({$or: [{"year" : 1958}, {"year" : 1959}]})
db.coll.find({$nor: [{price: 1.99}, {sale: true}]})
db.coll.find({
  $and: [
    {$or: [{qty: {$lt :10}}, {qty :{$gt: 50}}]},
    {$or: [{sale: true}, {price: {$lt: 5 }}]}
  ]
})

// Element
db.coll.find({name: {$exists: true}})
db.coll.find({"zipCode": {$type: 2 }})
db.coll.find({"zipCode": {$type: "string"}})

// Aggregation Pipeline
db.coll.aggregate([
  {$match: {status: "A"}},
  {$group: {_id: "$cust_id", total: {$sum: "$amount"}}},
  {$sort: {total: -1}}
])

// Text search met een "text" index
db.coll.find({$text: {$search: "cake"}}, {score: {$meta: "textScore"}}).sort({score: {$meta: "textScore"}})

// Regex
db.coll.find({name: /^Max/})   // Max waarde


// Array
db.coll.find({tags: {$all: ["Realm", "Charts"]}})
db.coll.find({field: {$size: 2}}) 
db.coll.find({results: {$elemMatch: {product: "xyz", score: {$gte: 8}}}})

// Projections
db.coll.find({"x": 1}, {"actors": 1})               // actors + _id
db.coll.find({"x": 1}, {"actors": 1, "_id": 0})     // actors
db.coll.find({"x": 1}, {"actors": 0, "summary": 0}) // elles behalve "actors" en "summary"

// Sort, skip, limit
db.coll.find({}).sort({"year": 1, "rating": -1}).skip(10).limit(3)

// Read Concern
db.coll.find().readConcern("majority")

### Update

db.coll.updateOne({"_id": 1}, {$set: {"year": 2016, name: "Max"}})
db.coll.updateOne({"_id": 1}, {$unset: {"year": 1}})
db.coll.updateOne({"_id": 1}, {$rename: {"year": "date"} })
db.coll.updateOne({"_id": 1}, {$inc: {"year": 5}})
db.coll.updateOne({"_id": 1}, {$mul: {price: NumberDecimal("1.25"), qty: 2}})
db.coll.updateOne({"_id": 1}, {$min: {"imdb": 5}})
db.coll.updateOne({"_id": 1}, {$max: {"imdb": 8}})
db.coll.updateOne({"_id": 1}, {$currentDate: {"lastModified": true}})
db.coll.updateOne({"_id": 1}, {$currentDate: {"lastModified": {$type: "timestamp"}}})

// Array
db.coll.updateOne({"_id": 1}, {$push :{"array": 1}})
db.coll.updateOne({"_id": 1}, {$pull :{"array": 1}})
db.coll.updateOne({"_id": 1}, {$addToSet :{"array": 2}})
db.coll.updateOne({"_id": 1}, {$pop: {"array": 1}})  // laatste element
db.coll.updateOne({"_id": 1}, {$pop: {"array": -1}}) // eerste element
db.coll.updateOne({"_id": 1}, {$pullAll: {"array" :[3, 4, 5]}})
db.coll.updateOne({"_id": 1}, {$push: {"scores": {$each: [90, 92]}}})
db.coll.updateOne({"_id": 2}, {$push: {"scores": {$each: [40, 60], $sort: 1}}}) //gesorteerde array 
db.coll.updateOne({"_id": 1, "grades": 80}, {$set: {"grades.$": 82}})
db.coll.updateMany({}, {$inc: {"grades.$[]": 10}})
db.coll.updateMany({}, {$set: {"grades.$[element]": 100}}, {multi: true, arrayFilters: [{"element": {$gte: 100}}]})

// FindOneAndUpdate
db.coll.findOneAndUpdate({"name": "Max"}, {$inc: {"points": 5}}, {returnNewDocument: true})

// Upsert
db.coll.updateOne({"_id": 1}, {$set: {item: "apple"}, $setOnInsert: {defaultQty: 100}}, {upsert: true})

// Replace
db.coll.replaceOne({"name": "Max"}, {"firstname": "Maxime", "surname": "Beugnet"})

// Write concern
db.coll.updateMany({}, {$set: {"x": 1}}, {"writeConcern": {"w": "majority", "wtimeout": 5000}})

### Delete
db.coll.deleteOne({name: "Max"})
db.coll.deleteMany({name: "Max"}, {"writeConcern": {"w": "majority", "wtimeout": 5000}})
db.coll.deleteMany({}) // WARNING! Deletes al de docs maar niet de collection zelf en zijn index definieties ook niet
db.coll.findOneAndDelete({"name": "Max"})

## Databases en collections
### drop
db.coll.drop()    // verwijder de collection zelf en zijn index definieties 
db.dropDatabase() 
### Create Collection
// Create collection met een $jsonschema
db.createCollection("contacts", {
   validator: {$jsonSchema: {
      bsonType: "object",
      required: ["phone"],
      properties: {
         phone: {
            bsonType: "string",
            description: "must be a string and is required"
         },
         email: {
            bsonType: "string",
            pattern: "@mongodb\.com$",
            description: "must be a string and match the regular expression pattern"
         },
         status: {
            enum: [ "Unknown", "Incomplete" ],
            description: "can only be one of the enum values"
         }
      }
   }}
})

Deze commands en veel meer zijn [hier](https://www.mongodb.com/developer/products/mongodb/cheat-sheet/) te vinden.

## MongoDB met Docker Compose
Maak een map aan. 
In het voorbeeld gaan we de map mongo-compose aanmaken.

Open de map in een editor, wij gebruiken visual studio code.
Maak een nieuwe file aan. 
![Schermafbeelding 2024-06-06 183407](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/7ad0f47d-3db2-4b4f-ab3f-83d04c1b9f99)

Geef het de naam docker-compose.yml.
![image](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/796403c2-db8b-412e-a0ee-41b989abb829)

In deze file gaan we alles wat we nodig hebben zetten.

We beginnen met de versie van docker-compose die we willen gebruiken.

![image](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/eca8308f-c8ca-442d-b007-a8ce5fa24aaf)

Dan de services, alles wat we hier zetten gaat runnen als een container wanneer we de docker compose up command uitvoeren.

![image](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/ce2c0378-c1b0-4888-92e8-9f03767c7d4d)

We kiezen voor image : mongo:4.4 omdat 5+ niet op alle toestellen werkt , je kan altijd testen of het voor u wel werkt.

We moeten de volumes setup doen in de top level. 

![image](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/365da15f-d941-449b-ad44-85bbe89c1e97)

![image](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/eb4c7a03-7899-4957-a6a3-e74927ce1920)

Dan moeten bepalen dat de image de volume gaat gebruiken.

![image](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/76eb9c35-2adc-4a78-a2a9-d0a6e44f1555)

Zorg dat - mongodata:/data/db niet op de lijn van volumes: staat. En vergeet zeker de spatie tussen - en m niet, zonder spatie gaat het niet werken en kan het zijn dat de editor volumes: -mongodata:/data/db op de zelfde lijn gaat zetten, waardoor het fout gaat lopen.

Nu de yml file klaar is kunnen we de command uitvoeren. Dit kan alleen in de juiste map, dus zorg ervoor dat je in de terminal in de map zit waar de docker-compose.yml file staat.

![image](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/d79565b3-f83e-454f-a1f5-451cfad58151)

Als we nu in Docker Desktop gaan kijken zien we dit bij de containers.

![image](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/7328a485-51aa-49f1-9ed0-2796736b6343)

En bij de volumes zien we dat er een volume is gemaakt met als prefix de naam van onze folder.

![image](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/163c077f-5bc8-4e46-8957-b887a9354f0a)

We kunnen met MongoDB for VS Code gaan connecteren.

![image](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/e7552226-a892-40e3-bb9a-a38f366d061a)

Als je bij de connections de localhost met de port die we hebben gekozen probeert uit te vouwen gaat het de verbinding maken.

![image](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/e301ba89-b711-4fa7-8bdc-b4181aa8f1e5)

Hier moeten we rechter muisclick doen en edit connection kiezen.

![Schermafbeelding 2024-06-06 200049](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/ae15ee56-b8f0-4290-932c-b190b4c04e1c)

Dan selecteren we de open form optie.

![Schermafbeelding 2024-06-06 200128](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/b87dca1e-6a7b-4739-8371-db84326ab13c)

We krijgen dit te zien. 

![image](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/2eb1a510-80f8-46d7-94e3-028b176378ab)

We selecteren nu  Authentication en geven de naam en password in die we in de compose file gebruikt hebben.

![image](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/6a4e9bda-57db-4791-9465-4c72ce4e354c)
 
Als we op uitvouwen clicken dan zien we de databases zien.

![image](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/8169e3a8-4e88-47e6-acba-557de26c499e)


Nu kunnen we een database toevoegen als we willen door op localhost een rechter muisclick te doen. 

![image](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/f2b9065e-252c-4f12-85e7-9e12174ecc10)

Dit maakt voor ons een .js file. 

![image](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/56c2d290-3f8d-45e5-a4cd-f09cf75a0867)

Kies de naam van de database en collection. Verander collection naar collectionName.

![image](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/f65b90d7-338b-4009-a69c-005f3b068d6a)


Verander  db.createCollection(collection) naar const collection = db.createCollection(collectionName);
Maak een student array aan.

![image](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/3219f0b6-9cdb-44be-ad12-2f2f0b20ac5f)



Insert de studenten en doe een .find() om te zien of ze zijn toegevoegd.

![image](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/d9949837-1845-4d7b-8e02-c7925c028251)

Druk op de play knop om de code te runnen.

![image](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/c1f7af1a-02c4-4ccc-94b8-c2d2168bc5bf)




We krijgen een pop-up waar we ja op antwoorden.

![image](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/67992b5c-d0ee-48aa-ad94-9b619f7d95c6)


En we krijgen het resultaat van de find te zien.

![image](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/a69c7496-7e79-4a32-beec-0c9a36af5571)

En we zien ook dat de database is aangemaakt. 

![image](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/be14dea1-f38e-4e1a-b9c3-7e8950b43285)

Als we in de database bij collections view documents kiezen dan zien we de lijst met studenten die juist is aangemaakt.
















