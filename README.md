# Uitleg refactor v1 → v2 (Steen, papier, schaar)

Dit document legt uit wat er is veranderd tussen v1 en v2, en waarom. Gebruik
dit om de code in je eigen woorden te kunnen uitleggen.

## 1. querySelectorAll in plaats van 3 losse querySelector

**v1:**
```javascript
const steenBtn = document.querySelector("#steen");
const papierBtn = document.querySelector("#papier");
const schaarBtn = document.querySelector("#schaar");
```

**v2:**
```javascript
const choiceButtons = document.querySelectorAll(".choice-btn");
```

In v1 haal je elke knop apart op met zijn eigen `id`. In v2 hebben alle drie
de knoppen in de HTML dezelfde class (`choice-btn`) gekregen:

```html
<button class="choice-btn" id="steen">Steen</button>
<button class="choice-btn" id="papier">Papier</button>
<button class="choice-btn" id="schaar">Schaar</button>
```

Met `querySelectorAll` haal je ze in één keer op. Het resultaat is geen
losse variabele per knop, maar een lijst (een NodeList) met alle drie de
knoppen erin.

## 2. forEach om naar elke knop te "luisteren"

```javascript
choiceButtons.forEach(btn => {
  btn.addEventListener("click", (event) => speelRonde(event.target.id));
});
```

`forEach` is een lus (loop): hij voert dezelfde regel code uit voor elk
element in de lijst `choiceButtons`. Met 3 knoppen in de lijst wordt deze
regel dus 3 keer uitgevoerd, één keer per knop, in plaats van dat je 3 keer
`addEventListener` met de hand moet schrijven zoals in v1.

Wat er gebeurt bij een klik: het systeem geeft het event-object door, en
`event.target.id` is de `id` van de knop waarop geklikt is (bijvoorbeeld
`"steen"`). Die waarde wordt doorgegeven aan de functie `speelRonde()`.

Dit is de "1 click event handler voor alle knoppen" die in de opdracht
gevraagd wordt.

## 3. Functies om dubbele code te voorkomen

In v1 stond in elke van de 3 event handlers (steen, papier, schaar) precies
dezelfde code voor het bepalen van de computerkeuze en het bepalen van de
winnaar — drie keer gekopieerd. In v2 staat die logica nog maar één keer,
in losse functies:

### `getComputerChoice()`
```javascript
function getComputerChoice() {
  const randomNumber = Math.floor(Math.random() * 3) + 1;
  switch (randomNumber) {
    case 1: return "steen";
    case 2: return "schaar";
    case 3: return "papier";
  }
}
```
Genereert een willekeurig getal (1, 2 of 3) en geeft de bijbehorende keuze
terug. Wordt nu maar op één plek in de code gedefinieerd, en overal
aangeroepen waar een computerkeuze nodig is.

### `determineWinner(human, computer)`
```javascript
function determineWinner(human, computer) {
  if (human === computer) return "draw";

  switch (human) {
    case "steen":
      return computer === "schaar" ? "win" : "lose";
    case "papier":
      return computer === "steen" ? "win" : "lose";
    case "schaar":
      return computer === "papier" ? "win" : "lose";
  }
}
```
Vergelijkt de keuze van de speler met die van de computer en geeft het
resultaat terug als tekst: `"win"`, `"lose"` of `"draw"`.

### `speelRonde(keuzeId)`
```javascript
function speelRonde(keuzeId) {
  humanChoice = keuzeId;
  humanOutput.innerHTML = humanChoice;

  computerChoice = getComputerChoice();
  computerOutput.innerHTML = computerChoice;

  const uitslag = determineWinner(humanChoice, computerChoice);
  switch (uitslag) {
    case "win":
      resultOutput.innerHTML = "Jij wint!";
      break;
    case "lose":
      resultOutput.innerHTML = "Computer wint!";
      break;
    case "draw":
      resultOutput.innerHTML = "Gelijkspel!";
      break;
  }
}
```
Dit is de hoofdfunctie die alles samenbrengt: ze wordt aangeroepen vanuit de
click handler (stap 2), gebruikt de twee functies hierboven, en zet de
uitkomst in de HTML. Dit is precies de functie die de opdracht vraagt om te
maken en te gebruiken in plaats van de drie keer gekopieerde code uit v1.

## 4. switch in plaats van losse if-statements

**v1:**
```javascript
if (randomNumber === 1) { computerChoice = 'steen'; }
if (randomNumber === 2) { computerChoice = 'schaar'; }
if (randomNumber === 3) { computerChoice = 'papier'; }
```

**v2:**
```javascript
switch (randomNumber) {
  case 1: return "steen";
  case 2: return "schaar";
  case 3: return "papier";
}
```

Dezelfde logica, maar `switch` is overzichtelijker als je één waarde
(`randomNumber`) met meerdere mogelijke uitkomsten vergelijkt. `switch`
kijkt naar de waarde tussen de haakjes en springt naar de `case` die
overeenkomt.

## 5. De ternary operator (`? :`) — optioneel om te gebruiken

```javascript
return computer === "schaar" ? "win" : "lose";
```

Dit is een korte manier om een if/else in één regel te schrijven. Het
betekent: "als `computer === "schaar"` waar is, geef `"win"` terug, anders
geef `"lose"` terug." Dit is exact hetzelfde als:

```javascript
if (computer === "schaar") {
  return "win";
} else {
  return "lose";
}
```
