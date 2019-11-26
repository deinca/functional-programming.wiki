Om de SparQl code te gebruiken heb ik besloten om de code te gebruiken die ik heb gebruikt bij de 'front-end applications'. De onderstaande code is gemaakt door Laurens. 

```JS

// Databases
export const url ="https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-15/sparql"

//Note that the query is wrapped in es6 template strings to allow for easy copy pasting
export const query = `
#+ summary: Get photos through edm:object

PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

SELECT ?cho ?title ?typeLabel ?lengte ?datum ?afb ?bes WHERE {

  <https://hdl.handle.net/20.500.11840/termmaster1248> skos:narrower* ?type .
  ?type skos:prefLabel ?typeLabel .

  ?cho edm:object ?type .
  ?cho dc:title ?title .
  ?cho dct:extent ?lengte.
  ?cho dct:created ?datum.
  ?cho edm:isShownBy ?afb.
  ?cho dc:description ?bes.
  FILTER langMatches(lang(?title), "ned")
} LIMIT 10000

`
  //Test if the endpoint is up and print result to page 
  // (you can improve this script by making the next part of this function wait for a succesful result)

getData(url, query)

export async function getData(url, query) {
    
    let fetched = await fetch(url+ "?query=" + encodeURIComponent(query) + "&format=json")
    .then(res => res.json())
    .then(json => {
      const queryData =  json.results.bindings;
      let rawData = queryData.map(queryData => queryData);
      return rawData;
    });
   
return fetched;
    
};

```
Door deze code te gebruiken kan ik de rauwe data loggen in de console in mijn favoriete browser. Hoe Laurens dit heeft gedaan is voor mij een vraag en voor hem een weet maar het helpt mij om deze functie te exporteren en importeren. Hierdoor kan ik deze functie gebruiken in een andere js file om de rauwe data te verschonen.

[Bekijk hier hoe ik de data heb verschoont.](https://github.com/Loquino/functional-programming/wiki/Data-opschonen)

## Inzicht
Het was voor mij niet duidelijk hoe ik de data kon ophalen met de code van Laurens dus hiervoor heb ik samen met Kris gezeten en kwamen we met het idee om simpelweg de data in een JSON file te downloaden zodat ik verder kon gaan met het verschonen van de data.