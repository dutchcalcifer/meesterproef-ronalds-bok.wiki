# KAI (Knowledge AI)

Design Rationale voor Meesterproef Ronalds BOK (KAI)

**Opdrachtgever:** Ronalds BOK - KAI (Knowledge AI)

**Team:** BOKsers

---

## Inleiding

De afgelopen vijf weken hebben wij gewerkt aan een opdracht voor de studie CMD. We hebben een soort kennisbank ontwikkeld waarin KAI, een AI tool, studenten ondersteunt bij hun projecten. Studenten kunnen vragen stellen aan KAI, die vervolgens antwoord geeft en hen eventueel doorverwijst naar kaartjes met aanvullende informatie. Indien nodig worden zij verder geleid naar andere methodes, principes of zelfs externe bronnen buiten de KAI website. Op deze manier helpen wij studenten met hun projecten en beantwoorden we hun vragen die gerelateerd zijn aan de inhoud van CMD.

## Projectcontext

Dit is een vak aan het einde van de minor web design en development, dit is een minor aan de HVA van de opleiding Communications and Multimedia Design. Het vak heet de meesterproef, dit is het laatste vak van de minor waarin we alle kennis die we hebben opgedaan gebruiken om met een groepje voor een opdrachtgever een project uit te voeren voor 5 weken.

De design challenge voor de opdracht is: help de gebruiker door middel van conversatie en links met het vinden van de juiste data uit de kennisbank. Dit is eigenlijk te verdelen in een aantal simpele punten om succes op te meten:
- Er moet conversatie plaats vinden tussen de gebruiker en de site
- De gebruiker moet de juiste kennis vinden
- Alle data moet aan elkaar verbonden zijn, net zoals wikipedia dat je veel door kunt klikken

We hebben de gebruikers aan de hand van onderzoek verdeeld in twee groepen:
1. Beginners - dit zijn vaak mensen uit het eerste en soms tweede jaar die nog niet zo goed weten welke data er is en welke categorieën er zijn om op te zoeken. Deze zullen meer gebruik maken van de conversatie en hebben extra hulp nodig met het sturen naar de juiste plek
2. Experts - dit zijn studenten die al langer op de opleiding zitten en docenten. Vaak hebben die een goed idee wat ze zoeken en hebben die geen hulp nodig maar handige filters of een zoekbalk, de filters zijn er ook voor hun gemaakt en de zoekbalk is een soort van geïntegreerd in de AI.

## Onderzoek & Inzichten

Na de eerste twee weken flink onderzoek te hebben gedaan, zijn we tot verschillende inzichten gekomen.

Toen we de design challenge hadden vastgesteld, zijn we aan de slag gegaan met het genereren van ideeën voor ons eerste prototype. Hiervoor hebben we met het hele groepje de **Crazy 8-methode** toegepast.  
Hieruit kwam een prototype voort waarin we werkten met een vaste vraagstelling. Dit zorgde ervoor dat de resultaten werden teruggebracht tot zo min mogelijk informatieve kaarten.  
Daarna hebben we dit eerste prototype getest in de **Media Lounge**.

### Onderzoeksvragen
Ons onderzoek richtte zich op de volgende vragen:

1. Op welke manier maak je onderscheid tussen de kennisniveaus binnen de opleiding?
2. Bij hoeveel antwoorden is het niet meer nodig om aanvullende vragen te stellen en wil je liever meteen een overzicht zien?
3. Is het belangrijk om terug te kunnen gaan naar eerdere vragen en antwoorden, bijvoorbeeld als je op het verkeerde concept uitkomt?
4. Moet je álle resultaten kunnen zien, ook als het er bijvoorbeeld 50 zijn?

### Doelgroepen

Op basis hiervan kwamen we erachter dat we eigenlijk met twee doelgroepen te maken hebben.  

- Aan de ene kant zijn er de meer ervaren **CMD’ers** die bekend zijn met de terminologie.  
- Aan de andere kant heb je de **eerste- en tweedejaars studenten** die nog veel moeten leren. Deze groep heeft meer begeleiding nodig bij het vinden van de juiste termen en theorieën.

**Docenten**, daarentegen, willen snel kunnen filteren. Zij kennen de termen al en willen vooral efficiënt kunnen zoeken en dingen toevoegen.

### Flowchart

Uiteindelijk zijn we op basis hiervan gekomen tot de volgende flowchart:

<img width="981" alt="Scherm­afbeelding 2025-06-12 om 15 25 13" src="https://github.com/user-attachments/assets/f7bb262d-f1a5-4ab0-a959-917d018f491f" />

We hebben hier in de basis naar gekeken, maar nadat het idee eenmaal stond, hebben we er verder niet veel meer aan aangepast. De flowchart diende vooral als hulpmiddel om op één lijn te zitten binnen het team.


## Visueel Ontwerp

### Stijlblad:

<img width="700" alt="Screenshot 2025-06-12 at 14 44 16" src="https://github.com/user-attachments/assets/94ed4a21-7e34-4ba2-87bf-0ef2678ff1f7" />

### visuele prototype: 

<img height="300" alt="Screenshot 2025-06-12 at 14 58 12" src="https://github.com/user-attachments/assets/dc0e8601-b0cc-45e8-afc3-dc61776bcc86" />

<img height="300" alt="Screenshot 2025-06-12 at 14 56 49" src="https://github.com/user-attachments/assets/343f1e4e-412e-4387-964f-61109115c655" /> 

<img width="700" alt="Screenshot 2025-06-12 at 15 01 14" src="https://github.com/user-attachments/assets/0580bccc-0097-48a1-9b43-81bb9395f094" />


## Technische architectuur & implementatie

### Overzicht

Het project is opgebouwd rond **Node.js**; alle extra functionaliteit wordt toegevoegd via NPM-packages.

### Tech stack

| Package                       | Rol in het project                                           |
| ----------------------------- | ------------------------------------------------------------ |
| **Node.js (v18 LTS)**         | Runtime / fundament van de applicatie                        |
| **Express 5**                 | Routing, middleware en API-afhandeling                       |
| **EJS + express-ejs-layouts** | Server-side templates en layout-beheer                       |
| **Nodemon**                   | Hot-reload tijdens development                               |
| **Fuse.js**                   | Fuzzy search op lokaal ingeladen datasets                    |
| **compute-cosine-similarity** | Vergelijkt OpenAI-embeddings voor semantische zoekresultaten |
| **openai**                    | Communicatie met de OpenAI-API (embeddings + chat)           |
| **dotenv**                    | Beheer van lokale environment-variables en API-sleutels      |
| **cookie-parser**             | Lezen/schrijven van cookies voor het opslaan van ‘kaarten’   |

### Database

De database wordt door **Ronald** en **Krijn** beheerd in Excel en periodiek geïmporteerd in **Directus**. De applicatie haalt deze data als JSON op.

### Bestandsstructuur

```text
meesterproef-ronalds-bok/
├── node_modules/            # externe packages
├── public/                  # statische assets
│   ├── css/
│   ├── favicon/
│   ├── fonts/
│   ├── img/
│   └── js/
├── scripts/
│   └── generate-vectors.js  # maakt embeddings + vectors.json
├── src/
│   ├── controllers/
│   ├── data/
│   │   ├── prompts.json
│   │   └── vectors.json
│   ├── routes/
│   │   └── routes.js
│   └── views/
├── .env*                    # (niet gecommit) API-sleutels & config
├── package.json
├── README.md
└── server.js                # startpunt van de Express-app
```

### Deployment

#### 1. Clone De Repository

```bash
git clone https://github.com/dutchcalcifer/meesterproef-ronalds-bok.git
cd meesterproef-ronalds-bok
```

#### 2. Installeer Dependencies

```bash
npm install
```

```bash
npm update
```

#### 3. Configureer Environment Variables

```bash
cp .env.example .env
```

#### 4. Genereer Embeddings

```bash
npm run predev
```

#### 5. Start de App

##### Development Mode (met auto-restart via nodemon)

```bash
npm run dev
```

##### Productie Mode

```bash
npm start
```

### OpenAI

Voor de AI zijn er twee modelen die gebruikt kunnen worden.

| Model                         | Gebruik                                                      |
| ----------------------------- | ------------------------------------------------------------ |
| **gpt-4o-mini**               | Goedkoper model voor testen en prototypen                    |
| **gpt-4o**                    | Duurder model voor productie                                 |
## Toegankelijkheid

We hebben zeker nagedacht over de toegankelijkheid. De focus lag met name op de focus-states, maar daarnaast heeft Annika ook een aria-label toegevoegd aan de filtersectie. Deze sectie vervult de rol van een knop, ook al is dit niet expliciet als zodanig gemarkeerd in de HTML.

<img width="500" alt="Screenshot 2025-06-12 at 15 12 44" src="https://github.com/user-attachments/assets/8b4d2ae9-7b5a-4811-85b8-dfe1b426e601" />
<img width="1000" alt="Screenshot 2025-06-12 at 15 13 14" src="https://github.com/user-attachments/assets/60a25657-0b3e-4472-b8f1-7226cf345109" />

In eerste instantie was de 'Opslaan' knop bovenin de structuur van het list-item geplaatst. Hierdoor verscheen de knop vóór de tekst 'Lees meer over ""', wat de leesvolgorde minder logisch maakte. Hier is bewust op gelet en uiteindelijk is gekozen voor een positionering die de gebruikerservaring verbetert.

Ook is het mobiel vriendelijk, met een goede responsive- layout. 

## Conclusie

Het project had zijn ups and downs, maar uiteindelijk hebben we een mooi resultaat neergezet waar zowel wij als de opdrachtgever blij mee zijn. We kunnen dus zeker zeggen dat het goed geslaagd is. Ook was het hele proces leerzaam, omdat we allemaal nog nooit met een opdrachtgever gewerkt hebben. Dat was aan het begin nog wel lastig, maar uiteindelijk zijn we tot een super mooi resultaat gekomen!

Voor dit project is vijf eigenlijk best kort, ondanks dat we erg veel voor elkaar gekregen hebben zijn er natuurlijk ook dingen die we nog willen doen maar waar we geen tijd meer voor hadden en tijdens het eindgesprek met Ronald kwam er nog wat feedback. Hier is een kort overzicht:
- Categorieën in de filters uitklapbaar maken, want uiteindelijk zijn er best veel filters
- Kleurbolletjes die naar expertises verwijzen als links maken
- Easter eggs
- Als de chat dicht is en je stelt een vraag moet de chat automatisch openklappen
- Meer animaties toevoegen
- Darkmode
- Code opschonen
- Meer toegankelijkheid

# week 1

[hier moet nog ideation, design challenge enzo]

## Gebruikersonderzoek

Om te kijken welk van onze ideeën het beste passen bij de gebruikers hebben we onderzoek gedaan bij gebruikers, we hebben de gebruikers voor nu in vier groepen verdeeld:

1. eerste jaars studenten
2. tweede jaars studenten
3. derde jaars studenten
4. docenten

Ons onderzoek bestond uit de volgende vragen:

1. Op welke manier maak je onderscheid tussen de kennis van de opleiding?
2. Bij hoeveel antwoorden heb je geen vragen meer nodig en wil je een overzicht zien?
3. Is het nodig om terug te gaan naar alle vragen en antwoorden en die aan te passen wanneer je bij het verkeerde concept uitkomt?
4. Is het nodig om alle resultaten te zien, ook als het er bijvoorbeeld 50 zijn?


### antwoorden van eerste jaars:

|persoon|vraag 1|vraag 2|vraag 3|vraag 4|
|-|-|-|-|-|
|1|programmeren, vormgeving, onderzoek|6|terug gaan is handig|nee|
|2|in vakken, of programmeren, vormgeving en onderzoek|10-5|terug is handig, misschien een menu|nee|
|3|programmeren of ontwerp|3-4|liever terug|nee|
|4|praktijk en theorie, ook visueel|5/6|terug gaan|nee|

### antwoorden van tweede jaars:

|persoon|vraag 1|vraag 2|vraag 3|vraag 4|
|-|-|-|-|-|
|1|||||
|2|||||
|3|||||
|4|||||


### antwoorden van derde jaars:

|persoon|vraag 1|vraag 2|vraag 3|vraag 4|
|-|-|-|-|-|
|1|||||
|2|||||
|3|||||
|4|||||

### antwoorden van docenten:

|persoon|vraag 1|vraag 2|vraag 3|vraag 4|
|-|-|-|-|-|
|1 Vasilis|interaction design patterns, technologies, visual design patterns, onderzoek methoden, wetgeving, privacy, en toegankelijkheid, kopje mensen want die vergeten we vaak.|zolang het in een oogopslag te zien is kunnen het er wel 10 zijn|allebei is handig|nee|
|2|||||
|3|||||
|4|||||




