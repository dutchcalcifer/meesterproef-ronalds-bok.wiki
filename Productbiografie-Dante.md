# Knowledge AI

Productbiografie voor de Meesterproef van Dante Piekart

**Opdrachtgever:** Ronald Merkuur - Ronalds BOK

**Team:** BOKsers

---

<details>
<summary><h2>Week 1</h2></summary>

### Introductie

#### Opdracht

Dit is de product­biografie van mijn proces tijdens de Meesterproef. Ik werkte samen met **Annika, Lorenzo en Vivanne** onder leiding van opdrachtgever **Ronald Merkuur** (docent CMD). Ons doel: een toegankelijke website voor studenten, docenten en andere CMD-opleidingen maken met informatie over _alles_ wat met CMD te maken heeft. Van termen en methoden tot beroepstaken. De site moet eenvoudig te gebruiken zijn en een rustige uitstraling hebben, zodat alle kennis­groepen snel vinden waarnaar ze zoeken.

> Mijn persoonlijke leerdoelen en refle­ctie vind je op mijn [Weekly Nerd-site](https://dutchcalcifer.github.io/weekly-nerd/).

---

### Kick-off & briefing

Maandag trapten we af met een voorbereiding op het eerste gesprek met Ronald. We hadden al een introductie van alle opdracht­gevers gehad, dus we hadden al een beeld van het eindproduct.

Voor de documentatie kozen we **Trello**. Hier loggen we taken, vragen en issues. Achteraf hadden we het bord vaker kunnen bijwerken, maar het hielp ons toch om overzicht te houden.

<img src="https://i.imgur.com/1uumxYy.jpeg" height="500">

Dinsdag kwam Ronald langs voor de briefing. Het gesprek verliep soepel en we sloten af met een goed gevoel voor het project.

---

### Brainstorm

Na de briefing volgde meteen onze eerste (en zeker niet laatste) brainstormsessie. We wilden twee dingen bereiken:

1. De **design challenge** formuleren.
2. Een eerste schets maken van het ontwerp en de interactie.

Na een _Crazy 8_-ronde (acht snelle schetsen in acht minuten) ontstond het idee voor een Google-achtige website met twee flows:

- **Simpele flow** – voor wie al weet wat hij zoekt.  
  Een zoekbalk plus resultaat­scherm met webshop-achtige filters.
- **Geavanceerde flow** – voor wie nog oriën­teert.  
  Een vragenlijst levert een gecureerde lijst resultaten op.

Ik stelde voor om AI te gebruiken voor de vragenlijst. Het team was sceptisch, maar ik wilde dit onderzoeken en vroeg vrijdag toestemming aan Ronald.

> **Design challenge**  
> _“Help de gebruiker via conversatie de juiste beroepstaak of het juiste onderwerp te vinden.”_

_Foto’s van de brainstorm vind je hieronder._

- Vivanne en Lorenzo tijdens het brainstormen.
  <img src="https://i.imgur.com/da1ZLY2.jpeg" height="500">

- Resultaten van de Crazy 8-sessie.
  <img src="https://i.imgur.com/wTaeSR9.jpeg" width="500">

- De design challenge.
  <img src="https://i.imgur.com/D2vnscB.jpeg" width="500">

- Vroege schets van het ontwerp.
  <img src="https://i.imgur.com/GL9fgV6.jpeg" width="500">

---

### Gebruikersonderzoek

Donderdag hielden we in de Medialounge een kort onderzoek met eerste- en derdejaars studenten, en docenten. Uitkomst: iedereen was enthousiast over een “CMD-database”, maar docenten twijfelen aan de meerwaarde van een vragenlijst. Zij verwachten vooral de snelle zoekbalk te gebruiken. We nemen dit mee, maar focussen voorlopig op beide flows.

---

### Database

Halverwege de week kregen we toegang tot de bestaande **Directus-database** (onderhouden door Krijn Hoetmer). Ronald's voorkeur gaat uit van Excel als invoer­tool. Directus laad de Excel in, en wij kunnen door middel van een API key data ophalen. We onderzoeken nu welke structuur, termen, categorieën, en relaties het beste aansluiten op onze zoek­functionaliteit.

---

### Project-setup

Vrijdag stond de basis van onze code­base:

- **Folder­structuur**
- **Routing & controllers**
- **Views (EJS + express-ejs-layouts)**
- **Client-side CSS/JS**

<img src="https://i.imgur.com/kvCtmYH.jpeg" height="500">

Geïnstalleerde npm-packages (voor nu):

| Package               | Doel                                     |
| --------------------- | ---------------------------------------- |
| `express`             | server-routing                           |
| `ejs`                 | server-side templating                   |
| `express-ejs-layouts` | layout-beheer                            |
| `nodemon`             | auto-reload tijdens development          |
| `fuse.js`             | fuzzy search in resultaten               |
| `dotenv`              | omgevings­variabelen voor database / API |

Met deze basis konden we al ruwe data ophalen en tonen (nog zonder styling).

De volledige package lijst is terug te lezen in de `README.md`.

---

### Feedback, voortgang & volgende week

- **Feedback**  
  Ronald is tevreden over onze voortgang en staat open voor AI-experimenten.

- **Voortgang deze week**

  - Design challenge opgesteld
  - Eerste gebruikersonderzoek afgerond
  - Koppeling met Directus database gelegd
  - Project setup voltooid

- **Focus voor week 2**
  - Experimenteren met AI-gestuurde vragenlijst

---

**Bronnen**

- [Weekly Nerd](https://dutchcalcifer.github.io/weekly-nerd/)
- [Trello-bord](https://trello.com/b/esrSPXy0/ronald-bok)

</details>

<details>
<summary><h2>Week 2</h2></summary>

### Focus deze week

Eerste AI-prototype bouwen met de **OpenAI-API**, en een chatbot bouwen die CMD-data begrijpt en de gebruiker gericht helpt zoeken.

---

### Onderzoek

Tijdens het feedbackmoment op vrijdag bleek Ronald **enthousiast** te zijn over AI experimenten. Ik besloot de **OpenAI-API** te verkennen.

- OpenAI account opgewaardeerd met €5, API-key aangemaakt.
- Aparte `gpt-controller` geschreven om requests te sturen vanuit onze Express app.

In de Medialounge deed ik een mini-survey:

| Vraag                        | Samenvatting antwoorden                                     |
| ---------------------------- | ----------------------------------------------------------- |
| Studiejaar?                  | 1e – 4e jaar                                                |
| Idee “CMD-AI”?               | Overwegend positief, mits meerwaarde t.o.v. ChatGPT         |
| Wat vraag je nu aan ChatGPT? | Termuitleg, voorbeelden, verdiepende vakinhoud              |
| Gewenste extra’s             | Workflow-tips, contextspecifieke CMD-termen, diepere uitleg |

Deze input bevestigde dat een **contextuele CMD-chatbot** kan werken.

---

### Data-koppeling & kostenbeheersing

Volledig ruwe JSON naar ChatGPT sturen is kostbaar (veel prompt-tokens).  
Oplossing:

1. **Embeddings**

   - JSON-records omgezet naar vector­s met `text-embedding-3-large`.
   - Vectors opgeslagen in een lokaal indexbestand (cosinus­similariteit via `compute-cosine-similarity` npm package).

2. **Zoek-flow**
   - Gebruikersvraag: top 10 meest relevante records ophalen.
   - Alleen deze subset meegeven in de prompt.

Resultaat: Minder token-verbruik per query, en dus minder kosten.

---

### Prototype

Het lukte om een werkende **CMD-AI chat** op te zetten:

- Backend-routes: `/chat` (GET UI) & `/chat` (POST messages).
- Chat‐UI minimalistisch EJS-template (nog zonder styling).
- AI kan live data inzien en verwijst naar database-entries.

<img src="https://i.imgur.com/s4teRZg.jpeg" width="500">

> **Installatie** – stappen voor installatie staan in `README.md`.

---

### Feedback, voortgang & vooruitblik

- **Feedback**  
  Ronald was onder de indruk van de demo en wil komende week dieper ingaan op feedback.

- **Voortgang deze week**

  - OpenAI-API geïmplementeerd
  - Embedding opgezet
  - Eerste chatbot prototype werkt

- **Focus week 3**  
  Wachten op Ronalds feedback.

</details>

<details>
<summary><h2>Week 3</h2></summary>

### Feedback Ronald

Vrijdag toonde ik Ronald het AI-prototype. De bot beantwoordde zijn testvragen **super accuraat**.  
Maandag volgde een extra feedback­moment: Ronald prees de functionaliteit, maar merkte op dat de AI té veel taken automatiseert waardoor Vivanne minder werk overhoudt. We besloten de AI te **limiteren, niet schrappen**. De bot blijft de gebruiker begeleiden, maar voert niet meer het volledige zoek en filterproces zelfstandig uit.

---

### AI-aanpassingen

#### Bestaande AI-flow (kort recap)

- Chatbot gebruikt **embeddings** om relevante database-records te vinden (zie Week 2).
- Prompt bevat maximaal tien records om token­kosten te beperken.
- AI geeft uitleg.

#### Nieuwe keuzes

1. **Twee zoekflows blijven**

   - **Simpele flow**: zoekbalk + filters.
   - **Geavanceerde flow**: chat­gestuurd.

   Beide flows worden nu ondersteund (**niet** volledig bestuurd) door de AI.

2. **Overzichtspagina**  
   Webshop-achtige layout: filter­sidebar, resultaat­kaarten en een chatbox.

3. **Rol van de AI**
   - Geeft termuitleg en suggesties.
   - Stelt gerichte vervolgvragen.
   - Genereert uiteindelijk **URL-filters** die de front-end toepast om kaarten te tonen.
   - Voert zelf géén databasequery meer uit, maar voert het af naar Fuse.js.

---

### Zoek-flow (technisch)

```mermaid
sequenceDiagram
    participant U as User
    participant C as Chatbox
    participant GPT as GPT-controller
    participant F as Fuse-controller
    participant R as Results-list
    U->>C: Vraag / zoekzin
    C->>GPT: prompt + chat­historie
    GPT->>F: GET /search?tags=...&type=...
    F->>R: JSON met gefilterde items
```

- **Fuse.js** zoekt server-side op basis van de URL-parameters die GPT samenstelt.
- Controllers zijn los gehouden; hergebruik van bestaande `searchController` maakte integratie snel.

---

### Feedback, voortgang & vooruitblik

- **Feedback**
  Ronald vond de nieuwe flow duidelijker maar vond nog enkele bugs (filter “leerjaar” pakt soms verkeerde tag; chatlogs worden niet bewaard).

- **Voortgang deze week**

  - Nieuwe AI-flow geïmplementeerd
  - Filter-URL-generator toegevoegd aan GPT-controller
  - Overzichtspagina (layout + kaarten) opgezet (door front-end developers)

- **Focus week 4**

  - Bugs fixen.
  - Chatlogs persistent maken (localStorage)

</details>

<details>
<summary><h2>Week 4</h2></summary>

### Verbetering gebruikerservaring – localStorage

Deze week richtte ik me op een betere UX voor de chat. Ronald miste de mogelijkheid om eerdere gesprekken terug te lezen na een refresh of wanneer je later terugkomt.

- **Implementatie**
  - Chatberichten worden nu als één JSON-array (`chatHistory`) in `localStorage` bewaard bij elk verzonden bericht.
  - Bij paginalaad wordt de array geparset en gerenderd.
  - In de UI staat een “Gesprek wissen”-knop die `localStorage.removeItem('messages')` aanroept.

### Bug fixen – AI-hallucinaties

Een hardnekkige bug: wanneer de gebruiker een vage term invoert, beweert de bot soms tóch een resultaat te hebben (“hallucinatie”) en genereert een lege zoekquery.

**Aanpak**

- Aanpassingen aan prompt en variabelen die worden inggeladen vanuit de vectors.

Deze aanpassingen aan de prompt was meer trail and error dan een specifiek iets wat ik kon fixen.

Deze iteraties kostten tijd, maar aan het einde van de week draaide de bot robuust genoeg voor een nieuwe demo.

### Feedback, voortgang & vooruitblik

- **Feedback**  
  Ronald complimenteerde de stabiliteit én het bewaren van chatgeschiedenis. Hij ziet nog kleine UI-issues maar de backend is zo goed als af.

- **Voortgang deze week**

  - localStorage-functionaliteit geïmplementeerd
  - Prompt & controller bijgewerkt om AI-hallucinaties te beperken

- **Focus week 5**
  - Fine-tuning
  - Afronden

</details>

<details>
<summary><h2>Week 5</h2></summary>

### Fine-tuning & code-cleanup

Deze laatste week focuste ik op “polish”:

- Redundant code verwijderd
- Comments toegevoegd
- Merge-conflicts oplossen

### Oplevering (donderdag)

We demonstreerden **Knowledge AI** live bij Ronald. Hij testte:

1. Snelzoek-flow (“Ik zoek crazy 8” > Crazy 8).
2. Chat-flow met onduidelijke term (“onderzoek methode waar je in 8 minuten 8 schetsen moet maken” > Crazy 8).
3. Refresh > chatgeschiedenis bleek netjes behouden.
4. Filters (gemaakt door Vivanne)

Ronald was erg tevreden. Zeker aangezien het mij nog wat gelukt in korte tijd de website live te zetten.

**Live-versie**: <https://kai.dantepiekart.nl/>

### Toekomst

- Ik blijf een aanspreekpunt voor Ronald, en ik denk mee als Ronald de tool breder wilt uitrollen (hosting, databijvulling, etc).

### Conclusie

De conclusie en reflectie op mijn leerdoelen zijn terug te vinden in mijn Weekly Nerd.

Ik ben super blij met het eindresultaat, en ik hoop dan Ronald besluit dit project echt te gaan gebruiken binnen CMD.

</details>
