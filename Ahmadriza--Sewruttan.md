# Proces verslag


# Week 3

Deze week ben ik bezig geweest met het onderwerp “formulieren” en de opdrachten ervan gemaakt . En daarnaast heb ik ook de verdieping stof bestudeert en deels gemaakt van het animeren in de frontend. Ik heb geleerd hoe je met de data api contact kunt maken en een GET request en POST request kunt doen. Hierbij was het belangrijk om eerst goed de JSON bestand te bestuderen omdat je dan makkelijk de data kunt opvragen die je zou willen.

Om de data op te slaan en in ons geval de data voor het aanmaken van de gebruiker moest je een POST request doen via de API. Wij hadden al code gemaakt met html en css voor het formulier dus het enige wat er bij moest was de JS. En in de JS geef je aan welke elementen gemanipuleerd moet worden in een functie, vervolgens maak je een object met de gebruikersgegevens bijv. Username, password etc, vervolgens maak je een Fetch request naar de API met de POST methode en hier maak je ook weer gebruik van de .then en .catch, en als laatst voeg je een event listener toe aan het formulier om de functie uit te voeren wanneer er op de knop word geklikt.

**Leermomenten:**

* Goed kijken naar het JSON bestand om zo de juiste data aan te spreken
* In de API als je een POST request stuurt de code in de juiste formaat te schrijven
* .then en .catch gebruiken bij een foutmelding of als het succesvol is gegaan


## **Week 4**

Deze week ben ik alvast bezig geweest met het bouwen van mijn future. Hiervoor ben ik begonnen met basic html en css te schrijven. Ik was bezig met het filter gedeelte. Hiervoor had ik eerst uitgezocht wat voor filters er allemaal zijn en welke filters handig zijn voor mijn future. Als eerst had ik een range slider gemaakt voor de leeftijd categorie en buttons voor de genres. Na het maken van mijn 1e versie vroeg ik feedback aan een van mijn teamgenoten. Uit het feedback kwam naar voren dat het beter is om de leeftijdscategorie met buttons te maken en de taal en genres met een dropdown te maken omdat we in de API veel genres en landen hebben.

Wat is allemaal gelukt deze week:
* 1e versie te maken van mijn future
* Onderzoek gedaan naar de mogelijkheden voor het filteren
* Feedback gevraagd en deels al verwerkt


# **Week 5**
* Oriënteren en begrijpen: Deze week was ik bezig om de data op te halen van het json bestand en toe te passen in mijn filters (genre en taal). Hiervoor ging ik eerst het json bestand bestuderen en kijken welke data ik nodig heb en hoe deze gestructureerd was zodat ik het later juist kon aanroepen in mijn JS.

* Prototypen en uitwerken: Na ik het bestand goed bestudeerd had kon ik nu in mijn JS file de code schrijven. Eerst had ik een fetch functie aangemaakt die connectie maakt met de json bestand. Daarna de code geschreven dat ik de genres in mijn dropdown wil hebben. Vervolgens had ik de dropdown gemanipuleerd en daar een VAR van gemaakt om deze later aan te roepen.

* Evalueren: Nu ik een stukje verder was gekomen met het schrijven van de code liep ik ergens tegen aan namelijk: de data was zichtbaar maar het was niet in mijn dropdown dus iets was in de code niet goed gegaan. Na een paar keer proberen om het probleem zelf op te lossen vroeg ik een van mijn teamgenoten om hulp en hij legde mij uit wat ik verkeerd had gedaan namelijk: dat ik in mijn html de articles niet hoeft te maken en ik het kan aanmaken in mijn JS, verder had ik een createElement moeten maken voor de "option" om het in de dropdown te laten zien.

