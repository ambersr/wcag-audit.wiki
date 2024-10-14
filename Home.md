# Bevindingen toegankelijkheidstest

Tijdens deze opdracht gaan we onze bezighouden met de toegankelijkheid van een website. Ik ga verschillende tests uitvoeren zodat de website toegankelijk is voor iedereen. De volgende tests ga ik uitvoeren: Lighthousetest en met de hand testen. Mijn bevindingen ga ik op deze pagina uitwerken.

De website die ik ga testen is de website van mijn werk: PurpleBird. 

Linkje naar de website: https://purplebird.nl/

## Lighthouse test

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

- **_Lijsten bevatten alleen li-elementen en elementen voor scriptondersteuning (script en template)._**

Lijsten moeten alleen li-elementen en elementen voor scriptondersteuning bevatten om de semantische structuur van de HTML te behouden, wat helpt voor screenreaders.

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


### Problemen:
- De contrastverhouding van achtergrond- en voorgrond kleuren is niet voldoende.
<img width="292" alt="image" src="https://github.com/user-attachments/assets/00997caf-8f44-4887-a145-8b7ec5bd9bb9">

Hoe kan je dit oplossen?

Met een color contrast analyzer kan je testen of de kleur contractverhouding van achtergrond en voorgrond kleuren voldoende is. Het is dan belangrijk dat de kleurcontrast voor kleine tekst ten minste 4.5:1 is en voor grote tekst 3:1.

- Links hebben geen herkenbare naam.
<img width="390" alt="image" src="https://github.com/user-attachments/assets/decdc63b-59b2-4ce0-9d31-6d87ccb4abb1">

Hoe kan je dit oplossen?

Linktekst en alternatieve tekst voor afbeeldingen moeten indien gebruikt als links, herkenbaar zijn voor een sreenreader. Ze mogen geen dubbel label hebben en moeten focusbaar zijn. 

- Mag geen display: none or aria-hidden="true" bevatten.
- Vermijd de volgende Javascript events: onmouseover(), mouseover(), hover(), onmouseout(), mouseout(). Vervang deze met: onfocus(), focus(), onblur(), or blur()

<br>
- Kopelementen worden niet weergegeven in aflopende volgorde. (Belangrijk voor een semantisch structuur).
<img width="473" alt="image" src="https://github.com/user-attachments/assets/f4b7b317-8df7-44f3-9bf2-1381e642017c">

Hoe kan je dit oplossen?

Zorg ervoor dat de koppen in een logische volgorde staan. Controleer bijvoorbeeld of alle kopjes zijn gemarkeerd met de elementen h1 tot en met h6 en of deze hiërarchisch zijn geordend

## Handmatige tests
In een Lighthouse test is niet voldoende om de toegankelijkheid van je website te testen. In de lighthouse staan een aantal handmatige tests aangegeven en ook via de The A11Y Project staat een lijst met handmatige tests.

### Keyboard test

Een keyboard test is belangrijk voor de toegankelijkheid van een website. Het zorgt ervoor dat mensen mensen met een beperking de site volledig kunnen navigeren met alleen hun toetsenbord of screenreader.

Mijn bevindingen:
- Er is een skiplink, op deze manier kan je de navigatie menu bovenaan de pagina ontlopen.
- Interactieve elementen zoals knoppen, links en formulieren zijn bereikbaar via de tab.
- Het mega menu is ook te navigeren via het keyboard.

### Screenreader test
Een goede screen reader test helpt controleren of alle elementen correct worden voorgelezen, zoals knoppen, afbeeldingen (met alt-tekst), koppen, links en formulieren. Dit verbetert de toegankelijkheid en zorgt ervoor dat iedereen, ongeacht visuele beperkingen, de website goed kan gebruiken en begrijpen.

Mijn bevindingen:

- Aria-labels

De meeste elementen bevatten een aria-label. Bijvoorbeeld bij een star rating bevat het aria-label: 'waardering 4.4 van 5.0'. Op deze manier worden de afbeeldingen een goede functionele manier uitgelegd.

<img width="290" alt="image" src="https://github.com/user-attachments/assets/f983de09-4c5e-469e-8c3c-526bcd803732">

- Controls labels

Er wordt gebruik gemaakt van aria labels. Zoals in de navigatie krijgt het element de 'label: menu'.

<img width="403" alt="image" src="https://github.com/user-attachments/assets/59515142-2021-46e7-9be5-3f8eaf7ba508">

- Controls role

Ook wordt er gebruik gemaakt van aria roles. Hiermee wordt er aangegeven om wat voor element het gaat.

<img width="389" alt="image" src="https://github.com/user-attachments/assets/1f3ddeee-9b11-4925-b918-aacf3a3f19dc">

- Elementen hiden met aria-hidden="true

Een aantal elementen bevatten een aria-hidden: true. Bijvoorbeeld in de sub navigatie heeft een icon deze code gekregen.

<img width="346" alt="image" src="https://github.com/user-attachments/assets/f24d6f7a-51c7-4991-9a80-9b591ac1e60e">

### Landmarks, headings & interactive elementen

- Landmarks

De website bestaat uit een head en een body. Maar over het algemeen zie ik verder voornamelijk heel veel divs en sections met een class. Belangrijke elementen zoals een navigatie menu of een footer hebben geen semantische elementen.

<img width="540" alt="image" src="https://github.com/user-attachments/assets/d43d9033-32a3-4173-8798-468d859dad11">

- Heading structuur

Er is H1 element te vinden op elke pagina. Verder is me wel opgevallen dat heading elementen door elkaar gebruikt worden. Dit is voor het lezen met een screenreader wel moeilijk leesbaar.

<img width="322" alt="image" src="https://github.com/user-attachments/assets/3b92d237-6738-42c7-9b05-6aa8c9f17332">

- Alt teksten

Wat me opvalt is dat de meeste afbeeldingen als achtergrond afbeelding zijn ingeladen. Ik zie daarom geen alt teksten bij de meeste afbeeldingen. De afbeeldingen die los zijn ingeladen hebben vaak wel een alt tekst (zie afbeelding).

<img width="469" alt="image" src="https://github.com/user-attachments/assets/50544310-5d59-4782-b4d9-a0622f77d454">

