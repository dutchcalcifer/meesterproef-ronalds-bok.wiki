# opdracht

Dit project is de meesterproef, het laatste project van de minor Web Design & Development. Voor dit project moeten wij met een groepje van vier werken voor een opdrachtgever. We krijgen daar vijf weken de tijd voor. 

### de case

Onze case is **Ronalds BOK**. Het idee is dat er een grote database komt met alle data van alle jaren van elk vak ooit van CMD en de uitdaging is dat wij de gebruiker helpen om op de juiste manier bij de juiste data te komen, ook wanneer ze niet precies weten waarnaar ze op zoek zijn.

Het is de bedoeling dat we gaan kijken naar wat voor data nodig is in de DataBase en wat voor punten er nodig zijn om goed te kunnen filteren. Ook is het belangrijk dat we goed de gebruikers in kaart krijgen, zodat er nadat wij hiermee bezig zijn geweest er verder gebouwd kan worden op ons idee. Er zijn een hoop stakeholders bij dit project, het is namelijk bedoeld voor CMD studenten op de eerste plek, maar ook docenten en andere CMD opleidingen zouden hier gebruik van moeten kunnen maken op een fijne manier.


### leerdoelen

Tegelijkertijd werken we ook individueel aan onze leerdoelen, het is natuurlijk belangrijk dat je ook wat leert en bij deze minor krijg je zelf de vrijheid om te bepalen waar je aan wilt werken. Mijn leerdoelen kun je [hier](https://lorenzohorden.github.io/weekly-nerd/pages/leerdoelen-v2.html) vinden.


## week 1


### maandag

We begonnen deze week zoals je elk project begint, met het voorbeiden van de debrief die we morgen met Ronald hadden. Op een gegeven moment waren we klaar met de vragen en zijn we alvast gaan brainstormen zodat we die ideeën alvast konden voorleggen voor een extra feedback moment.


### dinsdag

Dinsdag begon met het gesprek met Ronald voor de briefing, de opdracht was eigenlijk vrij duidelijk in de presentatie, maar we hadden natuurlijk wat vragen voorbereid in onze [trello](https://trello.com/b/esrSPXy0/ronald-bok). De grootste inzichten uit de briefing waren dat Ronald een interface wilt die heel simpel begint, zoals bijvoorbeeld google. Ook zei hij dat het belangrijk was dat er conversatie was tussen de gebruiker en de interface, voordat er resultaten getoond worden. Hij zag een soort gesprek voor zich dat uiteindelijk maximaal vijf resultaten laat zien die lijken op een soort monopoly kaartjes, hier kan de gebruiker korte informatie vinden en als die er op klikt komt er nog meer informatie over het onderwerp met een link die je doorstuurt naar of een video of een andere pagina met meer informatie over het onderwerp.

Na de briefing verduidelijkte voor ons een hoop waardoor we zo goed als meteen aan de slag konden met het bedenken van ideeën. Dante nam hier de leiding en die stelde voor dat we een standup gingen doen, daar kwamen een hoop ideeën uit. Ook hebben we nagedacht over wat nu precies de design challenge is en wat we willen bereiken aan het eind van deze vijf weken.

<img src="https://i.imgur.com/da1ZLY2.jpeg" width="500">

Een foto van de brainstorm sessie


### woensdag

We zijn vandaag bezig geweest met het opzetten van onderzoek, we hebben wat vragen bedacht en we zijn gaan nadenken over de data en hoe we daarmee om willen gaan. Het is op dit moment in het proces totaal niet duidelijk wat onze visie is en hoe we het willen aanpakken, dus daar hebben we veel over gepraat.

### donderdag

Vandaag hebben we het onderzoek uitgevoerd, het uitvoeren van het onderzoek en het verwerken van de data en alles op een rijtje krijgen heeft ons eigenlijk de hele dag wel bezig gehouden.

### vrijdag

Deze dag hadden we ons feedback gesprek met onze opdrachtgever, Ronald. We hebben ons idee uitgelegd en hij klonk vrij enthousiast, ons idee is om aan de hand van de data een aantal meerkeuzevragen op te stellen om op die manier filters toe te passen op de data. Na een aantal vragen als de filters genoeg resultaten weg gehaald hebben en we onder de 5 resultaten zijn, stopt de conversatie en krijgt de gebruiker een aantal kaartjes te zien. Als het goed is zitten hier dan de resultaten in, de gebruiker kan door die kaarten heen kijken om te checken of dat zo is. Als het resultaat er niet tussen zit kan de gebruiker de filters die uit de vragen zijn toegepast aanpassen om op die manier alsnog op het juiste resultaat te komen. Dat is ook aan het begin al mogelijk voor gebruikers die wel weten wat ze zoeken. Hierdoor is het voor zowel ervaren studenten/docenten mogelijk om snel te zoeken wat ze nodig hebben of voor beginnende studenten om hulp te krijgen bij het zoeken naar informatie waar ze naar op zoek zijn. Ook kregen we het over het gebruik van een AI om de conversatie wat natuurlijker te maken, nadat Ronald dit voorstelde is Dante er naar gaan kijken.


## week 2 

### maandag

Na het weekend kwamen we weer met zijn allen bij elkaar om een planning te maken voor de komende week, ook hebben we de feedback van Rondald nog een keer besproken om het plan aan te pakken en het concept bij te draaien. De flow die we hebben blijft met het nieuwe concept redelijk hetzelfde, alleen hebben we in plaats van een conversatie met meerkeuzevragen een veel meer natuurlijke conversatie met een API van ChatGPT die toegang heeft tot alle data. Dit zou allemaal op een pagina komen, met hierin eigenlijk alle opties om te zoeken naar de juiste resultaten. Ook hebben we het vandaag over onze leerdoelen gehad met Sanne, in het kort kwam het erop neer dat het samenwerken goed ging, het experimenteren is nog niet aan de pas gekomen en deadlines halen ook nog niet.

Het plan is om twee versies uit te werken om te testen: een met een AI chatbot en een met vragen aan de hand van de filters die we handmatig instellen.

### dinsdag

Om te experimenteren heb ik besloten om gebruik te maken van custom variables in CSS voor de kleur, ik wil een light/darkmode maken die werkt aan de hand van een checkbox input. Mijn idee is om de kleuren die we willen gebruiken allemaal in variables te zetten en vervolgens de light-dark() functie in css te gebruiken om met een input te switchen tussen deze kleuren, ik wil dat op deze manier doen:
```
:root {
    /* colors */
    --color-light: #fff;
    --color-dark: #353535;

    /* light-dark colors */
    --color-main: light-dark(var(--color-light), var(--color-dark));
    --color-secondary: light-dark(var(--color-dark), var(--color-light));

    /* light/dark mode logic */
    :has([value=theme]:checked) {
        color-scheme: dark;
    }

    :has([value=theme]:not(:checked)) {
        color-scheme: light;
    }
}
```

De code word dan aangestuurd door een `<input type="checkbox" value="theme">` wanneer deze uit staat gebruikt de css color-scheme: light, waardoor de variabele `--color-main` wit is en als de checkbox aan staat is het andersom.

Het gebruik van variabelen op deze manier heb ik een keer voorbij zien komen in een youtube video van 

### woensdag

Woensdag bleek het toch wel erg lastig om twee versies uit te werken om mee te testen dus we hebben tijdens een overleg besloten om ons toch volledig te focussen op het AI idee

** code reviews feedback **

Mijn code is heel weinig nog, maar wat ik heb ziet er goed uit en ik heb een goed plan. We moeten code conventies afspreken en handhaven.

## donderdag

** visual review feedback **

We moeten meer doen

betere taakverdeling

idee goed uitwerken voor test en daarna itereren

## week 3

Deze week hebben we gekozen voor een split tussen de chat en het filter voor het design hebben Annika en ik een taakverdeling gemaakt: Annika doet de kaartjes en het grid voor de kaartjes. De layout, chat en filters waren voor mij om op te lossen. Hieronder is een Me-Fi schets van hoe het er uiteindelijk uit moet komen te zien:

<img width="819" alt="image" src="https://github.com/user-attachments/assets/6abcaf77-c47f-4bc4-80a7-be10dd5e2861" />

Mijn plan voor de layout was als volgt: 

<img width="890" alt="image" src="https://github.com/user-attachments/assets/7bf148a2-a3fd-47e1-bf94-05d0901da9cc" />

Vervolgens heb ik in de dagen deze week ervoor gezorgd dat de layout klopt en dat de filter en chat open en dicht konden

** openklappen van de chat ** Dit heb ik gedaan met een stukje JS, als je op de knop open chat klikt voegt de javascript een class="open" toe aan de section met de grid erop. Hierdoor kon ik de chat onder de filter verplaatsen wanneer die open staat en neemt zowel de chat als de filter de hele breedte in als ze open staan op mobile. De desktop versie was niet ingewikkeld om te maken met grid, omdat de layout hetzelfde bleef. 

Aan het einde van de week toen Annika en ik gingen mergen ontstonden er natuurlijk een hoop conflicten, omdat we in hetzelfe bestand aan het werken waren. Dat heeft veel tijd gekost en achteraf hadden we veel beter twee CSS bestanden kunnen maken om zo een merge conflict te vermijden.


## week 4

Ik heb deze week code geschreven om de submit button weg te halen in de filters, in JS heb ik een eventlistener gemaakt voor alle inputs die kijkt of een input checked is en als dat zo is voegt die een p element toe boven doe zoekresultaten die laat zien welke filters er actief zijn.

** Feedback op code **

Tijdens de code feedback deze week had ik het met Declan over het toepassen van de filters, ik had net hiervoor de code geschreven om de p elementen toe te voegen. Toen ik die liet zien kwam ik tot de conclusie dat ik ze niet uit kan zetten via het P element en dat elke keer als een filter word aangeklikt dat de pagina herlaad, waardoor de filters weer inklappen. Declan verwees me toen naar code die hij eerder heeft geschreven om lazy loading toe te voegen op de resultaten. De front-end haalt dan elke keer bij nieuwe filters de zoekresultaten op en vervangt die voor de oude resultaten. Ook stelde hij voor om twee formulieren te maken, zodat die automatisch aan gaan wanneer de URL filters bevat. Dit is de code die ik uiteindelijk samen met Declan heb gemaakt:

```
// Stap 1: Zoekformulieren updaten bij verandering
document.querySelector('.searchFilter').addEventListener('change', (e) => {
    const formState = new FormData(e.currentTarget)
    const searchParams = (new URLSearchParams(formState)).toString()
    const newUrl = window.location.pathname + '?' + searchParams
    history.replaceState(null, '', newUrl)

    fetch(newUrl)
        .then(res => res.text())
        .then(html => {
            const parser = new DOMParser()
            const doc = parser.parseFromString(html, 'text/html')

            const resultsList = doc.querySelector('#resultsAndFilters')
            document.querySelector('#resultsAndFilters').replaceWith(resultsList)
        })
})
```

Ik krijg van de server de resultaten binnen, plus een ingevoerd formulier met alle actieve filters waarvan ik alleen de actieve filters laat zien met CSS. De Eventlistener die luistert naar het fomulier om de data te updaten, staat nu uit voor het nieuwe formulier dat is toegevoegd. Hierdoor kun je de filters maar 1 keer uitzetten en als de data update werkt het niet meer, dat is natuurlijk niet fijn voor gebruikers. Daarom heb ik met chatGPT nagedacht over oplossingen en zijn we uiteindelijk samen op deze eventlistener op de body uitgekomen die nieuwe eventlisteners aanmaakt voor de toegevoegde checkboxen:

```
// Stap 2: Event delegation voor #activeFilters → checkbox deselectie in .searchFilter
document.body.addEventListener('change', (e) => {
    if (e.target.closest('#activeFilters')) {
        const name = e.target.name
        const value = e.target.value
        const checkBox = document.querySelector(`.searchFilter [name="${name}"][value="${value}"]`)
        if (checkBox) {
            checkBox.checked = false
            const event = new Event('change', { bubbles: true })
            checkBox.dispatchEvent(event)
        }
    }
})
```

** design feedback **

Tijdens de design feedback heb ik niet echt feedback op het design gekregen, we hebben het vooral gehad over opdrachtgevers.

Ook zijn we deze week weer gaan zitten denken over een nieuw design, omdat we van Ronald te horen kregen dat het toch niet precies was waar hij naar op zoek was. Uiteindelijk zijn we geëindigd op onderstaand design:

<img width="879" alt="image" src="https://github.com/user-attachments/assets/a7c28efc-65c5-44c5-a775-28df5f9be677" />


## week 5

In de laatste week ben ik begonnen met het ombouwen van de layout naar het nieuwe design, ik vond de nieuwe grid layout lastig dus ben naar Cyd gegaan voor hulp met de grid. Uiteindelijk kwamen we eruit met zn tweeën hoe ik zonder het aanpassen van de volgorde in HTML een grid kon gebruiken dat werkte op mobile en desktop. Het klinkt misschien niet zo bijzonder maar dit heeft mijn ogen geopend, want ik zou normaal JS gebruiken om zo'n probleem op te lossen en dit is een veel nettere oplossing vind ik.

Ook ben ik bezig geweest met het ster icoontje bij de chat, die staat namelijk buiten het parentElement die een overflow hidden heeft wanneer de chat dicht is, waardoor het icoontje half werd afgesneden. Ik dacht dat dit niet op te lossen was maar blijkbaar kun je gewoon `overflow: visible;` doen op het icoon en dan kan die erbuiten staan. Dit is ook een soort openbaring geweest die mijn leven een stuk makkelijker heeft gemaakt. 

Op de laatste dag voor de oplevering heb ik Vivanne geholpen met het opslaan van de kaartjes, ik zat rond te kijken op de site en toen viel het me op dat we opgeslagen id's in localStorage opslaan en die vervolgens in de link plakken, bijvoorbeeld zo: /saved?ids=13,35,132/. Ik vond dat een lelijke oplossing om dat te doen. Ik ben toen naar Declan gegaan om te vragen of hij het met me eens was, want ik wilde niet onnodig tijd verspillen zo laat in het project en hij zei dat het inderdaad beter via cookies kon. Toen heb ik samen met Vivanne de nieuwe code geschreven, zodat ze begreep wat er gebeurde en misschien iets kon leren van de manier hoe ik zo'n probleem oplos. Uiteindelijk was de oplossing simpel:

1. check met een Eventlisener op de opslaan knop of een item al opgeslagen is
2. haal het id dan of in of uit de array, afhankelijk van of die er al in stond
3. in de backend halen we de data uit de cookies en laden we de juiste kaarten in

Als laatste heb ik het `details` element wat de filters bevatte vervangen door een div met een checkbox om op die manier een animatie toe te voegen aan het openen en dichtgaan van de filters, ik heb meerdere keren geprobeerd om het met een details element te doen, maar dat is zo goed als onmogelijk en dit was een makkelijke oplossing. Ik ben niet helemaal tevreden over deze keuze, omdat ik niet het beste HTML element heb gebruikt, maar ik denk dat het voor visueel wel veel beter is dat er een mooie animatie op de filter zit.


## reflectie

Ik ben super tevreden over de hele meesterproef, het begon allemaal wat stroefjes met Ronald en het begrijpen van de case. Toen we het eenmaal doorhadden zijn we uiteindelijk heel lang bezig geweest met het bedenken van een idee, achteraf vond ik het iets te lang want ik heb ongeveer de helft van het project niet gecodeerd. Dat komt achteraf denk ik, omdat we te veel rekening hebben gehouden met wat docenten en Ronald zeiden, waardoor we best lang geen keuze konden maken over wat nu de beste oplossing was. 

Uiteindelijk zijn we begonnen met het maken van een prototype, wat opzich best snel ging, alleen hadden we achteraf niet met de twee front-enders samen moeten werken in hetzelfde bestand vanwege merge conflicten. Elke keer wanneer we feedback kregen werden er aanpassingen gemaakt aan het ontwerp, waardoor we maar één keer een uitgewerkt concept hebben gemaakt wat op het einde was. Ik denk dat dit een vrij normale workflow is, alleen ik had het niet van tevoren verwacht, wat best wel frustratie heeft opgeleverd.

Ik heb super veel geleerd over werken met een opdrachtgever, omdat ik dat nog nooit eerder gedaan had. Ik wist bijvoorbeeld niet dat je er best tegenin kon gaan, ook was dat soms best lastig om te doen en dat is zeker een verbeterpunt voor in de toekomst. Gelukkig vond Ronald wel dat wij heel professioneel met hem zijn omgegaan en was hij uiteindelijk super tevreden met het eindproduct.

Het samenwerken van de groep ging op zich best soepel. We hebben aan het begin van het project een duidelijke scheiding gemaakt tussen front-end en back-end, waardoor iedereen redelijk wist wat die moest doen. Het feit dat we een pagina hadden met twee front-enders maakte het wel lastig om samen te werken, maar Annika en ik hebben veel overlegd en gecheckt bij elkaar, waardoor we er prima doorheen kwamen. Het enige samenwerken wat ik beter vond kunnen was tussen front-end en back-end, vaak werkte we heel los van elkaar en nam de back-end het voor touw. Bijvoorbeeld bij de detailpagina in de chat kreeg ik te horen dat het klaar was en dat ik kon beginnen, zonder dat er van tevoren iets van communicatie was over hoe de html structuur voor ons het beste was geweest, waardoor er soms twee keer een html structuur is gemaakt. Gelukkig is dat totaal niet een groot probleem en in totaal viel het super erg mee.


### conclusie

De meesterproef is super leerzaam geweest. Ik heb veel geleerd over werken met opdrachtgevers en dat dat in de praktijk nooit erg soepel werkt. We hebben een hele leuke case gekregen, wel was er veel tijd nodig om de data te begrijpen, maar toen het kwartje eenmaal viel kwam het allemaal heel mooi samen en ik ben super trots op het eindresultaat. Ook vind ik dat de begeleiding van de docenten goed geregeld is: we kregen voor het grootste deel van het project vrijheid en af en toe was er tijd voor vragen als we die hadden en een keer in de week kregen we van Sanne hulp om hoe we het beste met Ronald om konden gaan en hoe we langs andere problemen konden komen. Het proces was heel leerzaam en terwijl we zo veel nieuwe dingen aan het leren en proberen waren hebben we ook een heel mooi eindresultaat bereikt en daar ben ik super trots op.

### leerdoelen reflectie

Samenwerken

Ik vind dat het samenwerken goed is gegaan, ik ben wanneer ik even niets te doen had vaak naar iemand uit het groepje gegaan om te kijken waar ze me bezig waren en als ik merkte dat iemand ergens moeite mee had heb ik ze geholpen met het probleem. Hierboven heb ik een voorbeeld genoemd met Vivanne met het opslaan, maar ik heb bijvoorbeeld ook Annika geholpen met het begrijpen van subgrid. Op dit leerdoel vind ik dat ik zeker vooruit ben gegaan en ik ben trots op dat het me gelukt is.


Punctualiteit

Ik denk dat dit het leerdoel is waar ik het minste in vooruit ben gegaan. Ik heb vanaf het moment dat we echt designs gingen uitwerken in grote lijnen deadlines gezet, maar vaak voordat ik iets af kon maken veranderde het plan weer, waardoor ik iets anders kon doen. Ik denk dat ik in totaal twee keer een deadline gehaald heb, ik had achteraf kleinere deadlines moeten zetten of dingen voor aan het einde van de dag moeten bedenken. Soms deed ik dat ook, maar ik heb dat niet echt bijgehouden.


Experimenteren

Ik heb een aantal nieuwe dingen gedaan die ik nooit eerder heb gedaan:

1. light-dark functie in css
2. subgrid functie in css
3. lazy loading
4. cookies gebruiken

Dit is niet een super grote lijst, omdat we eigenlijk pas de laatste week ver genoeg waren om te experimenteren met nieuwe dingen. Achteraf vind ik het zonde, maar ik realiseerde me wel in de laatste week dat ik gelukkig altijd nog nieuwe dingen kan proberen in mijn vrije tijd.