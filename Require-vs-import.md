# Require vs. Import

In de minor hebben we inmiddels al talloze modules gebruikt, zoals express, EJS en compression. Maar je kunt ook je eigen module schrijven. Zoals component based coding. Daarin schrijf je elk element in een apart bestand (module). Deze modules zijn pakketjes code die allemaal hun eigen (soms letterlijk) functie hebben. Deze modules kun je aanroepen, om deze vervolgens te gebruiken. 

Dat aanroepen kan tegenwoordig vanaf ES6 op 2 verschillende manieren:
Import of met require()

Je bent ze misschien allebei wel eens tegen gekomen, ik in ieder geval wel. Maar wat is nou eigenlijk het verschil tussen require & import? En kunnen we er 1 tot winnaar uit roepen?

## Require
Om daar achter te komen moeten we eerst kijken wat Require() precies doet.
Require gebruik je om modules in je code te ontsluiten. Vervolgens kan je functies die in deze modules geschreven zijn gebruiken. Dit kunnen ingebouwden core NodeJS modules zijn zoals 'http', maar ook community modules die je via NPM kan installeren of lokale (eigen geschreven) modules.

#### Syntax:

Een core require:

```javascript
const http = require('http');
```

Een lokale require:

```javascript
const config = require('./config.js');
```

## Import
Het import() statement wordt gebruikt om ES modules in te laden. Je kunt met import() dus geen .json files inladen. Dit kan door de url van de module op te geven of de naam van de package.

Om import te gebruiken in Node zul je eerst in je `package.json` het volgende moeten neerzetten: `"type": "module"`

#### Syntax:

Import via URL

```javascript
import getNumber from './numbers.js';
```

Import via package naam

```javascript
import express from 'express'
```


## Verschillen
Ondanks dat import & require op het eerste oog vrijwel gelijk zijn aan elkaar zijn er toch een aantal verschillen:

### 1. Synchroon & asynchroon
Require statements zijn synchroon. De modules via require worden dus 1 voor 1 ingeladen. Als je veel modules gebruikt in een project, kan dit voor problemen zorgen.

Een import statement is asynchroon. Die heeft daar dus geen last van.

### 2. Plaatsing
Vaak zie je alle module statements bovenaan staan, maar voor require is dat niet perse nodig.
Een require statement mag namelijk overal in je code staan. 

In tegen stelling tot import. Deze moet bovenaan gedefinieerd worden, anders krijg je een error of wordt 'ie automatisch naar boven verplaatst.

### 3. Conditional
Require statements kunnen dus overal staan, maar mogen ook conditionally worden aangeroepen. Zo kun je een module inladen in een IF-statement. Modules kunnen dit niet.

Require (✅)

```javascript
if(number > 1){
   const calc = require(‘./calc.js’);
}

```

<br>
Import ❌

```javascript
if(number > 1) {   
  import calc from './calc.js'; // Error, niet mogelijk! 
}  

{   
  import calc from './calc.js'; // Error, import kan niet in blokhaken
}

```


## Conclusie
Er zijn dus zeker een paar verschillen tussen require en import. Een winnaar is niet echt uit te roepen. Het belangrijkste is om te kijken wat voor je project de beste optie is. 

----
### Bronnen
>
- https://www.educba.com/require-vs-import/
- https://flexiple.com/javascript-require-vs-import/
- https://www.geeksforgeeks.org/difference-between-node-js-require-and-es6-import-and-export/
- https://blog.bitsrc.io/javascript-require-vs-import-47827a361b77
- https://javascript.plainenglish.io/require-vs-import-in-js-82a7a47671f