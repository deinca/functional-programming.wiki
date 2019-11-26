Nadat het gelukt is om de data op te halen met de SparQl query, ben ik gestart om de data te verschonen. Hieronder leg ik uit hoe ik dit heb gedaan.

Allereerst ben ik gaan kijken hoe ik alleen de lengte-waardes kan ophalen van de 300+ objecten die ik als rauwe data binnen krijg. Dit doe ik door eerst een functie aan te maken waar ik de data query kan ophalen van de query.js file.

```js
import {url, query, getData} from './query.js';


```

Na veel uitproberen is het mij gelukt om deze functie te maken:
```js
    let dataArray = results.map(result => result.lengte.value);
    //console.log(dataArray)
``` 
Dit was mij gelukt door naar de video tutorial te kijken van [The code train](https://www.youtube.com/watch?v=H4awPsyugS0&t=770s) :
