# CMD Base

Wiki voor Meesterproef Dante Piekart

**Opdrachtgever:** Ronalds BOK - CMD Base

**Team:** BOKsers

---

<h2>Week 1</h2>

### Introductie

**Opdracht**

Dit is de wiki van Dante voor de Meesterproef van de minor Web Design en Development. Mijn team en ik zijn geselecteerd om de opdracht van Ronald uit te voeren. De opdracht heet oorspronkelijk *Ronalds BOK*, maar ik noem het liever de *CMD Base*.

De CMD Base wordt een centrale kennisbank over alles wat met CMD (Communication and Multimedia Design) te maken heeft. We verzamelen en structureren termen, vakken, onderwerpen en stromingen binnen het vakgebied.

De website is bedoeld voor studenten, docenten en mogelijk ook andere CMD-opleidingen. Bezoekers kunnen informatie vinden over diverse onderwerpen en krijgen bij elke pagina suggesties voor gerelateerde termen om verder te verkennen.

**Leerdoelen**

Voorafgaand aan dit project moest elk teamlid drie persoonlijke leerdoelen formuleren om tijdens de Meesterproef aan te werken. Deze leerdoelen zijn te vinden op ieders eigen *Weekly Nerd*-website.

Mijn leerdoelen zijn te vinden op de volgende pagina:
[Weekly Nerd website](https://dutchcalcifer.github.io/weekly-nerd/)

Tijdens de Meesterproef blijf ik actief reflecteren op deze leerdoelen en werk ik eraan om hierin te groeien.

### Ontwerp

**Brainstorming**

Maandag kregen we de eerste briefing voor de Meesterproef. Die dag gebruikten we om vragen voor te bereiden voor het gesprek met de opdrachtgever op dinsdag. Tijdens dat eerste gesprek met Ronald ontvingen we de uitgebreide briefing over de CMD Base. We kregen de ruimte om vragen te stellen over het ontwerp en de technische kant van het project. Al onze vragen en inzichten zijn gedocumenteerd op ons Miro-bord.

In het gesprek met Ronald kregen we een goed beeld van de scope van het project. Zoals eerder genoemd in de introductie, bouwen we een uitgebreide database met alle informatie die relevant is voor CMD. Ronald reageerde enthousiast op ons idee om een Google-achtige zoekbalk te gebruiken als startpunt voor de gebruiker. Het doel is om gebruikers zo goed mogelijk te begeleiden, zodat ze uiteindelijk slechts één of een klein aantal relevante resultaten te zien krijgen. Vanuit daar kunnen ze doorklikken naar een detailpagina, waar ze ook gerelateerde termen kunnen verkennen.

Na het gesprek zijn we direct gestart met brainstormen. We formuleerden de volgende design challenge:
**"Door middel van conversatie met de gebruiker, helpen bij het vinden van zijn/haar beroepstaak of onderwerp."**

Hieronder een paar foto's van onze brainstormsessie:

<img src="https://i.imgur.com/da1ZLY2.jpeg" width="500">

Vivanne en Lorenzo tijdens het brainstormen

<img src="https://i.imgur.com/wTaeSR9.jpeg" width="500">

Resultaten van de Crazy 8-sessie

<img src="https://i.imgur.com/D2vnscB.jpeg" width="500">

De design challenge gevisualiseerd

<img src="https://i.imgur.com/GL9fgV6.jpeg" width="500">

Vroege schets van het ontwerp

**Eerste ontwerp**

Voor het eerste ontwerp starten we met een zoekbalk, gecombineerd met een vragenlijst of een link naar een indexpagina. Zo bieden we verschillende ingangen voor verschillende typen gebruikers – er is voor ieder wat wils.

**Interviews**

Op donderdag hebben we interviews afgenomen met studenten en docenten van de opleiding. De resultaten van dit onderzoek zijn terug te vinden in de productbiografie.

### Ontwikkeling

**Setup**

Na de brainstormsessies hebben we een eenvoudige taakverdeling opgesteld. Mijn rol binnen dit project is voornamelijk gericht op de back-end. Ik ben verantwoordelijk voor het opzetten en onderhouden van de back-endfunctionaliteiten, zoals routing en controllers. Deze taak deel ik met Vivanne.

We zijn begonnen met het opzetten van de basisstructuur van het project. Hiervoor gebruiken we Node.js in combinatie met de volgende packages:

* **Node.js** – Fundament van het project
* **Express 5** – Voor het opzetten van de back-end
* **EJS** – Voor server-side templating
* **Nodemon** – Voor automatisch herladen tijdens ontwikkeling
* **express-ejs-layouts** – Voor ondersteuning van layouts in EJS
* **Fuse.js** – Voor fuzzy zoekfunctionaliteit
* **dotenv** – Voor beheer van omgevingsvariabelen

Met deze tools hebben we een solide basis om op verder te bouwen. We hebben vervolgens de mappenstructuur ingericht en de eerste routing en EJS-bestanden aangemaakt, waaronder de `public` map voor CSS en client-side JavaScript.

**API en Controllers**

Kort na de start ontvingen we van Krijn (beheerder van de database) de API-link naar de Directus-database. In de weken die volgden gaat ons team, Krijn en Ronald samen werken om de database te optimaliseren op basis van onze wensen. Ronald wil het toevoegen en bewerken van informatie zo eenvoudig mogelijk maken – bij voorkeur via een Excel-bestand. Krijn geeft echter de voorkeur aan directe bewerking in Directus.

Op vrijdag hebben we ons eerste reviewgesprek met Ronald, waarin we onze vragen, voortgang en suggesties gaan bespreken.

Op dit moment hebben we een werkende API-koppeling met de database. Ik ben meteen aan de slag gegaan met het opzetten van de basis voor het ophalen en routeren van data. Hiervoor heb ik een API-controller geschreven met twee functies:

* `fetchApiData` – Haalt alle data op
* `fetchItemById` – Haalt een specifiek item op aan de hand van een ID

Deze functies worden aangeroepen via de bijbehorende routes in Express.

Een belangrijk onderdeel was het implementeren van een zoekfunctie binnen de database. Hiervoor heb ik **Fuse.js** gebruikt, een NPM-bibliotheek voor *fuzzy search*. Dit betekent dat gebruikers niet exact hoeven te typen – kleine spelfouten of ontbrekende hoofdletters worden vergeven. Dit is vooral belangrijk als we willen dat studenten de tool makkelijk en effectief kunnen gebruiken.

Het handige aan Fuse.js is dat je zelf kunt bepalen op welke velden gezocht wordt – bijvoorbeeld op titels, beschrijvingen of andere datavelden.

Vrij snel daarna hadden we een werkende demo met zoekfunctionaliteit. Ook hebben we een indexpagina toegevoegd waarop alle data overzichtelijk wordt weergegeven.

### Feedback, Vooruitgang & Volgende Week

**Feedback**

- Een index toevoegen met een lijst met alle termen op een rij.
- Experimenteer met een chat bot AI.

**Vooruitgang**

- Project opzet
- Eerste brainstorm sessie
- Fuzzy search

**Volgende Week**

- Vector zoeken implementeren
- GPT API implementeren

### Bronnen & Hulp

- 
- 
- 

---

<h2>Week 2</h2>

### Onderzoek

**Chat-AI**

Deze week wil ik mij richten op het ontwikkelen van een chatbot met AI-functionaliteit. Tijdens ons voortgangsgesprek afgelopen vrijdag gaf Ronald aan enthousiast te zijn over het idee van een CMD-chatbot die studenten helpt bij het vinden van relevante content.

Ik heb onderzoek gedaan naar AI-oplossingen en ben uitgekomen bij de OpenAI API voor ChatGPT. Met deze API kan ik eenvoudig gebruikmaken van verschillende modellen van OpenAI. Daarnaast kan ik custom prompts instellen voor een persoonlijkere benadering, en de AI voorzien van data om specifieke context te bieden over de CMD Base.

Om beter te begrijpen wat studenten nodig hebben, ben ik naar de derde verdieping van het TTH-gebouw gegaan om een aantal studenten te interviewen over hun wensen met betrekking tot een gepersonaliseerde CMD-chatbot. Hieronder de gestelde vragen en de gemiddelde antwoorden:

**In welk jaar zit je?**
Antwoorden varieerden van eerste- tot vierdejaars studenten.

**Wat vind je van het idee van een CMD-AI?**
Over het algemeen positief, mits de AI functioneel is en een verbetering biedt ten opzichte van de huidige ChatGPT.

**Wat zou je normaal gesproken vragen aan ChatGPT bij het vak waar je nu mee bezig bent?**

* Help me het vak beter begrijpen
* Leg een term uit
* Geef voorbeelden van een onderwerp
* Enzovoort

**Welke functies zou je willen zien in deze AI die ChatGPT nu niet biedt?**

* De AI moet daadwerkelijk een toevoeging zijn aan mijn workflow
* Betere ondersteuning bij het begrijpen van vaktermen
* Meer contextspecifieke uitleg gericht op CMD

### Ontwikkeling

Hier is een verbeterde versie van je tekst, met correct taalgebruik, helderheid en een meer professionele toon:

### **OpenAI**

Om te beginnen heb ik de OpenAI NPM-package gedownload en geïntegreerd in het bestaande project. Dit ging vrij soepel: aan het einde van maandag was het gelukt om via Postman eenvoudige POST-verzoeken te versturen en correcte responses te ontvangen van het model (o4-mini).

Op dinsdag ben ik begonnen met een basisintegratie van de chatbot. Ik heb een aparte route en view opgezet, en de functionaliteiten van de AI in een eigen controller geplaatst. Het is me die dag ook gelukt om de AI te koppelen aan Fuse.js voor zoekfunctionaliteit. Hierdoor kon de chatbot informatie opzoeken in de database.

Een belangrijk aandachtspunt was echter dat de AI zelf geen kennis had van de database. Hierdoor verzon (oftewel "hallucineerde") hij veel antwoorden, en waren de zoekopdrachten niet betrouwbaar. Na wat onderzoek ontdekte ik dat je voor relatief lage API-kosten een vector-index kunt maken van je database, zodat de AI gerichte context krijgt.

Op woensdag ben ik hiermee aan de slag gegaan. Ik heb een script geschreven dat door de volledige database gaat en hier vectorrepresentaties van maakt. Vectors zijn in feite duizenden getallen die met elkaar vergeleken kunnen worden om gelijkaardige termen aan elkaar te koppelen. Door deze vector-database aan de AI te koppelen, beschikt hij nu over volledige kennis van onze database — en dit is bovendien veel goedkoper dan de volledige database-inhoud telkens aan de AI doorgeven.

Op dit moment kan de AI door de hele database zoeken en eenvoudige uitleg geven over alle termen die daarin voorkomen.

<!-- hey! what are you snooping in my readme for :) -->