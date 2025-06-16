## 📅 Week 1 - Project start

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

### 🔍 Voorbereiding

Op maandag zijn we gestart met het brainstormen over het project en uitvogelen wat nou echt belangrijk is tijdens het project. Zo hebben we ook onze leerdoelen naast elkaar neergezet om te kijken wat een beetje de rollen zouden zijn. Hieruit kwam het volgende:

- Dante: Backend
- Ik: Backend (en als nodig helpen bij frontend)
- Annika: frontend
- Lorenzo: frontend

Vervolgens hebben we (ook door mijn leerdoelen: lees meer op mijn weekly nerd website) een Trello board aangemaakt met als eerste lijstje een vragenlijst die we konden gaan stellen aan Ronald, voor als hij dinsdag zou langskomen. 

screenshot trello (lijst was scrollbaar dus we hadden meer vragen):

<img width="296" alt="Scherm­afbeelding 2025-06-16 om 11 24 45" src="https://github.com/user-attachments/assets/0e111a04-e595-4d08-bdeb-4c00306443fc" />

Na het gesprek op dinsdag met Ronald kregen we een veel beter beeld van wat het project precies moest worden. Ons idee om een zoekfunctie als centraal onderdeel van de site te maken viel goed in de smaak. Dat gaf ons energie om direct verder te denken. We gingen aan de slag met brainstormen over de inhoud en vorm van de site. Daaruit kwam uiteindelijk onze design challenge voort.

<img width="488" alt="Scherm­afbeelding 2025-06-16 om 11 34 31" src="https://github.com/user-attachments/assets/3170ee69-8713-4747-a6ac-589719a3f595" />

![IMG_3468 normaal](https://github.com/user-attachments/assets/0c697f86-1b19-4b78-94a8-e7cac46ed466)

Hier de aantekeningen van de meeting:

Meeting Ronald
Dinsdag 13/05/25
—————————————————————————————

Doelgroep specificeren
Wat wil deze persoon?

- Beroepstaken -> belangrijk voor wanneer je bij een bedrijf werkt ivm taakverdeling
- Beroepsproducten -> consumenten product. Komt voor uit beroepstaken
- Beroepstaken worden verdeeld door een team

Hoe zit het met de data indeling?
- Kunnen we bij een beroepsproduct een beroepstaak definiëren? 
- Beroepstaken is een hele lange lijst: en zou toepasbaar kunnen zijn op elk product evt… omweg?

Geen lijst van dingen! 

Het moet een soort gesprek worden met het systeem het moment dat de optie lijst te lang is. -> conversatie!!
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

Huisstijl 
- Monopoly huisstijl??
- Beetje kleuren van cmd misschien overnemen
- Kleur categorieën
- Vrij in 

- Des te simpeler des te krachtiger

Afspraak voor volgende week

Eerst vakgebied -> dan beroepstaak 


### 🎨 Ontwerp

Met het eerste ontwerp bieden we zowel een zoekbalk als een vragenlijst aan, zodat elke gebruiker op een manier die bij hen past door de informatie kan navigeren.

Zie de figma borden hieronder:

<img width="971" alt="Scherm­afbeelding 2025-06-16 om 11 37 59" src="https://github.com/user-attachments/assets/698fd6bd-b672-478e-bb4f-984cbd15e004" />

Terwijl we wel nog aan het ontwerpen waren merkte ik dat we alsnog wat miscommunicatie hadden over de flow van het project en hoe de logica van de schermen en achterkant nou in elkaar zou zitten. Daarom heb ik (een eerste versie van) een flowchart gemaakt om die logica even op te lossen.

<img width="990" alt="Scherm­afbeelding 2025-06-16 om 11 39 12" src="https://github.com/user-attachments/assets/e2678404-0bb3-4d9e-85ad-dd54d60f322a" />

### ⌨️ Voorbeeldcode

Ook had ik alvast voor het idee uitgedacht hoe deze vragenlijst gebaseerd op de antwoorden zou gaan werken in de achterkant. Hier kwamen de volgende json uit na wat tabellen te hebben gemaakt. Dit waren er heel veel, vanwege alle versies dus ik daarom een foto:

<img width="1312" alt="Scherm­afbeelding 2025-06-16 om 12 11 11" src="https://github.com/user-attachments/assets/f51e890c-0f27-4a93-88c3-f34ce0557933" />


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



### Voortgang
- [Voortgang geboekt in week 2]

### 🗣️ Feedback
- [Feedback ontvangen en verwerkt]

---

## 📅 Week 3 — wat heb ik hier gedaan geen idee
### Onderzoek
- [Onderzoek uitgevoerd in week 3]

### Ontwerp
- [Ontwerpaspecten besproken of uitgewerkt]

### Voortgang
- [Voortgang geboekt in week 3]

---

## 📅 Week 4 — kldajfldajf
### 🎯 Afronding
- [Samenvatting van de afrondingsfase]

### Voortgang
- [Voortgang geboekt in week 4]

### 🗣️ Feedback
- [Feedback ontvangen en verwerkt]

---

## 📅 Week 5 — Afronding, evaluatie en toekomstideeën
### Voortgang
- [Voortgang geboekt in week 5]

### 🌱 Toekomstplannen
- [Plannen voor doorontwikkeling of vervolgprojecten]

---
