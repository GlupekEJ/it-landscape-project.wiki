
# Opdracht db

nosql key-value bd,InMemoryDB,
DocumentDB,GraphDB

Consistency->eventual, strong


Normalisation vs Denormalisation(voor-en nadelen)

## Wat is NOSQL


NOSQL not only SQL slaan data op in andere manier dan relationele db. Is opgekomen omdat de kost van dataopslag minder werd en de kost van een dev daardoor de duurste schakel was.
Kunt er heel veel ongestructureerde data mee opslaan waardoor er meer flexibiliteit is.Ook opgekomen door het agile manifest.
horizontal scaling = scale out -> ipv van meer van de server te vragen ga je meer nodes aanspreken om het werk te verdelen.
flexible schema modeling=het data type van een veld kan verschillen in documenten in een collectie. documenten in een collectie moeten niet de zelfde set van velden hebben.

### NOSQL types
documentDB=Opslag van data in documenten op een gelijkaardige manier als json objects notatie. ieder document heeft paren van keys en values.data gevarieerede datatypes.mongoDB

Key-valueDB=simpelere vorm van db waar elk item een key en een value heeft.Amazon Dynamo Db Voor complexe object types.voor als het opvragen snel moet gaan.Caching 
GraphDb= Ddata wordt opgeslagen in nodes en edges . nodes:info van mensen , dingen,plaatsen .edges info over de relaties tussen van de nodes met elkaar.InfiniteGraph,JanusGraph

In memory = gebruikt het ram geheugen waardoor het sneller op te vragen is , maar data kan verloren gaan als ram geheugen crashed.Dragonfly, Redis, Apache Ignite, and VoltDB.



Strong consistency=alle nodes zien de zelfde data in de zelfde tijd onafhankelijk van de node

Wordt uiteindelijk consistent maar daarvoor gaan mensen die andere datacenters bezichtigen andere data te zien krijgen. Er kan dus tijdelijk inconsistente data zijn.Kunt stale data hebben.
kan onafhankelijk werken dus als er ergens een crash is is de data nog toegankelijk.



Databasenormalisatie is een techniek bij het ontwerpen van databases. Ze dient twee doelen: het spaarzaam omgaan met opslagruimte en het vermijden van meervoudige vastlegging van dezelfde data (redundantie), een potentiële bron van fouten.

denormalisatie:Denormalisatie (informatica), het intentioneel gedeeltelijk terugdraaien van de normalisatie van een gegevensmodel;