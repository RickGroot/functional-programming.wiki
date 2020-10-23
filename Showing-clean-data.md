# Setting up a small server
Om mijn code online te laten zien heb ik besloten om een lokale server te starten. Dit is voor mij de makkelijkste manier omdat ik zo nog steeds met node kan werken voor dit kleine cleaning project. Om de data te laten zien ben ik aan de slag gegaan met een framework, express. Ik heb hiervoor gekozen omdat ik hier al een beetje ervaring mee heb, en ik er dus sneller mee werk voor nu.
## Setting it up
Om alles te laten werken moet ik een aantal modules installeren. Dit doe ik via npm in de console. Express en EJS zijn nodig voor deze feature.
```
$ npm install express
$ npm install ejs
```
Vervolgens moet ik alle modiles requiren, en daarbij ook een localhost port opzetten. Dit heb ik gedaan door de volgende code toe te voegen aan mijn clean.js bestand.
```javascript
const express = require('express');         //use express to render stuff
const app = express();
const port = 8080;                          //set up a localhost port

//at end of code
app.listen(port, () => console.log(`Example app listening on port ${port}!`));  //puts rendered data at localhost:8080/clean
```

## Rendering the data
Om iets te kunnen laten zien in de browser heb ik een bestand nodig wat ik kan renderen. Hiervoor gebruik ik een EJS bestand. In een ejs bestand kan ik javascript gebruiken om meerdere componenten te laden, of in mijn geval kan ik alle hobbies uit mijn opgeschoonde array renderen. Dit is de code uit mijn EJS bestand:
```ejs
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Clean json data</title>
    <script src="../node_modules/jquery/dist/jquery.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.5.1/jquery.min.js"></script>
    <script src="clean.js"></script>
</head>
<body>
    <% for (var index = 0; index < data.length; index++) { %>
        <p><%= data[index] %></p>
      <% } %>
</body>
</html>
```
Vervolgens hoef ik alleen dit bestand alleen nog maar aan te roepen via mijn javascript bestand. Ook moet ik daar de juiste data aan meegeven, omdat het anders niet in het bestand kan worden gebruikt en error messages gaat geven. Hiermee render ik de pagina:
```javascript
app
    .set('view engine', 'ejs')              //initialize ejs
    .use('/', clean);                       //call function clean() when on localhost

function clean(req, res, next) {    
    res.render('clean.ejs', {data: allHobbies});    //renders clean.ejs, with the data from allHobbies array
}
```
