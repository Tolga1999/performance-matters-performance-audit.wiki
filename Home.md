# Analyse

## De website
De volgende website heb ik geanalyseerd: [nos.nl](https://nos.nl/)

Link naar de analyse: https://pagespeed.web.dev/analysis/https-nos-nl/nvgp42yxuo?form_factor=mobile

## Metrics
De volgende metrics heb ik geanalyseerd:

- Largest Contentful Paint (LCP): De Largest Contentful Paint (LCP) rapporteert de weergavetijd van de grootste afbeelding of het grootste tekstblok dat zichtbaar is in de viewport, ten opzichte van het moment waarop de pagina voor het eerst werd geladen.

- Cumulative Layout Shift (CLS): CLS is een maatstaf voor de grootste reeks van lay-outverschuivingsscores voor elke onverwachte lay-outverschuiving die optreedt gedurende de gehele levensduur van een pagina.

- First Contentful Paint (FCP): De First Contentful Paint (FCP)-metriek meet de tijd vanaf het moment dat de pagina begint te laden tot het moment waarop een deel van de inhoud van de pagina op het scherm wordt weergegeven.

- Speed Index (SI): Speed ​​Index meet hoe snel inhoud visueel wordt weergegeven tijdens het laden van de pagina.

- Total Blocking Time (TBT): TBT meet de totale hoeveelheid tijd dat een pagina is geblokkeerd om te reageren op gebruikersinvoer, zoals muisklikken, tikken op het scherm of indrukken van het toetsenbord.

### Verbeteren van de metrics
- LCP
- CLS
- FCP
- SI
- TBT

## Opportunities en Diagnostics
### Opportunities
 - Verminder niet gebruikte JS
 - Schakel tekstcompressie in
 - Geef verouderde JavaScript niet weer aan moderne browsers
 - Geef afbeeldingen het juiste formaat
 - JavaScript verkleinen
 - Serveer afbeeldingen in next-gen formaten

### Diagnostics
 - De grootste Contentful Paint-afbeelding werd lui geladen
 - Maakt geen gebruik van passieve luisteraars om de scrolprestaties te verbeteren
 - Vermijd document.write()
 - Serveer statische activa met een efficiënt cachebeleid
 - Minimaliseer het werk van de hoofdthread
 - Vermijd een buitensporige DOM-grootte
 - Verminder de uitvoeringstijd van JavaScript

## Metric verbeterpunten
- LCP: Verminder ongebruikt JavaScript en stel het laden van scripts uit totdat ze nodig zijn om het aantal bytes dat wordt verbruikt door netwerkactiviteit te verminderen.

- CLS: **Geen verbeterpunten.**

- FCP: Het verkleinen van JavaScript-bestanden kan de grootte van de payload en de parseertijd van scripts verminderen.

- SI: **Geen verbeterpunten.**

- TBT: Overweeg om de tijd die wordt besteed aan het ontleden, compileren en uitvoeren van JS te verminderen. Mogelijk helpt het leveren van kleinere JS-payloads hierbij.


