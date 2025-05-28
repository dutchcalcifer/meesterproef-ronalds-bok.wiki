# CMD Base

Wiki voor Meesterproef Dante Piekart

**Opdrachtgever:** Ronalds BOK - CMD Base

**Team:** BOKsers

---

<h2>Week 1</h2>

### Introductie

**Opdracht**

Dit is de wiki van Dante voor de Meesterproef van de minor Web Design en Development. Mijn team en ik zijn geselecteerd om de opdracht van Ronald uit te voeren. De opdracht heet officieel *Ronalds BOK*, maar ik noem het project liever de *CMD Base*. Ons team heeft de definitieve projectnaam nog niet vastgesteld.

De CMD Base wordt een centrale kennisbank met informatie over alles wat met CMD (Communication and Multimedia Design) te maken heeft. We verzamelen en structureren onder andere termen, methodes en beroepstaken.

De website is bedoeld voor studenten, docenten en mogelijk ook andere CMD-opleidingen. Bezoekers kunnen informatie vinden over diverse onderwerpen en ontvangen suggesties voor gerelateerde termen om verder te verkennen.

**Leerdoelen**

Voorafgaand aan dit project moest elk teamlid drie persoonlijke leerdoelen formuleren. Mijn leerdoelen zijn gepubliceerd op mijn eigen [[Weekly Nerd-website](https://dutchcalcifer.github.io/weekly-nerd/)](https://dutchcalcifer.github.io/weekly-nerd/). Tijdens de Meesterproef blijf ik actief reflecteren op deze leerdoelen en werk ik eraan om hierin te groeien.

### Ontwerp

**Brainstorming**

Op maandag ontvingen we de eerste briefing voor de Meesterproef. Deze dag besteedden we aan het voorbereiden van vragen voor het eerste gesprek met Ronald op dinsdag. Tijdens dit gesprek kregen we een uitgebreide briefing over de CMD Base en konden we vragen stellen over het ontwerp en de technische aspecten. Alle vragen en inzichten zijn gedocumenteerd op ons Trello-bord.

Na het gesprek hadden we een duidelijk beeld van de projectscope. Ronald reageerde enthousiast op ons idee om een Google-achtige zoekbalk als centraal punt te gebruiken, waarmee gebruikers snel en effectief relevante resultaten kunnen vinden. Vervolgens zijn we direct gaan brainstormen en formuleerden we onze design challenge:

**"Door middel van conversatie de gebruiker helpen bij het vinden van zijn/haar beroepstaak of onderwerp."**

Hieronder enkele foto's van de brainstormsessie:

* Vivanne en Lorenzo tijdens het brainstormen <img src="https://i.imgur.com/da1ZLY2.jpeg" width="500">

* Resultaten van de Crazy 8-sessie <img src="https://i.imgur.com/wTaeSR9.jpeg" width="500">

* De design challenge gevisualiseerd <img src="https://i.imgur.com/D2vnscB.jpeg" width="500">

* Vroege schets van het ontwerp <img src="https://i.imgur.com/GL9fgV6.jpeg" width="500">

**Eerste ontwerp**

Voor ons eerste ontwerp combineren we een zoekbalk met een vragenlijst en/of een link naar een indexpagina. Dit biedt meerdere ingangen voor verschillende gebruikers, zodat iedereen makkelijk kan navigeren.

**Interviews**

Op donderdag hielden we interviews met studenten en docenten van de CMD-opleiding. De resultaten hiervan staan in de productbiografie. Over het algemeen zijn gebruikers positief over ons concept. Eerste- en tweedejaars studenten gaven aan voorkeur te hebben voor een vragenlijst, terwijl derde- en vierdejaars studenten en docenten liever snel zoeken naar specifieke onderwerpen.

### Ontwikkeling

**Setup**

Na de brainstorm hebben we een duidelijke taakverdeling opgesteld. Mijn rol richt zich voornamelijk op de back-end, zoals het opzetten van routing en controllers. Ik deel deze rol met Vivanne, die nog ervaring moet opdoen met back-endontwikkeling. Met mijn ervaring hoop ik haar hierbij te kunnen ondersteunen.

We begonnen met het opzetten van de projectstructuur, waarvoor we Node.js gebruiken met de volgende pakketten:

* **Express 5** – Voor de server
* **EJS** – Voor server-side templating
* **Nodemon** – Automatisch herladen tijdens ontwikkeling
* **express-ejs-layouts** – Ondersteuning van EJS-layouts
* **Fuse.js** – Fuzzy zoekfunctionaliteit
* **dotenv** – Omgevingsvariabelenbeheer

We hebben een duidelijke mappenstructuur ingericht en de eerste routing en EJS-bestanden gemaakt. Ook hebben we een `public`-map toegevoegd voor CSS en client-side JavaScript. Dit vormt voorlopig een stevige basis, later kunnen we pakketten toevoegen of verwijderen indien nodig.

**API en Controllers**

Van Krijn ontvingen we de API-link naar de Directus-database. In komende weken optimaliseren we samen met Krijn en Ronald de database op basis van onze wensen. Ronald wil graag eenvoudige manieren om data toe te voegen en te bewerken (zoals via Excel), terwijl Krijn voorkeur geeft aan directe wijzigingen in Directus.

Op vrijdag hadden we een eerste reviewgesprek met Ronald, waarin we voortgang, vragen en suggesties bespraken.

Op dit moment is er een werkende API-verbinding opgezet. Ik schreef daarvoor een API-controller met twee functies:

* `fetchApiData` – Haalt alle data op
* `fetchItemById` – Haalt specifieke data op basis van ID

Ook implementeerde ik een zoekfunctie met **Fuse.js**, waarmee gebruikers eenvoudig informatie kunnen vinden, zelfs bij spelfouten of ontbrekende hoofdletters. Deze zoekfunctionaliteit kreeg een eigen controller:

* `getSearchResults` – Zoekt in de database op basis van een zoekquery

Snel daarna hadden we een demo met werkende zoekfunctionaliteit en een overzichtelijke indexpagina waarop alle data zichtbaar is.

### Feedback, Vooruitgang & Volgende Week

**Feedback**

* Voeg een encyclopedische indexpagina toe met alle termen.
* Experimenteer met AI-chatbot als alternatief voor de vragenlijst.

**Vooruitgang**

* Projectopzet
* Eerste brainstormsessie
* Implementatie fuzzy search

**Volgende Week**

* Implementatie GPT API

### Bronnen & Hulp

* [[Weekly Nerd website](https://dutchcalcifer.github.io/weekly-nerd/)](https://dutchcalcifer.github.io/weekly-nerd/)
* [[Trello Bord](https://trello.com/b/esrSPXy0/ronald-bok)](https://trello.com/b/esrSPXy0/ronald-bok)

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