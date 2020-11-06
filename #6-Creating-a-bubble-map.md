# A map with D3 🗺️ 
Om een map te kunnen laten zien met D3 moet ik de JSON van Nederland meegeven in een functie, en appenden met een path zodat hij te zien is in de svg. Dit heb ik gedaan door de volgende D3 code te schrijven:
```javascript
d3.json("https://gist.githubusercontent.com/larsbouwens/1afef9beb0c3df0e4b24/raw/5ed7eb4517eee5737a4cb4551558e769ed8da41a/nl.json", function (data) {

    // Draw the map
    mapSVG.select("g")
        .selectAll("path")
        .data(data.features)
        .enter().append("path")
        .attr("d", mapPath)
})
```

## Plotting bubbles
Vervolgens ben ik op deze map bubbels gaan zetten. Elke bubbel op de map is een punt waar een parkeergarage staat, en de grootte van de bubbel wil ik gaan bepalen met de capacity van de garage. Om bubbels op de map te plaatsen roep ik een functie aan wanneer alle schone data beschikbaar is. Wanneer de functie wordt aangeroepen wordt er voor ieder object een bubbel gemaakt die vervolgens op de map wordt gezet.
```javascript
function mapThings(object) { //gets called when data is ready
    mapSVG.selectAll('circle')
        .data(object)
        .enter().append('circle')
        .attr('cx', d => {
            return mapProjection(d.location)[0];
        }) //adds location from data object
        .attr("cy", d => {
            return mapProjection(d.location)[1];
        })
        .attr("r", d => {
            return calculateRadius(d.capacity);
        }) //calls function to calculate radius
}
```

Om de juiste radius te bepalen van een cirkel roep ik een andere functie aan. Als ik direct de capacity invoer worden de bubbels namelijk veel te groot, en gaan er heel veel over elkaar staan. Deze functie wordt aangeroepen door *calculateRaduis(d.capacity)* in de code hierboven, en geeft als parameter dus iedere keer de capacity mee. Dit wordt in onderstaande functie verwerkt.
```javascript
function calculateRadius(capacity) { //function that calculates the radius of a bubble on the bubble map
    let radius;
    if (capacity > 1000) {
        radius = 10;
    } else if (capacity < 1000 && capacity > 700) {
        radius = 8;
    } else if (capacity < 700 && capacity > 500) {
        radius = 6;
    } else {
        radius = 4;
    }
    return (radius);
}
```

Door dit te doen heb ik nu een map, met daarop bubbels op de locaties van parkeergarages. De map is tot nu toe nog statisch en er zit dus nog niks in qua interactie. Ook wordt er in de code niet vaak .attr aangeroepen. Dit komt omdat ik alle styling doe in mijn CSS bestand, om zo de code wat cleaner te houden.