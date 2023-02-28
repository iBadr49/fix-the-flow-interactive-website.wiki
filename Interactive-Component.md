## Analyse
Tijdens het analyseren ben ik gaan kijken welk backlog-item of userstory ik ging kiezen en wat haalbaar is op het moment. <br>
**User Story:** Als ouder wil ik in een dagboek aantekeningen kunnen maken zodat ik niet vergeet wat er is gebeurd.

## Ontwerpen
Voor het ontwerpen heb ik mijn Breakdown & Wireflow schetsen aangehouden.
- **Breakdown Schets**
<img src="https://user-images.githubusercontent.com/112857932/221440356-3158ae68-e9d6-4a9f-856c-de8c1e1917e5.jpg" width="60%">

- **Wireflow Schets**
<img src="https://user-images.githubusercontent.com/112857932/221438748-94e18376-2684-4b27-92b1-18124a634274.jpg" width="60%">

## Bouwen
Het bouwen van deze interactie was niet heel moeilijk zoals ik dacht, ik heb wel wat hints gekregen van mijn medestudent "Tolga" omdat ik niet veel kennis in Js heb en dat was belangrijk om deze interactie te kunnen bouwen. <br>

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
Ik moet nog wat aanpassingen doen, eigenlijk nog wat extra text/vragen toevoegen dat ga ik de aankomende dagen/week aan ga werken maar voor nu mijn Website in online te vinden op mijn **Github** page. <br>

## "Users" Test
- **Anouk** <br>
Anouk: "Misschien is het mooier als ik een tijd kan laten zien na het beschrijven onderin ofzo om te weten wanneer en hoe laat je die formulier hebt ingevuld!"

- **Maaike** <br>
Maaike:"Het is beter als ik op agenda klik en gelijk wordt gebracht naar het logboek waar ik kan beschrijven hoe het ging."

- **Marco** <br>
Marco:"Het is niet duidelijk dat er een logboek onder de agenda is. Voeg misschien een navigatie toe waar je kan zien dat er meer opties zijn. Je kunt ook de agenda en logboek op aparte pagina’s zetten in plaats van agenda/logboek."
- **Justus**  <br>
Zie hieronder feedback die ik van Justus heb gekregen.
<img width="738" alt="image" src="https://user-images.githubusercontent.com/112857932/221863302-d81da717-0bc7-41da-b813-d24093cc87c0.png">
