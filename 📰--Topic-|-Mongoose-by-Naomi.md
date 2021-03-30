# Mongoose

Mongoose is een ODM (Object Data Modeling) die je kunt gebruiken om het werken met MongoDB makkelijk te maken. Het zorgt ervoor dat er makkelijker wordt vertaald van documenten in een MongoDB database naar objecten in het programma.

## Voordelen van mongoose

1. Mongoose biedt een abstracte laag bovenop MongoDB zodat je geen collections hoeft te gebruiken
2. Models in Mongoose voeren het grootste deel van het werk uit van het instellen van standaardwaarden voor documenteigenschappen en het valideren van gegevens
3. Functies kunnen worden gekoppeld aan Models in Mongoose. Dit zorgt voor naadloze integratie van nieuwe functionaliteiten
4. Code wordt flexiber en leesbaarder omdat query's functieketting worden gebruikt in plaats van ingesloten geheugensteuntjes

## Nadeel van Mongoose

Het grootste nadeel van Mongoose is dat abstractie ten koste gaat van de prestaties in vergelijking met die van native MongoDB

## Het concept van Mongoose

Mongoose maakt gebruikt van 2 dingen, schema en een model voor het opzetten. 

### Model

Een model is een wrapper voor het schema en het zorgt voor een interface voor de database. 

Alle database bewerkingen die met Mongoose op een document worden uitgevoerd, moeten naar een model verwijzen.

### Schema

Het schema definieert de structuur van het document. Dit wordt gedaan door attributen zoals;

- Data types
- Vereiste
- Uniekheid, wat betekent dat de database alleen de waarde laat zien

## Stappenplan

1. Refereren naar Mongoose
2. Het schema definiëren
3. Het model exporteren

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/25d7a324-f9e7-4a91-8353-d725fe1f6ab5/Schermafbeelding_2021-03-20_om_17.21.12.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/25d7a324-f9e7-4a91-8353-d725fe1f6ab5/Schermafbeelding_2021-03-20_om_17.21.12.png)

## Wat is er anders aan MongoDB dan Mongoose qua code?

### MongoDB

Om data uit de database te halen, gebruik je `db.collection('userdata')`

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/914b86ee-5364-46c3-aded-66c1b2748eb8/Schermafbeelding_2021-03-20_om_17.15.49.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/914b86ee-5364-46c3-aded-66c1b2748eb8/Schermafbeelding_2021-03-20_om_17.15.49.png)

## Mongoose

Model en schema maken

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b0f39b4f-51ec-4d2a-b720-500f530f8f30/Schermafbeelding_2021-03-20_om_16.58.24.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b0f39b4f-51ec-4d2a-b720-500f530f8f30/Schermafbeelding_2021-03-20_om_16.58.24.png)

Om data uit de database te halen hoef je nu alleen `User` te gebruiken.

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/057e3938-0489-4b45-b273-88e1dde0978b/Schermafbeelding_2021-03-20_om_17.15.07.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/057e3938-0489-4b45-b273-88e1dde0978b/Schermafbeelding_2021-03-20_om_17.15.07.png)

## Reflectie

Wat ik zelf fijn vind aan Mongoose is dat ik geen `db.collection` hoeft te gebruiken om data op te halen. Ik typ nu korter en dus efficiënter. Ik dacht dat het moeilijk zou zijn om dit te leren, maar eigenlijk was het makkelijker dan ik had gedacht. Mongoose is netjes en zorgt voor helderheid in code.

## Bronnen
* Node.js Crash Course Tutorial #9 - MongoDB, https://www.youtube.com/watch?v=bxsemcrY4gQ
* Introduction to Mongoose for MongoDB, https://www.freecodecamp.org/news/introduction-to-mongoose-for-mongodb-d2a7aa593c57/
* An Overview of MongoDB & Mongoose, https://medium.com/chingu/an-overview-of-mongodb-mongoose-b980858a8994
* Mongoose, https://mongoosejs.com/