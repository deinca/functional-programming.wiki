# Aantekeningen

# Tutorials

High order function -> Voorbeeld Multiplier 

```
// test multiplicator funtie 
function multiplicator(factor){
    return function(x){
        return x * factor;
    }
}
// Ik maak variabelen met een factor hieronder waar
let vermenigvuldigdoortwee = multiplicator(2);
let vermenigvuldigdoordrie = multiplicator(3);

// dit zijn commendos die gebruikt kunnen worden om te testen of de multiplicators werken.
vermenigvuldigdoortwee(2);
vermenigvuldigdoordrie(3);

**ARROW FUNCTIONS**
Voorbeeld:
function(x){
        return x * factor;
    }

Dit kan gebruikt worden als de functie meer dan twee parameters nodig heeft.
(x,y) => {
    return x * factor
    return y * factor 
}

**One line code**

Dit kan gebruikt worden als de functie meer dan één parameter nodig heeft.
x => {
    return x * factor 
}

Als je één parameter hebt en ook een rij code dan hoef je ook niet de {} te gebruiken
x => return x * factor 

**HIGHER ORDER FUNCTION & ARROW FUNCTION**

function multiplicator(factor){
    return x => return x * factor
}

```

# Gast colleges

## PERSOON 1

Voorbeelden
- QR Code -> een gebouw laten zien

## Data design
- Explorty data analisys
 - conducted an inventory to undertstand the dimensions and structure of data.
 - 
User research
- Understand context where when why who
- geoguessr
- '' problems they are trying to slolve
- '' thei daily atas and goals 

What data has been collected ?
Waht is interresting about the data ?
For whom vou 

## Data sketching
-
-
-
## Experience design 

## Interaction Design 

- Use interaction design to provide transparacy into the data so that you can build trust with you users
- Try not to requiere 

## design state & testing
-
-
- test with users early and often to get deedback and uncover new isignt 

crate step by step us cases to outline their proces

Tools
* Monjofi 
* Anker

## PERSOON 1 • Fotograaf Bert Spaan
Project -> Waar ben ik? on github

**Patronen**

Door onderzoek te doen naar databases kom je op gekke leuke en verschiellende patronen vinden.
Hierdoor kom je iets te weten waar je meestal niet bij stil staat zoals:
Gebouwen -> Wat is een gebouw ? -> een gebouw is pas een gebouw als die een deur heeft.

NYC Space/time poject 
-> historische kaart van New york
-> the chaging new york 
-> Geoff boeing: comparing us state with compas

Heel veel foto's -> public domain 
data.amsterdam.nl 

aanrader
glitch voor prototypes om ze live te kunne draaien.
Observable.com/@awoodruff