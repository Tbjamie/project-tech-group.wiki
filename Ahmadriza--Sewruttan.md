# Proces verslag


# Week 3

Deze week ben ik bezig geweest met het onderwerp “formulieren” en de opdrachten ervan gemaakt . En daarnaast heb ik ook de verdieping stof bestudeert en deels gemaakt van het animeren in de frontend. Ik heb geleerd hoe je met de data api contact kunt maken en een GET request en POST request kunt doen. Hierbij was het belangrijk om eerst goed de JSON bestand te bestuderen omdat je dan makkelijk de data kunt opvragen die je zou willen.

Om de data op te slaan en in ons geval de data voor het aanmaken van de gebruiker moest je een POST request doen via de API. Wij hadden al code gemaakt met html en css voor het formulier dus het enige wat er bij moest was de JS. En in de JS geef je aan welke elementen gemanipuleerd moet worden in een functie, vervolgens maak je een object met de gebruikersgegevens bijv. Username, password etc, vervolgens maak je een Fetch request naar de API met de POST methode en hier maak je ook weer gebruik van de .then en .catch, en als laatst voeg je een event listener toe aan het formulier om de functie uit te voeren wanneer er op de knop word geklikt.

**Leermomenten:**

* Goed kijken naar het JSON bestand om zo de juiste data aan te spreken
* In de API als je een POST request stuurt de code in de juiste formaat te schrijven
* .then en .catch gebruiken bij een foutmelding of als het succesvol is gegaan


# Week 4
### Oriënteren en begrijpen: 
Deze week ben ik alvast bezig geweest met het bouwen van mijn future. Ik was bezig met het filter gedeelte. Hiervoor had ik eerst uitgezocht wat voor filters er allemaal zijn en welke filters handig zijn voor mijn future.

### Verbeelden en conceptualiseren: 
De volgende stap was om een eerste schets te maken hoe ik de filter wil hebben qua lay-out en structuur dus hiervoor had ik in XD een schets gemaakt.

### Prototypen en uitwerken: 
 Als eerst ben ik begonnen met basic html en css te schrijven. Denk hierbij aan: Sections, Articles, H1, H2.., P, Buttons etc. Daarna had ik voor mijn filter een range slider gemaakt voor de leeftijd categorie en buttons voor de genres. 


### Evalueren: 
Na het maken van mijn 1e versie vroeg ik feedback aan een van mijn teamgenoten. Uit het feedback kwam naar voren dat het beter is om de leeftijdscategorie met buttons te maken en de taal en genres met een dropdown te maken omdat we in de API veel genres en landen hebben.

Wat is allemaal gelukt deze week:
* 1e versie te maken van mijn future
* Onderzoek gedaan naar de mogelijkheden voor het filteren
* Feedback gevraagd en deels al verwerkt



# Week 5
### Oriënteren en begrijpen: 
Deze week was ik bezig om de data op te halen van het json bestand en toe te passen in mijn filters (genre en taal). Hiervoor ging ik eerst het json bestand bestuderen en kijken welke data ik nodig heb en hoe deze gestructureerd was zodat ik het later juist kon aanroepen in mijn JS.

### Verbeelden en conceptualiseren:
Nu ik de data goed had bestudeerd kon ik in XD een schets maken hoe ik de structuur en lay-out eruit wil laten zien. 

### Prototypen en uitwerken: 
Na ik het bestand goed bestudeerd had en een eerste schets had gemaakt kon ik nu in mijn JS file de code schrijven. Eerst had ik een fetch functie aangemaakt die connectie maakt met de json bestand. Daarna de code geschreven dat ik de genres in mijn dropdown wil hebben. Vervolgens had ik de dropdown gemanipuleerd en daar een VAR van gemaakt om deze later aan te roepen. Nu ik een stukje verder was gekomen met het schrijven van de code liep ik ergens tegen aan namelijk: de data was zichtbaar maar het was niet in mijn dropdown dus iets was in de code niet goed gegaan. Na een paar keer proberen om het probleem zelf op te lossen vroeg ik een van mijn teamgenoten om hulp en hij legde mij uit wat ik verkeerd had gedaan namelijk: dat ik in mijn html de articles niet hoeft te maken en ik het kan aanmaken in mijn JS, verder had ik een createElement moeten maken voor de "option" om het in de dropdown te laten zien.


### Evalueren:
Nu ik al een eindje verder was ging ik tussendoor aan een van mijn teamgenoten vragen om feedback. Uit het feedback kwam naar voren dat ik voor de taal een API kan zoeken of ook een JSON bestand zodat ik het op hetzelfde manier kan gebruiken als de genre JSON bestand.


# Week 6
### Oriënteren en begrijpen: 
Deze week was ik bezig om de data van de gefilterde users alvast een lay-out te geven en het te laten zien met JS via fetch. Hiervoor had ik eerst naar verschillende voorbeelden gekeken hoe andere soortgelijke apps/sites het doen zodat ik inspiratie had gekregen en vanuit daar verder kon gaan.

### Verbeelden en conceptualiseren:
Nu ik de data goed had bestudeerd kon ik in XD een schets maken hoe ik de structuur en lay-out eruit wil laten zien. 

### Prototypen en uitwerken: 
Na ik een schets had gemaakt kon ik het nu coderen. Eerst was ik begonnen met het maken van een test JSON bestand met een paar elementen omdat de database nog niet klaar was. Vervolgens had ik met fetch voor de 3e section (aanbevolen users) code geschreven. Hier had ik een VAR gemaakt die verwijst naar de Article en een VAR username die word aangemaakt in de h3. Vervolgens een VAR voor de username.innerText die pakt het element van het JSON bestand die ik had gemaakt en laat het weergeven in de html. vervolgens deze code geschreven     matchSection.append(userArticle) userArticle.append(username) dat het word weergeven in de juiste section die ik eerder had aangemaakt in een VAR. vervolgens heb ik 2x bij een "<p>" hetzelfde gedaan dus de data van het JSON bestand gehaald. bij 1 "<p>" en 1 <button> heb ik een innerText gebruikt om eigen tekst ook naar voren te brengen bijv. voor de button een "Add friend" tekst.

### Evalueren:
Nu ik al een eindje verder was ging ik tussendoor aan een van mijn teamgenoten vragen om feedback. Uit het feedback kwam naar voren dat ik de structuur en lay-out kon aanpassen met JS en CSS. Dus de User naam boven vervolgens daaronder "Match based on" en dan de gekozen filters zodat de gebruiker ook een overzicht heeft wat hij had gekozen.

