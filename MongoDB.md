# Wat is MongoDB

MongoDB is een database systeem waarbij data wordt opgeslagen op de document model wijze. Dit wilt zeggen dat je data vooral wordt opgeslagen in documenten in een collectie. De structuur is meestal JSON maar BSON en YAML worden ook gebruikt.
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


