# Vinimini - Interactive Website
## Analyse
Tijdens het analyseren ben ik gaan kijken welk backlog-item of userstory ik ging kiezen en wat haalbaar is op het moment. <br>
**User Story:** Als ouder wil ik in een dagboek aantekeningen kunnen maken zodat ik niet vergeet wat er is gebeurd.

## Ontwerpen
Ik ben eerst begonnen met schetsen, ik heb ook een wireflow geschetst, **check** hieronder: <br> <br>
<img src="https://user-images.githubusercontent.com/112857932/213443153-4777b1c9-32a7-4ff8-8e44-c47704f827fb.jpg" width="70%">

## Bouwen
Nou het bouwen van deze interactie was niet heel moeilijk zoals ik dacht, ik heb wel wat hints gekregen van mijn medestudent "Tolga" omdat ik niet veel kennis in Js heb en dat was belangrijk om deze interactie te kunnen bouwen. <br>

JavaScript code die ik gebruikte: <br>

```js
const input1 = document.querySelector('.input1');
const inputOn = document.querySelector('.inputOn');
input1.addEventListener("click", inputClick);

// selecteer p element
const paragraph = document.querySelector('.test');

function inputClick(){
    input1.classList.toggle('inputOn');
    paragraph.classList.toggle('test');
}
```

## Integreren
Ik moet nog wat aanpassingen doen, eigenlijk nog wat extra text/vragen toevoegen dat ga ik de aankomende dagen/week aan werken maar voor nu mijn Website in online te vinden op mijn **Github** page.

## "Users" Test
### Anouk
Anouk: "Misschien is het mooier als ik een tijd kan laten zien na het beschrijven onderin ofzo om te weten wanneer en hoe laat je die formulier hebt ingevuld!"

### Maaike
Maaike:"Het is beter als ik op agenda klik en gelijk wordt gebracht naar het logboek waar ik kan beschrijven hoe het ging."

### Marco
Marco:"Het is niet duidelijk dat er een logboek onder de agenda is. Voeg misschien een navigatie toe waar je kan zien dat er meer opties zijn. Je kunt ook de agenda en logboek op aparte pagina’s zetten in plaats van agenda/logboek."
