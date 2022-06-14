# Require vs. Import

In de minor hebben we inmiddels al talloze modules gebruikt, zoals express, EJS en compression. Maar je kunt ook je eigen module schrijven. Zoals component based coding. Daarin schrijf je elk element in een apart bestand (module). Deze modules zijn pakketjes code die allemaal hun eigen (soms letterlijk) functie hebben. Deze modules kun je aanroepen, om deze vervolgens te gebruiken. 

Dat aanroepen kan tegenwoordig met ES6 op 2 verschillende manieren:
Import() of met require()

Je bent ze misschien allebei wel eens tegen gekomen, ik in iedergeval wel. Maar wat is nou eigenlijk het verschil tussen require & import? En kunnen we er 1 tot winnaar uit roepen?

## Require
Om daar achter te komen moeten we eerst kijken wat Require() precies doet.
Require gebruik je om modules in je code te ontsluiten. Vervolgens kan je functies die in deze modules geschreven zijn gebruiken. Dit kunnen ingebouwden core NodeJS modules zijn zoals 'http', maar ook community modules die je via NPM kan installeren of lokale (eigen geschreven) modules.

```javascript
const config = require('/path/to/file');
```

## Import
Wat is import
Voorbeeld

## Verschil

## Conclusie

----
### Bronnen
>
- https://www.educba.com/require-vs-import/
- https://flexiple.com/javascript-require-vs-import/
- https://www.geeksforgeeks.org/difference-between-node-js-require-and-es6-import-and-export/
