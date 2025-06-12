# CMD Base

Wiki voor Meesterproef Dante Piekart

**Opdrachtgever:** Ronalds BOK - CMD Base

**Team:** BOKsers

---

<h2>Week 1</h2>

### Introductie

**Opdracht**

Dit is de wiki van Dante voor de Meesterproef van de minor Web Design en Development. Mijn team en ik zijn geselecteerd om de opdracht van Ronald uit te voeren. De opdracht heet officieel _Ronalds BOK_, maar ik noem het project liever de _CMD Base_. Ons team heeft de definitieve projectnaam nog niet vastgesteld.

De CMD Base wordt een centrale kennisbank met informatie over alles wat met CMD (Communication and Multimedia Design) te maken heeft. We verzamelen en structureren onder andere termen, methodes en beroepstaken.

De website is bedoeld voor studenten, docenten en mogelijk ook andere CMD-opleidingen. Bezoekers kunnen informatie vinden over diverse onderwerpen en ontvangen suggesties voor gerelateerde termen om verder te verkennen.

**Leerdoelen**

Voorafgaand aan dit project moest elk teamlid drie persoonlijke leerdoelen formuleren. Mijn leerdoelen staan op mijn eigen [Weekly Nerd-website](https://dutchcalcifer.github.io/weekly-nerd/). Tijdens de Meesterproef blijf ik actief reflecteren op deze leerdoelen en werk ik eraan om hierin te groeien.

### Ontwerp

**Brainstorming**

Op maandag ontvingen we de eerste briefing voor de Meesterproef. Deze dag besteedden we aan het voorbereiden van vragen voor het eerste gesprek met Ronald op dinsdag. Tijdens dit gesprek kregen we een uitgebreide briefing over de CMD Base en konden we vragen stellen over het ontwerp en de technische aspecten. Alle vragen en inzichten zijn gedocumenteerd op ons Trello-bord.

Na het gesprek hadden we een duidelijk beeld van de projectscope. Ronald reageerde enthousiast op ons idee om een Google-achtige zoekbalk als centraal punt te gebruiken, waarmee gebruikers snel en effectief relevante resultaten kunnen vinden. Vervolgens zijn we direct gaan brainstormen en formuleerden we onze design challenge:

**"Door middel van conversatie de gebruiker helpen bij het vinden van zijn/haar beroepstaak of onderwerp."**

Hieronder enkele foto's van de brainstormsessie:

- Vivanne en Lorenzo tijdens het brainstormen
  <img src="https://i.imgur.com/da1ZLY2.jpeg" width="500">

- Resultaten van de Crazy 8-sessie
  <img src="https://i.imgur.com/wTaeSR9.jpeg" width="500">

- De design challenge gevisualiseerd
  <img src="https://i.imgur.com/D2vnscB.jpeg" width="500">

- Vroege schets van het ontwerp
  <img src="https://i.imgur.com/GL9fgV6.jpeg" width="500">

**Eerste ontwerp**

Voor ons eerste ontwerp combineren we een zoekbalk met een vragenlijst. Dit biedt meerdere ingangen voor verschillende gebruikers, zodat iedereen makkelijk kan navigeren.

**Interviews**

Op donderdag hielden we interviews met studenten en docenten van de CMD-opleiding. De resultaten hiervan staan in de productbiografie. Over het algemeen zijn gebruikers positief over ons concept. Eerste- en tweedejaars studenten gaven aan voorkeur te hebben voor een vragenlijst, terwijl derde- en vierdejaars studenten en docenten liever snel zoeken naar specifieke onderwerpen.

### Ontwikkeling

**Setup**

Na de brainstorm hebben we een duidelijke taakverdeling opgesteld. Mijn rol richt zich voornamelijk op de back-end, zoals het opzetten van routing en controllers. Ik deel deze rol met Vivanne, die nog ervaring moet opdoen met back-endontwikkeling. Met mijn ervaring hoop ik haar hierbij te kunnen ondersteunen.

We begonnen met het opzetten van de projectstructuur, waarvoor we Node.js gebruiken met de volgende pakketten:

- **Express 5** – Voor de server
- **EJS** – Voor server-side templating
- **Nodemon** – Automatisch herladen tijdens ontwikkeling
- **express-ejs-layouts** – Ondersteuning van EJS-layouts
- **Fuse.js** – Fuzzy zoekfunctionaliteit
- **dotenv** – Omgevingsvariabelenbeheer

We hebben een duidelijke mappenstructuur ingericht en de eerste routing en EJS-bestanden gemaakt. Ook hebben we een `public`-map toegevoegd voor CSS en client-side JavaScript. Dit vormt voorlopig een stevige basis, later kunnen we pakketten toevoegen of verwijderen indien nodig.

**API en Controllers**

Van Krijn ontvingen we de API-link naar de Directus-database. In komende weken optimaliseren we samen met Krijn en Ronald de database op basis van onze wensen. Ronald wil graag eenvoudige manieren om data toe te voegen en te bewerken (zoals via Excel), terwijl Krijn voorkeur geeft aan directe wijzigingen in Directus.

Op vrijdag hadden we een eerste reviewgesprek met Ronald, waarin we voortgang, vragen en suggesties bespraken.

Op dit moment is er een werkende API-verbinding opgezet. Ik schreef daarvoor een API-controller met twee functies:

- `fetchApiData` – Haalt alle data op
- `fetchItemById` – Haalt specifieke data op basis van ID

Ook implementeerde ik een zoekfunctie met **Fuse.js**, waarmee gebruikers eenvoudig informatie kunnen vinden, zelfs bij spelfouten of ontbrekende hoofdletters. Deze zoekfunctionaliteit kreeg een eigen controller:

- `getSearchResults` – Zoekt in de database op basis van een zoekquery

Snel daarna hadden we een demo met werkende zoekfunctionaliteit.

### Feedback, Vooruitgang & Volgende Week

**Feedback**

- Voeg een encyclopedische indexpagina toe met alle termen.
- Experimenteer met AI-chatbot als alternatief voor de vragenlijst.

**Vooruitgang**

- Projectopzet
- Eerste brainstormsessie
- Implementatie fuzzy search

**Volgende Week**

- Implementatie GPT API

### Bronnen & Hulp

- [[Weekly Nerd website](https://dutchcalcifer.github.io/weekly-nerd/)](https://dutchcalcifer.github.io/weekly-nerd/)
- [[Trello Bord](https://trello.com/b/esrSPXy0/ronald-bok)](https://trello.com/b/esrSPXy0/ronald-bok)

---

<h2>Week 2</h2>

### Onderzoek

**Chat-AI**

Deze week heb ik mij gericht op het ontwikkelen van een chatbot met AI-functionaliteit. Tijdens ons voortgangsgesprek van afgelopen vrijdag gaf Ronald aan enthousiast te zijn over het idee van een CMD-chatbot die studenten helpt om relevante content snel te vinden.

Na onderzoek naar verschillende AI-oplossingen ben ik uitgekomen bij de OpenAI API (ChatGPT). Deze API biedt toegang tot diverse modellen van OpenAI en maakt het mogelijk om aangepaste prompts te gebruiken voor een persoonlijke aanpak. Daarnaast kan ik de AI voorzien van specifieke context over de CMD Base door deze te koppelen aan onze database.

Om beter inzicht te krijgen in de behoeften van studenten, heb ik een aantal interviews gehouden op de derde verdieping van het TTH-gebouw. De gestelde vragen en belangrijkste bevindingen waren:

**In welk studiejaar zit je?**
Antwoorden varieerden van eerste- tot vierdejaars studenten.

**Wat vind je van het idee van een CMD-AI?**
Overwegend positief, mits de chatbot daadwerkelijk waarde toevoegt ten opzichte van ChatGPT.

**Wat zou je normaal gesproken aan ChatGPT vragen bij het huidige vak?**

- Hulp bij beter begrijpen van vakinhoud
- Verklaringen van termen
- Voorbeelden rondom specifieke onderwerpen

**Welke functies zou je willen zien die ChatGPT niet biedt?**

- Betere ondersteuning in mijn workflow
- Meer gerichte uitleg van CMD-specifieke termen
- Diepere, contextuele uitleg specifiek afgestemd op CMD

### Ontwikkeling

**OpenAI**

Aan het begin van de week heb ik de OpenAI NPM-package geïnstalleerd en succesvol geïntegreerd in het bestaande project. Tegen het einde van maandag kon ik via Postman eenvoudige POST-verzoeken verzenden en correcte responses ontvangen van het gekozen model (o4-mini).

Op dinsdag heb ik de basisintegratie voor de chatbot ontwikkeld door een aparte route en view aan te maken, met de AI-functionaliteiten gescheiden in een eigen controller. Ook heb ik de chatbot gekoppeld aan Fuse.js, waardoor deze informatie kan opzoeken in onze database.

Een belangrijk aandachtspunt was dat de AI van zichzelf geen kennis heeft van onze database, waardoor het veel antwoorden verzon ("hallucinaties"). Om dit probleem op te lossen, heb ik uitgezocht hoe je tegen lage API-kosten een vector-index kunt maken voor gerichte contextverstrekking.

Op woensdag heb ik een script geschreven dat alle database-items omzet in vectorrepresentaties. Deze vectors bestaan uit duizenden getallen waarmee vergelijkingen worden gemaakt om relevante termen te koppelen. Door deze vector-database aan de AI te verbinden, beschikt de AI nu over volledige en accurate kennis van onze database. Dit bespaart ook kosten omdat we niet telkens volledige database-inhoud naar de AI hoeven te sturen.

Voor het genereren van deze vectors heb ik een script geschreven dat draait met het commando `npm run predev`. Dit genereert de vectors en slaat ze op als JSON-bestanden binnen het project. Daarna kan het project gestart worden met `npm run dev`. Daarnaast heb ik een utils-script gemaakt om de vectors effectief te integreren met de GPT-controller.

Momenteel kan de AI volledige database-zoekacties uitvoeren en duidelijke uitleg geven over alle termen in onze CMD Base.

- Simpel gesprek met de AI
  <img src="https://i.imgur.com/s4teRZg.jpeg" width="500">

### Feedback, Vooruitgang & Volgende Week

**Feedback**

- Ronald is zeer tevreden met de AI-oplossing, maar heeft enkele verbeterpunten die hij volgende week met ons zal bespreken.

**Vooruitgang**

- Implementatie van vectors
- Integratie van AI met CMD Base

**Volgende Week**

- Ronalds feedback verwerken en verdere verbeteringen aanbrengen.

<h2>Week 3</h2>

### Onderzoek

**Projectaanpassing**

Maandagochtend kwam Ronald naar ons toe met de feedback van vorige week. Hij was zeer tevreden met wat de AI al kon. Momenteel zijn er twee gebruikersflows in de AI geïmplementeerd:

- Een simpele flow, waarbij gebruikers zoeken naar termen en doorgeleid worden naar de detailpagina.
- Een geavanceerde flow, waarbij de AI gebruikers direct helpt door uitleg te geven op basis van vector-informatie.

Hoewel Ronald aanvankelijk alleen de simpele flow wilde implementeren, raakte hij door de kwaliteit van de geavanceerde flow aan het twijfelen. Na het weekend besloot Ronald echter toch dat de AI géén directe uitleg moet geven. Dit betekende dat we terug naar de tekentafel moesten om het ontwerp en de flow opnieuw te bedenken.

**Versie 2**

Na een nieuwe brainstormsessie kwamen we op het volgende idee:

- De Fuse.js-zoekbalk wordt verwijderd, omdat de AI-chatfunctie al voldoende zoekfunctionaliteit biedt.
- De AI geeft geen directe uitleg meer, maar voegt bij twijfel automatisch filters toe aan de zoekopdracht, zodat gebruikers gerichtere resultaten krijgen.

We behouden dus één AI-zoekbalk die zowel eenvoudige zoekacties uitvoert als geavanceerde filters toepast. Ronald is enthousiast over dit nieuwe idee. Vivanne en ik zijn direct begonnen met het koppelen van haar filters aan mijn AI-functionaliteit. Ondertussen zijn de front-end developers bezig met het aanpassen van het design en implementeren van de nieuwe interface.

### Ontwikkeling

**Integratie Filters en AI**

Vivanne had vorige week al aan filters gewerkt, maar gebruikte geen framework en programmeerde direct in JavaScript. Hierdoor ontstonden er enkele technische problemen. Eind vorige week ontdekte ik dat Fuse.js ook filterfunctionaliteit ondersteunt. Dit heb ik met Vivanne gedeeld, waarna ze haar filter-controller opnieuw kon inrichten en verbeteren.

Dankzij deze verbeteringen verliep het koppelen van de filters aan de AI soepel. Fuse.js werkt via URL-parameters, waardoor ik nauwelijks wijzigingen aan de AI hoefde te maken om ook filters via URL’s toe te passen. Aan het eind van dinsdag werkte het zoeken en filteren via de AI volledig. In de komende weken zullen we de AI verder optimaliseren.

**Local Storage**

Deze week wilde ik mij ook richten op het behouden van de chatgeschiedenis. Momenteel verdwijnt de chatgeschiedenis bij het herladen van de pagina of bij navigatie naar een detailpagina. Hoewel dit functioneel geen groot probleem vormt, is het vanuit visueel en toegankelijkheidsperspectief wenselijk om de chatgeschiedenis te bewaren.

Ik heb hiervoor local storage geïmplementeerd in de browser. Er zijn dus geen cookies of logins nodig; de data wordt per browser opgeslagen. Een geavanceerdere oplossing met gebruikerslogins kan later eventueel worden overwogen, maar ligt momenteel buiten de scope van dit project.

### Feedback, Vooruitgang & Volgende Week

**Feedback**

- Op dit moment nog geen feedback ontvangen.

**Vooruitgang**

- AI-functionaliteit verbeterd
- AI gekoppeld aan Vivannes filters
- Chatgeschiedenis opgeslagen via local storage

**Volgende Week**

- Ronalds verdere feedback afwachten en verwerken

<h2>Week 4</h2>

### Onderzoek

**Vooruitgang**

We komen langzaam richting het einde van het project. Deze week wilde ik mij vooral focusen op het verfijnen van de AI.

### Ontwikkeling

**Local Storage**

Een belangerijk punt van de ai is om 

<!-- hey! what are you snooping in my readme for :) -->
