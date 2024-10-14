# Bevindingen toegankelijkheidstest

Tijdens deze opdracht gaan we onze bezighouden met de toegankelijkheid van een website. Ik ga verschillende tests uitvoeren zodat de website toegankelijk is voor iedereen. De volgende tests ga ik uitvoeren: Lighthousetest en met de hand. Mijn bevindingen ga ik op deze pagina uitwerken.

De website die ik ga testen is de website van mijn werk: PurpleBird. 

Linkje naar de website: https://purplebird.nl/

## Lighthousetest

<img width="600" alt="image" src="https://github.com/user-attachments/assets/f2fafa2c-1761-406b-a094-b9e5df63565b">

### Geconstateerd
Geslaagde controles:
- **_[aria-*]-kenmerken komen overeen met hun rollen_**

Elk ARIA-kenmerk kan alleen worden gebruikt met bepaalde rollen. Als je het op de verkeerde manier toepast, werkt het niet zoals bedoeld.

- **_[aria-hidden="true"] is niet aanwezig in het document <body>_**

Dit is handig voor screenreaders. Als er geen [aria-hidden="true"] in het document staat dan is de pagina moeilijk leesbaar met een screenreader.

- **_[role]-elementen bevatten alle vereiste [aria-*]-kenmerken_**

De [aria-*]-kenmerken worden gebruikt om extra informatie te geven over een element. Als dit ontbreekt, kunnen gebruikers met een beperking de website moeilijk lezen en gebruiken.

- **_[aria-*]-kenmerken bevatten geldige waarden_**

Als je een ongeldige waarde gebruikt voor een ARIA-kenmerk, kan dat leiden tot verwarrende of verkeerde informatie voor gebruikers met een screenreader.

- **_[aria-*]-kenmerken zijn geldig en niet verkeerd gespeld**

Als er een spelfout staat in een ARIA-kenmerk kan dat leiden tot verwarrende of verkeerde informatie voor gebruikers met een screenreader.

- **_- Knoppen hebben een toegankelijke naam_**

Knoppen moeten een toegankelijke naam hebben zodat gebruikers die screenreaders gebruiken weten wat de functie van de knop is.

- **_Afbeeldingselementen bevatten [alt]-kenmerken_**

Afbeeldingselementen moeten [alt]-kenmerken bevatten zodat gebruikers met een beperking via screenreaders kunnen begrijpen wat er op de afbeelding staat.

- **_[user-scalable="no"] wordt niet gebruikt in het <meta name="viewport">-element en het [maximum-scale]-kenmerk is niet minder dan 5._**

Door het gebruik van user-scalable="no" en een [maximum-scale] kleiner dan 5 zorgt ervoor dat gebruikers met visuele beperkingen die de inhoud willen vergroten voor betere leesbaarheid beperkt worden. 

- **_ARIA-kenmerken worden gebruikt zoals aangegeven voor de rol van het element_**

Op deze manier wordt de juiste informatie over de functie en rol van elementen doorgeven aan gebruikers van een screenreader.

- _**[aria-hidden="true"]-elementen bevatten geen focusbare onderliggende elementen**_

Elementen met [aria-hidden="true"] moeten geen focusbare onderliggende elementen bevatten omdat dit verwarrend is voor gebruikers van screenreaders.

- **_Elementen gebruiken alleen toegestane ARIA-kenmerken_**

Het gebruik van alleen toegestane ARIA-kenmerken zorgt ervoor dat screenreader goed functioneren en geen verkeerde informatie doorgeven aan gebruikers van een screenreader.

- **_[role]-waarden zijn geldig_**

Geldige [role]-waarden zijn belangrijk zodat screenreaders de juiste functie en betekenis van een element kunnen achterhalen.

- **_Document bevat een <title>-element_**

Een document moet een <title>-element bevatten omdat het een eerste beschrijving geeft van de inhoud van de pagina, waardoor gebruikers snel kunnen begrijpen waar de pagina over gaat en gemakkelijker kunnen navigeren tussen verschillende pagina's.

- **_<html>-element bevat een [lang]-kenmerk_**

Het <html>-element moet een [lang]-kenmerk bevatten zodat screenreaders de juiste taalinstellingen kunnen toepassen.

- **_<html>-element bevat een geldige waarde voor het [lang]-kenmerk_**

Het <html>-element moet een geldige [lang]-kenmerk bevatten zodat screenreaders de juiste taalinstellingen kunnen toepassen.

- **_Links zijn te onderscheiden zonder afhankelijk te zijn van kleur._**

Links moeten te onderscheiden zijn zonder afhankelijkheid van kleur om ervoor te zorgen dat alle gebruikers, inclusief die met kleurenblindheid of andere visuele beperkingen, de links kunnen herkennen en navigeren.

- **_Lijsten bevatten alleen <li>-elementen en elementen voor scriptondersteuning (<script> en <template>)._**

Lijsten moeten alleen <li>-elementen en elementen voor scriptondersteuning bevatten om de semantische structuur van de HTML te behouden, wat helpt voor screenreaders.

- **_Lijstitems li zijn geplaatst tussen bovenliggende ul, ol of menu-elementen_**

Dit is belangrijk voor een semantische structuur opbouw. En op deze manier is de website gebruikers van een screenreader toegankelijk.

- **_Geen element dat een [tabindex]-waarde heeft die groter is dan 0_**

Elementen met een [tabindex]-waarde groter dan 0 kunnen de natuurlijke tabvolgorde van een pagina verstoren, wat verwarrend kan zijn voor gebruikers van een screenreader.

- **_Tikdoelen zijn groot genoeg en hebben voldoende lege ruimte._**

Tikdoelen moeten groot genoeg zijn en voldoende lege ruimte hebben om te voorkomen dat gebruikers per ongeluk op de verkeerde elementen klikken.

- **_[lang]-kenmerken bevatten een geldige waarde_**

Het [lang]-kenmerk moet een geldige waarde bevatten om ervoor te zorgen dat screenreaders de inhoud goed begrijpen en voorlezen in de juiste taal. 

- **_Links voor overslaan zijn focusbaar._**

Links voor overslaan moeten focusbaar zijn zodat gebruikers met toetsenbordnavigatie of een screenreader, snel naar belangrijke inhoud kunnen springen en onnodige navigatie kunnen vermijden.

- **_Gebruikt ARIA-rollen alleen voor compatibele elementen_**

ARIA-rollen moeten alleen worden gebruikt voor compatibele elementen om ervoor te zorgen dat screenreaders de juiste functionaliteit en semantiek begrijpen.

- **_Er worden geen beëindigde ARIA-rollen gebruikt_**

Het gebruik van beëindigde ARIA-rollen moet worden vermeden omdat deze niet langer worden ondersteund en kunnen leiden tot verwarring of inconsistentie in de gebruikerservaring met screenreaders.

- **_Afbeeldingselementen hebben geen [alt]-kenmerken die overbodige tekst bevatten._**

Afbeeldingselementen moeten geen [alt]-kenmerken met overbodige tekst bevatten om ervoor te zorgen dat gebruikers met screenreaders niet worden overweldigd door onnodige informatie.


Problemen:
- De contrastverhouding van achtergrond- en voorgrondkleuren is niet voldoende.
<img width="292" alt="image" src="https://github.com/user-attachments/assets/00997caf-8f44-4887-a145-8b7ec5bd9bb9">

- Links hebben geen herkenbare naam.
<img width="390" alt="image" src="https://github.com/user-attachments/assets/decdc63b-59b2-4ce0-9d31-6d87ccb4abb1">

- Kopelementen worden niet weergegeven in aflopende volgorde. (Belangrijk voor een semantisch structuur).
<img width="473" alt="image" src="https://github.com/user-attachments/assets/f4b7b317-8df7-44f3-9bf2-1381e642017c">


