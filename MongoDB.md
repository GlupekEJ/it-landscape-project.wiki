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


## MongoDB met Docker Compose
Maak een map aan 
In het voorbeeld gaan we de map mongo-compose aanmaken

Open de map in een editor, wij gebruiken visual studio code
Maak een nieuwe file aan 
![Schermafbeelding 2024-06-06 183407](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/7ad0f47d-3db2-4b4f-ab3f-83d04c1b9f99)

Geef het de naam docker-compose.yml
![image](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/796403c2-db8b-412e-a0ee-41b989abb829)



