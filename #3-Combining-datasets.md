# Multiple arrays
Omdat ik meerdere datasets ga gebruiken moet ik verschillende datasets met elkaar vergelijken, en aanvullen. Door dit te doen kan ik bijvoorbeeld een locatie toevoegen bij een object zonder locatie. Daarvoor moet ik eerst de area ID's met elkaar vergelijken, zodat alleen de objecten met hetzelfde ID bij elkaar worden gezet. Hierbij heb ik verschillende dingen geprobeerd, die staan hieronder beschreven:
```javascript
result1.forEach(itemArr1 => {
        if (itemArr1.areaid === result2.forEach(thing => {return thing.areaid})) {
            console.log('test 1 works')
        }
    })
//did't work
```
```javascript
result1.forEach(itemArr1 => {
        for (i = 0; i > result2.length; i++) {
            if (itemArr1.areaid === result2[i].areaid) {
                console.log('test 2 works')
            }
            console.log(result2[i].areaid)
        }
    })
//didn't work
```
```javascript
result1.forEach(itemArr1 => {

console.log(itemArr1.areaid);

        result2.forEach(itemArr2 => {
            if (itemArr1.areaid === itemArr2.areaid) {
                console.log('^^^ this one, ' + itemArr1.areaid + ' is double ^^^')
            }
        })
    })
//worked!
```
Met de laatste code kon ik de dubbele area ID's eruit halen. De volgende stap is om de juiste data in een object te zetten, in plaats van alleen iets te loggen.