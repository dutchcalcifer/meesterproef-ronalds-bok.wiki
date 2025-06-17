### 🎬 Introductie

Voor de Meesterproef zijn Dante, Lorenzo, Annika en ikzelf geselecteerd om samen te werken aan de opdracht *Ronalds BOK*, ook wel bekend als **CMD Base**. Met dit project ontwikkelen we een kennisbank die draait om alles wat met CMD te maken heeft. De website is bedoeld voor studenten, docenten en mogelijk ook andere CMD-opleidingen.

We verzamelen en structureren informatie over termen, methodes en beroepstaken, zodat gebruikers snel en eenvoudig toegang hebben tot relevante en bruikbare CMD-kennis.

---

### 🎯 Opdracht

Ontwikkel een centrale kennisbank voor CMD, waarin de volgende informatie wordt ontsloten:
- CMD-termen  
- methodes  
- beroepstaken  

Belangrijke uitgangspunten zijn:
- De site is toegankelijk en bruikbaar voor studenten, docenten en mogelijk ook andere CMD-opleidingen.
- Een **Google-achtige zoekbalk** staat centraal in de interface.
- De ontwerpuitdaging luidt:  
  > "Door middel van conversatie de gebruiker helpen bij het vinden van zijn/haar beroepstaak of onderwerp."

---

## 📅 Week 1 - Project start

### 🔍 Voorbereiding

Op maandag zijn we gestart met het brainstormen over het project en uitvogelen wat nou echt belangrijk is tijdens het project. Zo hebben we ook onze leerdoelen naast elkaar neergezet om te kijken wat een beetje de rollen zouden zijn. Hieruit kwam het volgende:

- Dante: Backend
- Ik: Backend (en als nodig helpen bij frontend)
- Annika: frontend
- Lorenzo: frontend

Vervolgens hebben we (ook door mijn leerdoelen: lees meer op mijn weekly nerd website) een Trello board aangemaakt met als eerste lijstje een vragenlijst die we konden gaan stellen aan Ronald, voor als hij dinsdag zou langskomen. 

![Screenshot Trello](https://github.com/user-attachments/assets/0e111a04-e595-4d08-bdeb-4c00306443fc)

Na het gesprek op dinsdag met Ronald kregen we een veel beter beeld van wat het project precies moest worden. Ons idee om een zoekfunctie als centraal onderdeel van de site te maken viel goed in de smaak. Dat gaf ons energie om direct verder te denken. We gingen aan de slag met brainstormen over de inhoud en vorm van de site. Daaruit kwam uiteindelijk onze design challenge voort.

![Design Challenge](https://github.com/user-attachments/assets/3170ee69-8713-4747-a6ac-589719a3f595)

Hier de aantekeningen van de meeting:

**Meeting Ronald**  
_Dinsdag 13/05/25_  
—————————————————————————————

- Doelgroep specificeren  
- Wat wil deze persoon?  
  - Beroepstaken -> belangrijk voor wanneer je bij een bedrijf werkt ivm taakverdeling  
  - Beroepsproducten -> consumenten product. Komt voort uit beroepstaken  
  - Beroepstaken worden verdeeld door een team  

- Hoe zit het met de data indeling?  
  - Kunnen we bij een beroepsproduct een beroepstaak definiëren?  
  - Beroepstaken is een hele lange lijst: en zou toepasbaar kunnen zijn op elk product evt… omweg?  

- Geen lijst van dingen!  
- Het moet een soort gesprek worden met het systeem het moment dat de optie lijst te lang is. -> conversatie!!  
- Voorkomen dat de lange lijst van resultaten wordt gegeven…  
- “DIT IS WAT JE ZOCHT”  
- Overwhelming voorkomen  
- Probeer veel opties uit te werken  
- Cid heeft connecties bij directs -> eventueel droppen van cmd kaarten  
- Testen met studenten! -> media lounge  
- Geef de student een soort briefing/ scenario van wat ze moeten doen.. geef de opdracht en laat vervolgens hardop denken  
- Aan cid vragen of we in contact kunnen komen met de Directus data (makkelijk over gooien van data)  
- Omzetten van data dus  
- Excel -> json  

**Huisstijl**  
- Monopoly huisstijl??  
- Beetje kleuren van cmd misschien overnemen  
- Kleur categorieën  
- Vrij in  
- Des te simpeler des te krachtiger  

**Afspraak voor volgende week**  
- Eerst vakgebied -> dan beroepstaak  

### 🎨 Ontwerp

Met het eerste ontwerp bieden we zowel een zoekbalk als een vragenlijst aan, zodat elke gebruiker op een manier die bij hen past door de informatie kan navigeren.

![Figma Boards](https://github.com/user-attachments/assets/698fd6bd-b672-478e-bb4f-984cbd15e004)

Tijdens het ontwerpen merkte ik dat er toch wat miscommunicatie was over de flow van het project en hoe de logica van de schermen en achterkant in elkaar zou zitten. Daarom heb ik een eerste versie van een flowchart gemaakt om die logica te verduidelijken.

![Flowchart](https://github.com/user-attachments/assets/e2678404-0bb3-4d9e-85ad-dd54d60f322a)

### ⌨️ Code

Dante liet mij zien hoe een professionele mappenstructuur eruit zou komen te zien voor ons project. Hij legde uit hoe controllers werken en hoe ik dat moest koppelen aan de `routes.js`. Ook legde hij uit welke code waar moest staan: client- of server-side.  

Ik had ook alvast een eerste idee uitgewerkt voor de vragenlijst die gebaseerd is op antwoorden in de backend. Hier kwamen de volgende JSON uit (afbeelding door grote hoeveelheid data):

![JSON foto](https://github.com/user-attachments/assets/f51e890c-0f27-4a93-88c3-f34ce0557933)

Hier een voorbeeld van de JSON structuur:

```json
{
  "vragenstructuur": [
    {
      "id": "1",
      "vraag": "Wat voor soort kennis zoek je?",
      "opties": [
        {
          "label": "🧠 Ontwerpprincipe",
          "volgende": "2a",
          "filter": {
            "Soort": "Principe"
          }
        },
        {
          "label": "🧑‍💻 Beroepsvaardigheid",
          "volgende": "2b",
          "filter": {
            "Soort": "Beroepstaak"
          }
        },
        {
          "label": "🔧 Methode of aanpak",
          "volgende": "2c",
          "filter": {
            "Soort": "Methode"
          }
        }
      ]
    },
    {
      "id": "2a",
      "vraag": "Waar wil je dit principe op toepassen?",
      "opties": [
        {
          "label": "🖼 Visueel ontwerp",
          "filter": {
            "Toepassing_contains": "visueel",
            "Rel vakgebied": "Visual Design"
          }
        },
        {
          "label": "🤖 Mens-systeem interactie",
          "filter": {
            "Toepassing_or_Strekking_contains": "interactie",
            "Rel vakgebied": "Interaction Design"
          }
        }
      ]
    },
    {
      "id": "2b",
      "vraag": "In welke ontwerpcontext wil je deze beroepsvaardigheid gebruiken?",
      "opties": [
        {
          "label": "📱 Schermontwerp",
          "filter": {
            "Naam_or_Rel beroepstaak": "Schermontwerp"
          }
        },
        {
          "label": "🔁 Interactieontwerp",
          "filter": {
            "Naam_or_Rel beroepstaak": "Interactieontwerp"
          }
        }
      ]
    },
    {
      "id": "2c",
      "vraag": "Wat wil je met deze methode doen?",
      "opties": [
        {
          "label": "🌸 Divergeren (ideeën genereren)",
          "filter": {
            "Strekking_contains": "divergeren"
          }
        },
        {
          "label": "🧠 Convergeren (ideeën structureren)",
          "filter": {
            "Strekking_contains": "convergeren"
          }
        }
      ]
    }
  ]
}
```

### 🚀 Testen

In de loop van de week hadden Annika en Lorenzo allebei een apart statisch prototype gemaakt, waarvan we er 1 gingen gebruiken om mee te testen. Hiervan heb ik helaas geen fotos meer. Wel heb ik de interview vragen en wat uitkomsten daarvan nog. 

interviewvragen en wat uitkomsten (niet alles uitgetypt, meer voor duidelijke vervolgstappen):

**Hoe wil je je geschiedenis zien?**

Makkelijk terugklikbaar menu aan de zijkant, die je terug kan trekken naar elke vraag. 

**Wil je de optie om altijd alle resultaten te bekijken ook als het er veel zijn?**

Ja, dit kan per situatie anders zijn. Niet teveel resultaten op het einde maar wel de mogelijkheid hebben om gerelateerde cards te zien zodat je kan uitkiezen welke methode voor jou misschien het beste is. Niet een directe opdracht: GEBRUIK DIT. Aka goed gefilterd.

**Wil je je antwoorden bewerken of begin je liever opnieuw?**

Makkelijk terugklikbaar menu aan de zijkant, die je terug kan trekken naar elke vraag en opnieuw kan invullen. 

**Op welke manier groepeer je concepten van CMD?**

Visual, Tech, Interaction -> denk aan de keuze semester opties! Globale manier van categorieën binnen de cmd studie onafhankelijk van de vakken.

**Hoeveel mogelijke antwoorden is te veel?**

 Ja, dit kan per situatie anders zijn. Niet teveel resultaten op het einde maar wel de mogelijkheid hebben om gerelateerde cards te zien zodat je kan uitkiezen welke methode voor jou misschien het beste is. Niet een directe opdracht: GEBRUIK DIT. Aka goed gefilterd.
STEL TUSSEN 3-5 VRAGEN, DAAR ZOU HET UIT MOETEN KOMEN. Meer dan dat maakt het langdradig. 


### 🗣️ Conclusie na meeting Ronald

Ondanks al het werk wat we in de vragenlijst en de logica daarachter hebben gestopt wilde we toch nog even kijken of het mogelijk was om met AI richting op te gaan. Dante had hiervoor al wat onderzoek gedaan en vastgesteld dat het op een goedkope manier toch wel mogelijk zou zijn. Na het besproken te hebben met Ronald vond hij het een goed idee om allebei de groepjes een andere kant op te laten gaan en stuurde ons toen in de richting van AI. Zelf vonden we dit ook een goed idee om uit te werken. Zo zou die conversatie die Ronald zo belangrijk vond bij de start van het project heel erg aan bod komen, en zou zowel onze ervaren doelgroep als de minder ervaren doelgroep baat hebben aan het project. 

### Volgende week

Backend:

* Onderzoek doen Chat api -> Dante
* Filters bouwen -> Ik

---

## 📅 Week 2 — Filters en API integratie

### Ontwerp

Op maandag zijn we gaan kijken wat de opties zouden worden voor de zoekbalk (gemaakt door dante d.m.v fuzzy search in week 1), ai chat en de filter integratie. 

Hoe we dit precies wilde doen was nog onduidelijk en wilde we nog wel met Ronald bespreken (ik weet niet precies meer hoe dit brainstormen nou ging), maar we wisten wel al zeker dat er in ieder geval filters moesten komen, en een AI chat. Daar zijn we ons dus deze week ook op gaan focussen. Ik ben met de backend aan de slag gegaan van de filters, terwijl Dante de AI taak op zich nam. 

Brainstorm sessie:

<img width="849" alt="Scherm­afbeelding 2025-06-16 om 14 01 45" src="https://github.com/user-attachments/assets/5f03f0b7-836e-4fa2-a3a6-ece3d64aa342" />

Deze week heb ik meegeholpen aan het ME-FI design in XD. De inspiratie kwam in eerste instantie van de monopoly kaarten af, Ronald had aangegeven dit leuk te vinden. Na het design gemaakt te hebben had ik wel door dat er flink wat aan moest gebeuren maar dat het in ieder geval voor de opzet wel een goed begin zou zijn. We hadden ook in gedachte om misschien grote en kleine kaarten te maken en die dynamisch in te laden gebaseerd op de hoeveelheid info ze zouden bevatten. Denk aan je Iphone widgets. Op die manier wilde we in verschillende maten kaarten erin kunnen zetten (binnen een grid.)

![Scherm­afbeelding 2025-06-16 om 14 55 04](https://github.com/user-attachments/assets/364ad6b5-6a05-442a-ab6c-bc93c76737f1)


### Voortgang

Deze week ben ik aan de slag gegaan met de filters. Dit heb ik op een statische manier gedaan, door handmatig te gaan kijken wat er in de data stond.

<img width="1720" alt="Scherm­afbeelding 2025-06-16 om 14 09 26" src="https://github.com/user-attachments/assets/7305b868-1543-4a7c-a2d6-a3b99979093f" />

stukje ejs code:

``
<form method="GET" action="/overzicht">

    <fieldset>
        <legend>Soort</legend>
        <label>
            <input type="checkbox" name="soort" value="Principe" <%=(Array.isArray(query.soort) ?
                query.soort.includes("Principe") : query.soort==="Principe" ) ? "checked" : "" %> />
            Principe
        </label>
        <label>
            <input type="checkbox" name="soort" value="Methode" <%=(Array.isArray(query.soort) ?
                query.soort.includes("Methode") : query.soort==="Methode" ) ? "checked" : "" %> />
            Methode
        </label>
    </fieldset>
``

Na de design- en code reviews bedacht ik me dat het waarschijnlijk beter zou zijn om de filters dynamisch in te laden. Omdat het project nog in ontwikkeling is en er steeds meer data bijkomt, is het op de lange termijn niet haalbaar om alle filters en labels statisch vast te leggen. Daarom ben ik donderdag en vrijdag hiermee aan de slag gegaan — en het is gelukt!

Ik heb daarbij ook gewerkt aan mijn leerdoel: een nette en overzichtelijke code-structuur. Daarom heb ik de filter-controller losgekoppeld van de routes, iets wat ik in het begin nog niet had gedaan. Dante wees me hierop, en nu begrijp ik veel beter waarom het belangrijk is om die scheiding aan te houden en hoe dat het project overzichtelijker en makkelijker te onderhouden maakt.

filter-controller.js:

```javascript
import { fetchApiData } from "./api-controller.js";

// Extract unique values per field from dataset, for use in filters
function extractFiltersFromData(data, fields) {
  const filters = {};

  fields.forEach((field) => {
    const values = data
      .map((item) => item[field])            // Get the field value
      .filter(Boolean)                       // Remove null/undefined
      .flatMap((value) => value.split("\n")) // Split multi-line values
      .map((value) => value.trim())          // Trim whitespace
      .filter(Boolean);                      // Remove any empty strings

    // Use a Set to remove duplicates, then sort alphabetically
    filters[field] = [...new Set(values)].sort();
  });

  return filters;
}

// Get a filter object with all relevant fields and their unique values
export async function getFilters() {
  const data = await fetchApiData();

  const filterFields = [
    "rel_jaar",
    "rel_vak",
    "rel_cmd_expertise",
    "rel_beroepstaak",
    "rel_vakgebied",
    "soort",
    "rel_thema",
    "rel_competentie",
    "rel_principe",
    "rel_methode",
    "meer_bij_personen"
  ];

  return extractFiltersFromData(data.data, filterFields);
}

// Convert query string values into an object with array values per field
export function parseFiltersFromQuery(filterQuery) {
  const filters = {};
  for (const field in filterQuery) {
    if (filterQuery[field]) {
      // Ensure every filter value is treated as an array
      filters[field] = Array.isArray(filterQuery[field]) 
        ? filterQuery[field] 
        : [filterQuery[field]];
    }
  }
  return filters;
}
```

### 🗣️ Feedback

Hier kan je het niet zien omdat het al gefixt was, maar omdat de filters dynamisch werden ingeladen kwamen we erachter dat de data inconsistent was in de benaming. Tijdens de feedback met Ronald hebben we dit benoemd en heb ik samen met hem in de database gekeken naar de aanpassingen die gemaakt moesten worden. Verder was hij heel blij met het resultaat wat hier uit was gekomen en tevreden over de toekomstbestendige code.

De AI was nog niet geoptimaliseerd, maar toonde wel veel voortgang en was al een stuk beter dan vorige week. Door de data die mist is hij nog wat vaag. Ook moet er echt nog wat gebeuren aan de UI van de website.

![Scherm­afbeelding 2025-06-16 om 19 12 15](https://github.com/user-attachments/assets/df854f54-e3fa-4d68-9f73-d88066901db0)

#### Voor volgende week:

- Filters koppelen aan de AI CHAT samen met Dante.
- Color classes in backend mee geven per expertise die wordt gebruikt in de data.
- Termen doorlinken op detailpagina

---

## 📅 Week 3 — Backend functionaliteiten uitwerken


### Code

Aan het begin van de week heb ik Dante een beetje geholpen met het koppelen van de ai chat aan de filters zodat de chat, wanneer de juiste termen zou hebben gevonden de juiste filters zou kunnen toepassen. Zo zou er doormiddel van conversatie een kaart worden getoond.

Daarna heb ik een stuk code geschreven wat alle expertises die in de database voorkomen een class geven zodat die in de frontend gestijld kunnen worden. Sinds het onderzoek is het al duidelijk dat we op een visuele manier willen aangeven in welk "gedeelte" (en dus expertise) de theorie valt. Nu maakt mijn script automatisch een class aan, aangezien de database nog niet helemaal gevuld is op dit moment. Wanneer er later dus meer expertises worden toegevoegd hoeven ze dus alleen nog de css variabelen aan te passen naar die expertise. 

Als laatst is het me gelukt om termen door te kunnen laten linken in de detailpagina, als een soort wikipedia. 

details-controller.js:

```js
import { fetchItemById, fetchApiData } from "./api-controller.js";
import { addExpertiseClassToItem } from "./class-controller.js";

function escapeRegExp(string) {
  return string.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
}

function linkifyText(text, allItems, currentId) {
  if (!text) return "";
  allItems.forEach((otherItem) => {
    const name = otherItem.naam;
    if (!name) return;

    if (otherItem.id === currentId) return;

    const regex = new RegExp(`(${escapeRegExp(name)})`, "gi");
    text = text.replace(regex, (match) => `<a href="/item/${otherItem.id}">${match}</a>`);
  });
  return text;
}

export async function getDetailData(id) {
  let item = await fetchItemById(id);
  item = addExpertiseClassToItem(item); // hoofditem class

  const allItemsResponse = await fetchApiData();
  const allItems = allItemsResponse.data;

  // Velden om te linkify-en
  const stringFieldsToLinkify = [
    "rel_competentie",
    "rel_thema",
    "rel_principe",
    "rel_jaar",
    "rel_vak",
    "rel_vakgebied",
    "rel_cmd_expertise",
    "meer_bij_personen",
    "meer_bij_vak",
    "toepassing",
    "strekking",
    "korte_beschrijving",
    "ondertitel",
    "soort",
    "schrijver_of_bron"
  ];
}
```

### Feedbackgesprek

De detailpagina was nog niet vormgegeven. Voor volgende week was dat wel een belangrijk punt. Daarnaast werkte de ai met statische reacties. Hier gaat Dante weer mee verder volgende week samen met het live zetten van de site. Lorenzo en Annika waren deze week bezig met of de kaartjes, chat ui of filters. Ronald heeft ons verteld dat we wel echt even een soort eindsprint moeten trekken. Hij was blij met hij zag, maar het was zeker nog niet af. De echte conversatie miste is deze versie nogal. 


### Volgende Week

- Lorenzo: Chat UI afmaken
- Dante: Geen hardcoded responses laten geven
- Annika: Button animatie + color class hover geven
- Ik: Opslaan functie uitwerken

- De detailpagina moet gestijld worden. Het ligt eraan wie er niks te doen heeft, die mag dat gaan doen. 

Het ligt eraan hoe lang ik bezig ben met de opslaan functie, anders zou ik de frontend als ze het nodig hebben nog kunnen helpen door de detailpagina te maken. Het design is er al, dus daar hoeft niet meer over nagedacht te worden. Ook zou de detail samen met de backend nog wat probleempjes kunnen opleveren ivm de gerelateerde kaarten, waardoor ik toch al bezig ben met de pagina structuur in orde brengen. Misschien kan ik dan net zo goed ook de frontend ervan meepakken als dat nodig is. Lorenzo en Annika zijn nog druk bezig met de overzichtspagina op orde krijgen voor desktop als mobiel. 

---

## 📅 Week 4 — Laatste lootjes

### Voortgang

Ik ben aan de slag gegaan met de opslaan functie/pagina. Ik wilde dit doen doormiddel van local storage op de client side. Dit was me gelukt, alleen had ik het in eerste instantie niet op de juiste manier gedaan. Dit had ik aan het begin van de. week alleen nog niet door.

Toen ben ik doorgegaan met het helpen van de frontend. De detailpagina moest nog gestijld worden, en vond het eigenlijk wel een fijne afwisseling van alle backend om daarmee aan de slag te gaan. Uit automatische was ik alleen bezig met pixel waarden. Hier heeft Annika me wel gauw op gewezen. Daarnaast was het inderdaad zoals voorspeld nog wat moeilijk met de gerelateerde beroepstaken en methodes. Deze had ik in de backend niet juist meegegeven en gerenderd op de pagina waardoor hij het nog niet deed. Ik heb de beroepstaken en methodes in de detail-controller in de detail-controller.js nog omgezet naar arrays, de juiste color class weer meegegeven en een default blok class meegegeven als er geen item bij gevonden kon worden. Soms staat er namelijk in het gerelateerde beroepstaak veld wel een beroepstaak, maar is daar nog geen kaart van. Die moeten als het goed is wel allemaal worden toegevoegd. Daarom voor nu de fallback optie, wat een soort lege kaart is. Dan kan Ronald eventueel ook visueel nog zien welke beroepstaken nog een kaart moeten krijgen of welke niet hetzelfde in de data staan. 

<img width="1145" alt="Scherm­afbeelding 2025-06-17 om 08 12 18" src="https://github.com/user-attachments/assets/71b527c1-3476-45b8-8620-19c7a2ed7b7d" />

De detailpagina heb ik ook nog responsive gemaakt natuurlijk:

<img width="420" alt="Scherm­afbeelding 2025-06-17 om 08 13 35" src="https://github.com/user-attachments/assets/2ea8e115-287c-4ab2-ac9d-866f078b83e1" />


Aan het eind van de week had Lorenzo me gewezen op de opgeslagen items die in de url kwamen te staan. Terwijl het eigenlijk gewoon /saved moest zijn waarna hij uit de local-storage een array haalt van items en die inlaadt. In de url kwamen alle opgeslagen items te staan. Ik snapte niet helemaal wat dit precies betekende, dus is Lorenzo me komen helpen. Ik was zelf de draad een beetje kwijt met alle mogelijkheden in de logica achter de code. 

Lorenzo is naar Declan gestapt om advies te vragen, en kwam toen terug met het idee om de opgeslagen items in cookies te stoppen. Dit hebben we samen uitgewerkt (vooral Lorenzo).

<img width="1678" alt="Scherm­afbeelding 2025-06-17 om 08 14 09" src="https://github.com/user-attachments/assets/efe0ca4e-640e-4d43-975a-4191bd405029" />

### 🗣️ Eindpresentatie en feedback

Omdat een van mijn leerdoelen presenteren was, heb ik de hele presentatie alleen gedaan. Iets wat ik tijdens mijn vorige minor echt niet durfde. Toen klapte ik altijd dicht en verschuilde ik als het ware achter Sybren zijn presentatie skills. Natuurlijk stonden Lorenzo, Annika en Dante ook naast me vooraan de klas en sprong Dante in als hij merkte dat ik er niet uitkwam, maar in principe hield ik het verhaal. Ik had me de dag van te voren heel goed en lang voorbereid door hardop tegen mezelf te praten en het hele verhaal meerdere keren opnieuw te houden. Toen ik echter vooraan stond en naast Ronald ook nog het andere groepje kwam kijken naar de presentatie klapte ik dicht en kon ik mijn hele verhaal niet meer terughalen. 
Ik kon nog wel een soort verhaal houden en volgens Annika en Lorenzo was er niks van te merken, maar zelf wist ik natuurlijk dat het niet net zo goed ging als de dag ervoor en ik eigenlijk de hele presentatie chaos in m'n hoofd had. Gelukkig had Ronald het ook niet zo zeer door en kregen we heel veel positieve feedback.

Met het andere groepje zijn we gelijk geëindigd. We hadden 2 verschillende kanten uitgewerkt die op hun eigen manier goed werkte. 

## 🌱 Toekomst
### Hoe kunnen andere mensen dit project verder oppakken?

- Data compleet maken met Krijn
- Dante blijft contact persoon voor toegang api enzo
- De nieuwe programmeurs moeten hun eigen api keys. 
- Installatie procedure staat in de read me in onze GitHub pagina
- Meer expertises? -> laat codeurs naar class-controller.js kijken over hoe het werkt. In de css variabelen worden de kleurcodes toegevoegd aan de verschillende expertises

### Wat hadden we nog extra willen doen als we veel meer tijd hadden?

- Andere mogelijkheden naast ai hebben we niet goed kunnen testen. We hebben dit gebaseerd op interviews en een statisch prototype. 
- Custom Ai bouwen buiten de handjes van openAI, ivm datalekken.
- Werken met een complete dataset.
