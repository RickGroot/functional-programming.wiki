# Debrief 🖊️ 
De Volkskrant is een nieuwskrant die iedere dag de nieuwste dingen communiceert aan de lezers. Ze proberen niemand over te halen met hun data, maar hun doel is alleen het informeren van mensen, gebaseerd op feiten. 
De Volkskrant wil dat ik met behulp van RDW datasets een datavisualisatie in elkaar ga zetten, dat gaat over verkeer in Nederland. Aan mij de taak om een interessant onderwerp te vinden en er een boeiend verhaal bij ga vertellen, met de juiste data uit verschillende datasets.

# Table of contents 📔 
* [Home Page](https://github.com/Rickert41/functional-programming/wiki) 🏠 
* [#1 Cleaning JSON](https://github.com/Rickert41/functional-programming/wiki/%231-Cleaning-JSON) 📚 
* [#2 Getting API Data](https://github.com/Rickert41/functional-programming/wiki/%232-Getting-API-Data) 📥 
* [#3 Combining datasets](https://github.com/Rickert41/functional-programming/wiki/%233-Combining-datasets) 📎 
* [#4 Functional programming](https://github.com/Rickert41/functional-programming/wiki/%234-Functional-Programming) 📊 
* [#5 Starting with D3 🛠️](https://github.com/Rickert41/functional-programming/wiki/%235-Starting-with-D3)
* [#6 Creating a bubble map 🗺️ ](https://github.com/Rickert41/functional-programming/wiki/%236-Creating-a-bubble-map)
* [#XXX Sources](https://github.com/Rickert41/functional-programming/wiki/%23XXX-Sources) 📘 

# Research topic 🔍 
Are parking garages in The Netherlands high enough for people on vacation.

## Sub-topics
In which area's are more low parking garages?
Are there many parking garages outside cities?

# Required variables 🔖 
* ID van parkeergarage
* Locatie van parkeergarage
* Aantal plaatsen en andere garage informatie, voor een betere visualisatie
* Hoogte van parkeergarage

Alle data komt van RDW datasets. Voor de locatie van parkeergarages gebruik ik [GEO Parkeer Garages](https://opendata.rdw.nl/Parkeren/GEO-Parkeer-Garages/t5pc-eb34), en voor aantal plaatsen en hoogte van een parkeergarage gebruik ik [Open Data Parkeren: SPECIFICATIES PARKEERGEBIED](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-SPECIFICATIES-PARKEERGEBIED/b3us-f26s).

## Empty variables ⚪ 
Wanneer ik lege variabelen tegenkom ga ik deze voor het grootste gedeelte overslaan. Dit ga ik vooral doen als er bij een area ID iets ontbreekt, omdat je dan niet veel meer hebt aan de overgebleven data. Bij de maximumheight velden neem ik natuurlijk wel de velden met '0' mee, omdat deze niet te missen zijn, een parkeergarage zou natuurlijk geen maximum hoogte kunnen hebben.

## Expectations 💭 
Ik denk dat zo goed als alle parkeergarages hoog genoeg zijn voor auto's. Of dat ook het geval is voor vakantiegangers weet ik niet. Vaak hebben mensen dan een dakkoffer op de auto, of rijden grote stukken met een reisbus/camper. Ik ben bang dat deze voertuigen in veel parkeergarages niet zullen passen.

### Sub-topic expectations
Ik denk dat er in de oudere steden in Nederland meer lage parkeergarages zijn, omdat er vroeger minder rekening werd gehouden met hoge auto's. Ook denk ik dat er niet veel parkeergarages buiten steden zijn, omdat er daar meer ruimte is voor normale parkeerplaatsen en er minder behoefte naar is.

# Sketches ✏️ 
Dit is de sketch die ik ga proberen uit te werken.    
![](https://github.com/Rickert41/frontend-data/blob/main/utils/sketch4.jpeg)

Hier zijn nog wat andere schetsen             | Schets hierboven is gebaseerd op deze schetsen |  .
:-------------------------:|:-------------------------:|:-------------------------:
![](https://github.com/Rickert41/functional-programming/blob/main/utils/sketch2.jpeg)  |  ![](https://github.com/Rickert41/functional-programming/blob/main/utils/sketch3.jpeg)  |  ![](https://github.com/Rickert41/functional-programming/blob/main/utils/sketch1.jpeg)

# Feedback from Volkskrant 👔 
mijn concept van de interactieve map heb ik gepresenteerd aan Xander van de Volkskrant. Hierbij heb ik uitgelegd wat mijn concept is, en hoe ik dit van plan ben te visualiseren. Hierbij heb ik goede feedback gekregen. De belangrijkste feedback staat hieronder:
* Goede onderzoeksvraag, doordat hij zo specifiek is kun je makkelijk to the point komen en dingen visualiseren.
* Map ziet er leuk uit, alleen begin met iets anders.
* De map is wel een leuke visualisatie om op het eind te laten zien.