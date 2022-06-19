# Promise vs. Async await
In JavaScript is het mogelijk om code asynchroon uit te voeren. Bijvoorbeeld voor het ophalen van data uit een database. Om deze processen uit te voeren kun je gebruik maken van promises en de async await methodes. Met deze methodes kun je code schrijven die bijvoorbeeld verteld wat er na dat de data is opgehaald moet gebeuren. 

## Promise
Een promise zegt eigenlijk al wat het doet: een belofte. Een belofte dat het geen waar je naar vraagt wordt uitgevoerd. Met een promise hou je een asynchroon event in de gaten, als het ware. 
Een promise kijkt of het event is uitgevoerd of niet en wat er moet gebeuren na het event.

Een promise heeft drie states:

1. **Pending** <br>
	Afwachten tot dat het event is gebeurd.
2. **Resolved** <br>
	Wanneer het event succesvol is afgerond.
3. **Rejected** <br>
	Wanneer er een error is geweest tijdens het event

### Syntax
De syntax die promise gebruikt wanneer het gelukt is, is .then() en als er een error is .catch()

```javascript
const promise = new Promise( (resolve, reject) => {
  let number = 1
  if (number = 1) {
    resolve(number)
  } else {
    reject('error')
  }
})

  promise
    .then((response) => {
      console.log(response)
    })
    .catch((err) => {
      console.log(err)
    })

```

## Async await
Async await is eigenlijk hetzelfde als een Promise. Waarom bestaat het dan, vraag je je waarschijnlijk af? Het is een versimpeling van de syntax, ook wel 'Syntactic sugar'. Een Async await is veel beter te lezen dan een promise, zo begrijp je sneller wat er nu precies gebeurt in het event.

`await` kan alleen gebruikt worden in een asynchrone functie. Dit wordt gebruikt om deze functie uit te voeren en te wachten tot dat het resolve of reject terug krijgt. Async await heeft dan ook niet echt states. het is gelukt of niet gelukt.

Als je `await` gebruikt blokkeert het de uitvoering van de code eronder. Deze 'wacht' dan ook tot dat er iets terug komt vanuit het event.

### Syntax
De syntax die async await gebruikt is try{} en als er een error is wordt deze opgevangen door catch{}

```javascript
const promiseFunc = () => {
  const promise = new Promise((resolve, reject) => {
    let number = 1
    if (number = 1) {
      resolve(number)
    } else {
      reject('error')
    }
  })

  return promise
}
 
const setPromise = async () => {
  try {
    let response = await promiseFunc()
    console.log(response)
  } catch (err) {
    console.log(err)
  }
}
 
setPromise()

```


## Conclusie
Het verschil tussen Promise en Async await zit 'm dus vooral in de syntax. Bij Async await is deze logischer en beter te lezen.

----
### Bronnen
>
- https://www.isaac.nl/nl/developer-blog/promises-and-async-await
- https://www.geeksforgeeks.org/difference-between-promise-and-async-await-in-node-js/#:~:text=Promise%20is%20an%20object%20representing,the%20code%20execute%20more%20synchronously.
- https://betterprogramming.pub/should-i-use-promises-or-async-await-126ab5c98789
- https://www.loginradius.com/blog/engineering/callback-vs-promises-vs-async-await/