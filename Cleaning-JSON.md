# File location
De files die ik bij deze opdracht heb aangemaakt zijn te vinden in de map "CleanJson". Hier heb ik alles ingezet omdat het dan niet in de weg komt te staan van de hoofdopdracht waar ik later mee ga werken.

# Filtering JSON file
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

# Cleaning JSON file
Nadat ik wat dingen heb geoefent met het filteren ben ik gaan kijken naar het opschonen van de data. Hiervoor heb ik de kolom hobbies gepakt, omdat er hier wat data in zit die niet goed is. Zo moeten er namelijk hoofdletters uit worden gehaald en arrays worden gesplitst.

## toLowerCase()
Om te beginnen heb ik alle data omgezet naar lowercase, omdat er zo makkelijker mee te werken is. Dit heb ik gedaan met de volgende code: 
```javascript
element.toLowerCase()
```

## replace()
Vervolgens wou ik alle punten vervangen met komma's. Dit is handig om te doen omdat er op de ene plek hobbies gescheiden stonden met punten, en op de andere plek met komma's. Als ik overal een komma van maak is het later makkelijker om de array te splitten. Ik heb gebruik gemaakt van wat regex om dit te kunnen doen. Code die ik heb toegevoegd:
```javascript
element.toLowerCase().replace(/\./gi, ',')
```

## split()
Vervolgens ben ik de array gaan splitten. Hierdoor houd ik alleen maar aparte arrays over met hobbies erin. Dit moet ik nu alleen nog maar bij elkaar toevoegen, zodat het 1 array word met alle hobbies daarin. Code die ik heb toegevoegd voor het splitten:
```javascript
element.toLowerCase().replace(/\./gi, ',').split(',')
```

# What do I have
Met alle code die ik heb gebruikt krijg ik nu meerdere arrays terug met hobbies van personen.    
Dit is de code die ik tot nu toe heb:
```javascript
const data = require('./dataviz.json');     //Imports json file
let column = "hobbies";        //put in column name from json file

let allAnswers = getAnswers(data, column); //calls function with datasheet and column variable

function getAnswers(answer, question) { //function that returns an array of answers of requested question
    return data.map(answer => answer[question])     //returns array via map
}

let allHobbies = getHobbies(allAnswers);    //calls function that puts all hobbies into one array

function getHobbies(answers) {
    return answers.forEach(element => {
        let arr = element.toLowerCase().replace(/\./gi, ',').split(',');
        
        console.log(arr)
    })
}
```
Wat deze code logt in de console:
```javascript
[ 'gamen', ' sporten', ' feesten', 'fotografie', 'plantenzorg' ]
[ 'voetbal', ' sporten', ' gamen', ' ' ]
[ 'paardrijden', ' tekenen', ' gamen', ' plannen' ]
[ 'sporten', ' tekenen', ' zuipen', ' vormgeven' ]
[ 'video editen', ' gamen', ' airsoften' ]
[ 'talen leren ', ' ' ]
[ 'honkbal', " auto's", ' ' ]
[ 'gamen' ]
[ 'muziek samenstellen' ]
[ 'mountain bike', ' hardlopen', ' zwemmen' ]
[ 'programmeren', ' fifa', ' bier drinken' ]
[ 'gamen', ' voetballen' ]
[ 'gamen', 'muziek maken', 'lezen', 'schilderen' ]
[ 'tekenen', ' series/ films kijken' ]
[ 'programmeren', 'wielrennen', 'ontwerpen', 'crypto traden' ]
[ 'voetballen', ' tekenen', '' ]
[ 'youtube', ' twitch', ' video editten', ' bullet journalen', '' ]
[ 'data vis' ]
[ 'films', ' gamen', ' kickboksen' ]
[ 'schrijven', ' zingen', ' gamen' ]
[ 'tekenen', ' koken', ' gamen', ' longboarden' ]
[ 'turnen', ' dansen' ]
[ '' ]
[ 'gamen', 'lezen', 'wandelen' ]
[ 'lezen', ' netflix', ' hertog jan drinken' ]
[ 'kitesurfen', ' windsurfen', ' basketbal', ' borrellen', ' gamen' ]
[
  'netflix kijken',
  ' tennissen',
  ' varen',
  ' fotografie',
  ' suppen',
  ' lekker eten',
  ' op vakantie gaan',
  ' koken',
  ''
]
[ 'muziek luisteren' ]
[
  'verven',
  ' schrijven',
  ' lezen',
  ' gamen',
  ' gewichtheffen',
  ' vechtsport'
]
enzovoorts
```

# And what now
Nu moet ik nog een aantal dingen voor elkaar krijgen. Ik heb deze onderwerpen voor mezelf (en het proces) hieronder op een rijtje gezet:
* return de data naar variabele allHobbies
* stop alle aparte hobbies in 1 array
* haal spaties weg voor en na verschillende hobbies