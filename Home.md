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



- **_[aria-*]-kenmerken zijn geldig en niet verkeerd gespeld**



- Knoppen hebben een toegankelijke naam
- Afbeeldingselementen bevatten [alt]-kenmerken
- [user-scalable="no"] wordt niet gebruikt in het <meta name="viewport">-element en het [maximum-scale]-kenmerk is niet minder dan 5.
- ARIA-kenmerken worden gebruikt zoals aangegeven voor de rol van het element
- [aria-hidden="true"]-elementen bevatten geen focusbare onderliggende elementen
- Elementen gebruiken alleen toegestane ARIA-kenmerken
- [role]-waarden zijn geldig
- Document bevat een <title>-element
- <html>-element bevat een [lang]-kenmerk
- <html>-element bevat een geldige waarde voor het [lang]-kenmerk
- Links zijn te onderscheiden zonder afhankelijk te zijn van kleur.
- Lijsten bevatten alleen <li>-elementen en elementen voor scriptondersteuning (<script> en <template>).
- Lijstitems li zijn geplaatst tussen bovenliggende ul, ol of menu-elementen
- Geen element dat een [tabindex]-waarde heeft die groter is dan 0
- Tikdoelen zijn groot genoeg en hebben voldoende lege ruimte.
- [lang]-kenmerken bevatten een geldige waarde
- Links voor overslaan zijn focusbaar.
- Gebruikt ARIA-rollen alleen voor compatibele elementen
- Er worden geen beëindigde ARIA-rollen gebruikt
- Afbeeldingselementen hebben geen [alt]-kenmerken die overbodige tekst bevatten.

Problemen:
- De contrastverhouding van achtergrond- en voorgrondkleuren is niet voldoende.
<img width="292" alt="image" src="https://github.com/user-attachments/assets/00997caf-8f44-4887-a145-8b7ec5bd9bb9">

- Links hebben geen herkenbare naam.
<img width="390" alt="image" src="https://github.com/user-attachments/assets/decdc63b-59b2-4ce0-9d31-6d87ccb4abb1">

- Kopelementen worden niet weergegeven in aflopende volgorde. (Belangrijk voor een semantisch structuur).
<img width="473" alt="image" src="https://github.com/user-attachments/assets/f4b7b317-8df7-44f3-9bf2-1381e642017c">


