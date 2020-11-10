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

# Some interactivity 🎮 
Vervolgens ben ik wat interacties gaan toevoegen aan mijn map. Ik ga hierbij hovers toevoegen, scrollen om te zoomen, en een slider die de kleuren van de bubbels aan passen. Als eerst ben ik begonnen met de hovers toevoegen, omdat dit mij een moeilijk onderwerp lijkt. 

## Hovers on bubbles
Ik heb een map met daarop bubbels, en die wil ik interactief maken door middel van een simpele hover. Wanneer ik over een bubbel heen hover wil ik dat de naam van de parkeergarage naar voren komt. Later kan ik daar misschien nog meer informatie aan toevoegen. Om dit voor elkaar te krijgen moet ik gebuik maken van het .on attribuut, en deze toevoegen aan mijn code op de blek waar de bubbels worden gemaakt.
```javascript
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
        .on("mouseover", mouseOver)     //calls function when hovering
        .on("mouseout", mouseOut)       //calls function when not hovering
```
Door deze code wordt de functie mouseOver() uitgevoerd wanneer je pointer over een bubbel heen gaat. Als je vervolgens weer van de bubbel afgaat wordt de functie mouseOut() uitgevoerd, want anders blijft alles staan in de hover state. Dit moet je handmatig weer terugzetten. Hieronder staat de code die ik heb gebruikt voor mijn functies:
```javascript
function mouseOver(event, d) { //add interactivity

    d3.select(this).transition() //set transition for circle
        .duration('50')
        .attr('opacity', .6);

    tooltip.transition() //set transition for tooltip
        .duration('50')
        .style('opacity', 1)

    tooltip.html(d.areaDesc); //text of the tooltip

    tooltip.style('left', (event.pageX) + 'px') //position of the tooltip
        .style('top', (event.pageY + 10) + 'px')
        .attr('class', 'focus');
}

function mouseOut() { //sets hover back when not hovering

    d3.select(this).transition() //put circle back when not hovering
        .duration('50')
        .attr('opacity', '1');

    tooltip.transition() //hides tooltips
        .duration('50')
        .style("opacity", 0);
}
```
In deze code is nog wat ruimte voor verbetering. Ik heb namelijk nu veel dingen aangepast door middel van CSS in mijn javascript code. Dit kan ik aanpassen door classes aan te passen, in plaatst van de CSS in mijn code te zetten. Ik heb het voor nu op deze manier gedaan zodat ik zeker weet dat het werkt, en ga dit later nog proberen aan te passen.
De tooltip die hierboven wordt aangeroepen heb ik eerder in mijn code gedefinieerd, en het is een divdie ik aanstuur door middel van d3. Deze div staat niet in mijn svg, maar wordt wel aangeroepen vanuit de hover. Vervolgens wordt de div dan op de juiste plek gezet zodat het dichtbij je muis is. Hier is de code die ik heb geschreven voor mijn tooltip:
```javascript
let tooltip = d3.select('body')
    .append('div')
    .attr('class', 'unfocus')
```
Bij de tooltip zelf ben ik al wel even gaan experimenteren met classes toevoegen, maar hier ga ik later nog wat verder naar kijken.

## Zooming
Ook wil ik dat er kan worden ingezoomd op mijn map. Hiervoor heeft d3 al een heel makkelijke functie die ik snel kan toepassen op mijn code. Hierdoor hoef ik zelf minder complexe code te schrijven. De zoom functie roep ik aan wanneer mijn map wordt ingeladen en ziet er zo uit:
```javascript
mapSVG.call(d3.zoom()
        .scaleExtent([1, 4])    //maximum zooming levels
        .translateExtent([      //maximum panning levels
            [-200, -200],
            [1000, 800]
        ])
        .on('zoom', onZoom));   //calls function onZoom
```
Door deze code wordt de functie onZoom aangeroepen. Deze bevat een klein beetje code waardoor het zoomen mogelijk is. D3 doet dit door middel van een transform, en veranderd dus constant de CSS van de map waardoor zoomen en pannen mogelijk wordt gemaakt. 
```javascript
function onZoom(event, d) {
    mapSVG.attr('transform', event.transform);
}
```