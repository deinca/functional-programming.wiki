Nadat het mij gelukt was om de data te filteren kon ik verder met het opschonen van de data met javaScript en met [Regex](https://www.regextester.com/) code.

## Data opschonen
Samen met kris hebben gekeken naar wat het meest voorkomende tekens die moet worden opgeschoond:

**Op te letten bij sizes data opschonen**
1. Altijd komma’s naar punten
2. Altijd naar lowercase
3. Circa en ets eruit halen
4. Midden eruit halen
5. Object: eruit halen
6. Algemeen: eruit halen
7.  ; vervangen met lege string
8. [n.b.] [ni] etc eruit filteren
9. Alles na l+spatie = lengte < die hebben we nodig
10. Als iets start met een cijfer is dat cijfer de lengte (lxbxh) (regex voor cijfer schrijven)
11. Alle cm eruit halen
12. Alle unicode x vervangen met x en dan x eruit halen?
13. Alles wat diam heeft is cirkel < iets mee doen?
5,9 x 5,9 cm (2,3 x 2,3 in.) lijkt het meest-voorkomende format, kan ook nog zonder inches in haakjes erachter

Dit geïnventariseerd heb de onderstaande code kunnen opstellen:
```js

    let data = getData(url, query).then(results => {
      //console.log("This is in useData: ", results)
    
    let dataArray = results.map(result => result.lengte.value);
    //console.log(dataArray)
    

    //Van de data haal alle alleen de Afbeeldingen op
    let dataPicLink = results.map(result => result.afb.value);
    
    let x = dataArray;
    
    // Hieronder staat de verschoonde data van de json file
    let cleaning = 
    x.map(size => size 
                .replace(/x/g, '')
                .replace(/×/g, '')
                .replace(/Dm/g, '')
                .replace(/circa/g, '')
                .replace(/midden/g, '')
                .replace(/object/g, '')
                .replace(/algemeen/g, '')
                .replace(/,/g, '.')
                .replace(/NI/g,'')
                .replace('[]', '')
                .replace('()', '')
                .replace(';', '')
                .replace(/[a-z]/g, '')
                .replace(/[A-Z]/g, '')
                .replace(/['"\u0040\u0026\u2122\u00ae]/g, '')
                .replace(/[\r\n]+/g, ' ')
                .replace(' ', '')
                .slice(0,4)
                .trim()
                .replace( /( )\w(\w)\s/g, '')
                .replace(/^\./, "")
                .replace(/\s\d/g, '')
                
        );
    
```

## Concept 2.0

Aan de hand van de feedback van de opdrachtgever heb ik mijn concept aangepast. De interactieve board kan nu een match vinden bij het invoeren van zijn eigen lengte. Zo wordt er een object gevonden die net zo groot is als de de bezoeker of gebruiker die de lengte heeft ingevoerd.
![Concept tekening 1](https://github.com/Loquino/functional-programming/blob/master/Proces%20afbeeldingen/Foto-10.jpg)
![Concept tekening 1](https://github.com/Loquino/functional-programming/blob/master/Proces%20afbeeldingen/Foto-11.jpg)


## Data D3 Chart graphic
 