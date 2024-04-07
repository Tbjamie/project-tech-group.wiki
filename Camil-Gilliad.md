# Opwarmen 
Dit waren de opdrachten die ik heb gemaakt om het geheugen weer even op te frissen:
Variabelen (Les 1)
Datatypen (Les 1)
Logica (Les 1)
Arrays (Les 1)
Functies (Les 3)
Objecten (Les 3)
Loops (Les 3)
Import/Export (Les 3)
JSON-notatie & -bestanden (Les 4)
Fetch Web API & lokaal JSON bestand (Les 4)
Promise afhandelen met .then() (Les 4)
Fetch in Async functie met await (Les 4)


# week 1 
## Wat heb ik gedaan?
Week 1 was een weer waarin ik veel heb georiënteerd. We begonnen de week met wat opdrachten om het geheugen even op te frissen.
 opdrachten die ik heb uitgevoerd deze week:
fetch data ophalen.
formulier maken. 


# week 2 (oriënteren en begrijpen)
Tijdens week 2 heb ik me verder verdiept in de fetch functie en hebben ik de formulieren die we hebben moeten maken( inloggen en registeren).
werken gemaakt. Dit was een opdracht om ons kennis te laten maken met de GET en POST functies in javascript.
## Wat is Get en wat is Post?

GET is als je data van de server wil halen, zoals bijvoorbeeld een lijst van gebruikers of wat info over een product. Je vraagt als het ware om data die  op een server staat.

Post gebruik je om data naar een server te sturen dus wanneer je bijvoorbeeld een contact formulier invult of je account registreert op een platform. 

Dit heb ik geoefend doormiddel van de login en registratie werkend te maken met een database die door Ivo is opgesteld.

## De database van Ivo installeren
Het database installeren was iets dat voor velen iets heel nieuws was. We moesten voor het eerst aan de slag met de terminal en daar verschillende dingen installeren zoals NPM en NODE JS. 
# Week 3
In week 3 zijn we verder gegaan met het oefenen met formulieren en met GET en POST. Tijdens deze week hebben we geleerd hoe we gebruik moeten maken van een API.

De eerste opdracht die we hadden voor de API was het ophalen van de data. Nadat dat was gelukt moesten we met een pre made loadingscreen ervoor zorgen dat die zichtbaar was wanneer de data nog niet compleet was. ingeladen. 

# Week 4 
## oriënteren en begrijpen 
Week 4 zijn we begonnen met de eindopdracht.
Als eerste hebben we ons georiënteerd op de opdracht. De opdracht was dat we een matching site moeten maken die aan bepaalde criteria voldoet:
-filteren
-sorteren 
-inloggen
-registreren
Nu was het aan ons de opdracht om ideeën te brainstormen.
Het uiteindelijke idee is GameSphere geworden. GameSphere wordt een app waarin mensen van 18-35 jaar opzoek kunnen gaan naar hun perfecte game. Het punt van Gamesphere is dat de gebruiker op 1 platform alle games die er zijn kan bekijken en de mogelijkheid heeft om nieuwe mensen te ontmoeten met de zelfde passie als hen. 
Doordat GameSphere er is kan de hoeft de gebruiker niet meer van de een naar de andere store om verschillende games te bezichtigen. 
GameSphere zal ook een Forum functie hebben waar de gebruiker vragen, ideeën en andere inzichten kan delen met anderen. 

## De designs voor GameSphere 

 
<img width="1194" alt="designsGameShpere" src="https://github.com/Tbjamie/project-tech-group/assets/74916509/bfea8bda-738f-40f3-8b59-bba0328542e6">

# Week 5
Tijdens week 5 hebben.
we een teamverdeling gemaakt voor wie welke pagina's van de website/app maakt. 
Ik heb de discover pagina toegewezen gekregen en de detailpagina van de games.


<img width="325" alt="discoverdesign" src="https://github.com/Tbjamie/project-tech-group/assets/74916509/0a432a70-d313-46b8-8752-537544bee3f9">

Ik heb deze pagina als eerste gemaakt in HTML CSS met enkel statische data. 
We hadden op dat moment nog geen database of api waar ik die data uit moest halen.
**Dit viel onder de competentie prototype en uitwerken**
Toen ik daar klaar me was ben ik verder gegaan met het verdiepen in de mogelijk beschikbare API's. 
Uiteindelijk zijn we er achter gekomen dat er niet echt een API's openbaar beschikbaar was die wij konden gebruiken in het project. 
Na nog wat onderzoek hebben we besloten om zelf samen met Sander een API te maken in een JSON bestand.
<img width="900" alt="json" src="https://github.com/Tbjamie/project-tech-group/assets/74916509/85e0e9f8-1ca8-4b09-aa1a-9829dd43ef74">

We hebben per game bepaald welke data we wilde hebben. We hebben er bijvoorbeeld voor gekozen om handmatig de afbeeldingen van de games in een mapje te stoppen net zoals het logo van de launcher waar de game beschikbaar is. Door dit zo te doen is het later makkelijker om de afbeeldingen bij de games te zetten. Dit kunnen we later namelijk doen door in de javascript wanneer we een Image maken de src de waarder van de afbeelding te geven. 

vervolgens heb ik ervoor gezorgd dat de data die in de JSON staan wordt getoond en dat hij voor elk object een article aanmaakt op de pagina. Ik heb gekozen om een article te gebruiken om dat die overzichtelijk en in mijn opinie makkelijker aan te passen i.p.v. LI items en UL's. 

<img width="495" alt="arcitle" src="https://github.com/Tbjamie/project-tech-group/assets/74916509/35bd6031-42bd-4bed-bd79-98e905c3d420">

Ik heb hier een Foreach aangemaakt in de fetch functie. Dus dat betekend dat hij voor elk object in de JSON de volgende elementen aanmaakt. 
- a hier kan ik de gebruiker doorverwijzen naar een andere pagina wanneer er op wordt geklikt
- article
- h3 voor de titel van de game
- img (waarvan hij vervolgens het pad van de src aanpast) 
 Dit was het resultaat hiervan.

<img width="356" alt="discover" src="https://github.com/Tbjamie/project-tech-group/assets/74916509/d0091624-7e3e-4c58-9c1e-faf0e662ce53">

Aan het einde van week5 ben ik gaan kijken naar een mogelijke oplossing voor de filterfunctie die wij in de app willen verwerken.
De filterfuncie moet voldoen aan de volgende voorwaarden.
-filteren op genre
- actieve filters kunnen zien op de pagina
- meerder filters tegelijk kunnen selecteren 
- filters kunnen verwijderen

# Week 6 
## Het bouwen van de filterfunctie
Dit is de week dat ik ben begonnen met het maken van de filterfunctie, ik ben me als eerste gaan focussen op het filteren op 1 genre zodat ik dat later kan aanpassen dat het mogelijk is om meerder filters tegelijkertijd te activeren. 

ik ben de games gaan filteren op genre om dit voor elkaar te krijgen moest ik alle genres in een array zetten en die vervolgens loggen zodat ik kon zien welke genres er allemaal waren. Hier stuitte ik op het volgende probleem: De genre van alle games werden gelogd maar ook dubbel waardoor er veelste veel genres te zien waren.
Hier moest ik een work around voor maken en dit heb ik uiteindelijk zo gedaan:

<img width="716" alt="genrefix" src="https://github.com/Tbjamie/project-tech-group/assets/74916509/b6b331f0-12f8-4ca5-9648-d1619592f351">


Vervolgens heb ik ervoor gezorgd dat er voor ieder genre een button wordt gemaakt in het filtermenu. 
Daarna was het de opdracht om de buttons klikbaar te maken. Dit heb ik zo gedaan: 


<img width="975" alt="buttonstech" src="https://github.com/Tbjamie/project-tech-group/assets/74916509/c2ace536-8980-4a39-b557-96a00fdfa971">



Wanneer een gebruiker op een genreknop klikt, activeert dat een JavaScript-functie die specifiek is ontworpen om de games te filteren op basis van het geselecteerde genre. Deze functie doorloopt alle game-elementen in de JSON en controleert of elk element overeenkomt met het gewenste genre. Als een game overeenkomt met het genre, wordt de CSS-eigenschap `display` ingesteld op `block`, waardoor het zichtbaar wordt voor de gebruiker. Aan de andere kant, als een game niet overeenkomt met het genre, wordt de `display` eigenschap ingesteld op `none`, waardoor het verborgen wordt voor de gebruiker.

Het gebruik van `display: none` zorgt ervoor dat de verborgen games geen ruimte in beslag nemen op de pagina. Op deze manier worden alleen de games weergegeven die relevant zijn voor het geselecteerde genre.


Als extra functie heb ik toegevoegd dat wanneer er op een button van het genre buiten het filtermenu wordt geklikt de filter wordt ge- deselecteerd. 

<img width="747" alt="filterremove" src="https://github.com/Tbjamie/project-tech-group/assets/74916509/ddd297e8-ddb0-495f-9ff7-5805baf098d9">


# Week 7
## De detail-pagina
In deze week heb ik me gefocust op de detailpagina van de games. 
We hadden hier nog geen design voor gemaakt dus heb ik dit een beetje vanuit de losse pols in elkaar gezet. Op de detail pagina hoefte niet heel veel te worden getoond, alleen de volgende punten:
- Image van de game 
- de ontwikkelaar/developer
- het genre
- een text die de game omschrijft/ about sectie

Omdat ik al de filter functie en de discoverpagina had gemaakt was dit best wel makkelijk. Dit komt natuurlijk door de eerdere kennis die ik toen had opgedaan. Ik ben hier weer aan de slag gegaan met de fetch functie in JavaScript. 
 
<img width="848" alt="fetch" src="https://github.com/Tbjamie/project-tech-group/assets/74916509/85542df9-209e-47c4-ad35-6f5e77ac3304">
 

Ik heb alle elementen in de HTML een ID gegeven zodat ik die makkelijk kan ophalen in de javascript met de document.getElementById functie. 

Vervolgens kan ik de waarde die bij elk id staat aanpassen naar een waarde die in de database/JSON staat.


<img width="375" alt="detailpage" src="https://github.com/Tbjamie/project-tech-group/assets/74916509/a20459a0-715c-44fa-b870-4d650c70df25">

Met wat css styling is dit het eindresultaat geworden. 

Naast het maken van de detail pagina heb ik ook nog wat kleine tweaks gemaakt bij andere elementen in het project zoals bijvoorbeeld een active class toevoegen en verwijderen op het icoontje in de navigatiebalk. 

<img width="369" alt="nav" src="https://github.com/Tbjamie/project-tech-group/assets/74916509/1523150b-c30b-48d2-9b4e-2ce65cc0712e">


<img width="691" alt="navjs" src="https://github.com/Tbjamie/project-tech-group/assets/74916509/b989e3fd-ddbb-48fb-85e5-c10b8d21d1f1">


# Week 8
In week 8 was het thema vooral optimaliseren en schoonmaken. Deze week heb ik vooral de code van verschillende css bestanden in 1 css bestand gestopt. Dit heb ik gedaan op een hele simpele manier door de main van iedere pagina een id te geven en die vervolgens aan te spreken in het css bestand. Door van iedere pagina eerst de main id te benoemen zijn er bijna geen conflicten tijdens het samenvoegen van de css-code. 

<img width="676" alt="idmain" src="https://github.com/Tbjamie/project-tech-group/assets/74916509/2c52d0a8-3d5c-4a2d-81c2-3077a64c5cda">

