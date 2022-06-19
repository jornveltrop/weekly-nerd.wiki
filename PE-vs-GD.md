# Progressive Enhancement vs. Graceful Degradation

Toegankelijkheid is een belangrijk aspect voor web technologie. Twee technieken die je vaak tegenkomt voor het toegankelijk maken met betrekking tot verschillende browsers en versies zijn progressive enhancement en graceful degradation. 

Beide technieken zijn manieren om de best mogelijke optie voor het desbetreffende apparaat en de browser weer te geven. 

Zowel voor PE (Progressive enhancement) en GD (Graceful degradation) zijn er geen regels of standaard templates. PE en GD zijn meer een soort methodes en denkwijze, waar je tijdens het coderen rekening mee houdt. 

Maar wat is nu precies het verschil tussen PE & GD?

## Progressive Enhancement
Bij progressive enhancement bouw je eerst de basis. Deze basis bevat de core functionaliteit van de applicatie en werkt in het liefst alle, maar in ieder geval zo veel mogelijk browsers. <br>

Vervolgens bouw je elke extra functionaliteit boven op deze basis laag. Als de browser van de bezoeker deze functionaliteit ondersteund, wordt deze getoond. 

Progressive enhancement is dus een manier van denken vanuit het primitieve. Wat is echt nodig? En wat kan ik daar later aan toevoegen?

Door altijd te beginnen met de basis, zal je een robuuste website krijgen die voor iedereen toegankelijk is. 

Tiffany Tse bracht daarbij een mooie vergelijking: Een taart. Bij een taart maak je eerst de cake. Dat is de basis. Vervolgens voeg je bijvoorbeeld een laag marsepein toe over de cake en als laatste maak je de taart af met toppings en kaarsjes.

In web zou je dit kunnen zien als volgt:
HTML is de basis laag, de cake. Vervolgens voeg je CSS toe en eindig je met Javascript als topping. 

Als Javascript en CSS wegvallen heb je altijd de basis nog. De cake. Ik bedoel HTML.

<img src="./images/pe_taart.gif" width="75%">

## Graceful Degradation
Bij graceful degradation bouw je de web functionaliteit helemaal 'compleet' met alle features die bijdragen aan de user experience werkend in moderne browsers. Vervolgens schaal je de user experience af als de browser iets niet ondersteund. 

Zo behoudt je alsnog de core functionaliteit, maar extra's vallen af zodra deze niet ondersteund worden. Bij Graceful Degradation ben je dus vooral bezig met fallbacks creëren.

## Conclusie

> “Degrading gracefully means looking back whereas enhancing progressively means looking forward whilst keeping your feet on firm ground. ~ Christian Heilmann ”

<img src="./images/pe_gd.jpeg" width="100%" style="max-width: 700px;">

PE voelt voor mij als een natuurlijkere aanpak, omdat je de basis hebt staan waar je dingen aan toevoegt als deze mogelijk zijn. Bij GD zou je voor echt robuuste toegankelijkheid eindeloos veel na moeten denken over wat er kan mis gaan, in plaats van toevoegen als iets supported is. 

Voor snelle prototyping en weinig tijd is GD een handigere aanpak, vind ik. Ook als je bijvoorbeeld niet de mogelijkheid hebt, om alles opnieuw op te gaan bouwen. 

----
### Bronnen
>
- https://www.mavenecommerce.com/2017/10/31/progressive-enhancement-vs-graceful-degradation/
- https://www.bestofinternet.blog/why-is-progressive-enhancement-important/
- https://www.w3.org/wiki/Graceful_degradation_versus_progressive_enhancement#:~:text=Progressive%20enhancement%20is%20a%20more,but%20requires%20less%20initial%20work.
- https://www.sitepoint.com/progressive-enhancement-graceful-degradation-choice/
- https://christianheilmann.com/tag/progressive-enhancement/