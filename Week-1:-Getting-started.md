# Research
Als eerst ben ik begonnen met wat onderzoek doen. Van de Volkskrant heb ik een aantal datasets gekregen waar ik mee kan werken, die te maken hebben met allemaal verschillende soorten parkeerdata. De datasets zijn hier te vinden: https://opendata.rdw.nl/browse?category=Parkeren&provenance=official&page=1.

## Interesting things
In de datasets heb ik een aantal interessante onderwerpen gevonden. Er is veel locatie data beschikbaar, deze zitten in verschillende datasets en is misschien leuk om samen te voegen. Er zijn locaties van bijvoorbeeld P&R terreinen en parkeergarages beschikbaar, met daarbij het aantal plekken.    
  
Interessante datasets:
* GEO PenR
* GEO Parkeer Garages
* GEO Carpool
* Open Data Parkeren: SPECIFICATIES PARKEERGEBIED (capacity is interessant)
* Open Data Parkeren: GEBRUIKSDOEL (interessante Usage ID's)
* Open Data Parkeren: PARKING TOEGANG (openingstijden parkeergelegenheden)
* Open Data Parkeren: SPECIFICATIES PARKEERGEBIED (max vehicle height)

# Github and code start
Aan het begin van dit project heb ik mijn github repo gelinkt aan mijn eigen laptop, zodat ik bestanden kan editen en gebruik kan maken van git. Daarna heb ik NPM geïnstalleerd in die map zodat ik packages kan installeren en gebruiken. Vervolgens ben ik verder gegaan met onderzoek naar de API van de datasets

## Cleaning JSON file
Uit de dataset van datavisualisatie ben ik een aantal dingen gaan filteren. Zo het ik verschillende objecten kunnen filteren die bijvoorbeeld geen rijbewijs hebben. Om dit te doen moest ik eerst het JSON bestand importen naar mijn js bestand. Daarna kon ik door middel van parsen de dataset filteren. Onderstaande code is een voorbeeld hiervan:
```javascript
const schoenen = JSON.parse(json).filter(function (entry) {     //filters people with 4 pairs of shoes and no drivers licence
    if (entry.hoeveelPaarSchoenen.startsWith('4') && entry.rijbewijs.endsWith('ee')) {
        return entry;
    }})    
  
console.log('er hebben ' + rijbewijs.length + ' mensen geen rijbewijs');    //puts results in the console
console.log('en ' + schoenen.length + ' van die mensen hebben 4 schoenen'); //puts results in the console
//er hebben 36 mensen geen rijbewijs
//en 2 van die mensen hebben 4 schoenen
```

## Getting the data
Om de juiste data te krijgen moet ik gebruik maken van een API. Deze documentatie gebruikt jQuery, dus dat ben ik eerst gaan installeren via een NPM package. Doordat er jQuery wordt gebruikt is het niet makkelijk om ook node.js te gebruiken, daarom heb ik besloten om geen node te gebruiken. Om de data goed te koppelen had ik best wat tijd nodig, omdat jQuery aan het begin heel wat errors gaf. Dit heb ik opgelost en nu word alle data uit de dataset in de console getoond.
