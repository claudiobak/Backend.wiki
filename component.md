De component die ik ga verwerken in mijn app is dat de gebruiker na het aanmaken en inloggen van zijn of haar account, de username of email kan aanpassen zodat deze ook veranderd in de database. 
## Pre- & Post-Processing
_**Mijn volledige onderzoek naar pre & post-processors staat onder het kopje [Build tools](https://github.com/claudiobak/backend/wiki/build) .**_

Des al niet te min, hier een kleine samenvatting van het onderzoek.
### Wat zijn Pre- & post-processors:
Developers gebruiken pre and postprocessors omdat het het makkelijke maakt om repetitive tasks te automatiseren, daarnaast vermindert het errors en kun je herbruikbare code snippets schrijven. Elke CSS preprocessor heeft een zijn eigen syntax die gecompiled wordt tot regular CSS zodat de browser het kan renderen aan de clientside.

### Welke Pre- & post-processors zijn er?

### 1. Sass/Scss

SASS is de meest mature en stabiele en populairste preprocessor die er beschikbaar is op het moment. SASS werdt gereleased in 2006, en is sindsdien erg populair. Sommige features zijn inmiddels als geïntergreed in regular css (zoals costum properties) maar desalniettemin blijft het een handige & populaire extentie voor developers. Met SASS gebruik je geen curly brackets bij het nesten van code, met SCSS doe je dit wel. Daarom vind ik persoonlijk SCSS prettiger werken omdat dit voor mij veel overzichtelijker is.

### 2. LESS
LESS werdt gereleased in 2009, en is daarmee een van de oudste. Het heeft veel dezelfde features als SASS. Denk hierbij aan functions en mixins. Ook is de syntax erg vergelijkbaar met regular CSS, daarom is de learning curve van LESS ook niet heel hoog.

### 3. Stylus
Stylus werg gelaunched in 2010. Ook is Stylus minder populair en heeft een kleinere userbase dan SASS en LESS. Het is gebouwd met Node.JS en wordt vaak ook in combinatie met Node gebruikt. Ook gebruikt Stylus geen curly brackets om code blocks te maken. Sommige developers vinden dit ook prettiger werken, echter ik vind het minder prettig omdat ik al zo gewend ben om brackets te gebruiken. Het maakt het voor mij alleenmaar onoverzichtelijk.

### 4. PostCSS
PostCSS is een van grootste alternatieven van SASS, LESS en Stylus. Het grootste verschil tussen PostCSS en de andere preprocessors is dat PostCSS de gebruiker laat kiezen welke functionaliteiten ze willen toevoegen om te gebruiken, terwijl de andere over het algemeen gelijk alle functionaliteiten out of the box hebben.

## SASS/SCSS 

Ik heb er voor gekozen om SASS/SCSS te gebruiken voor dit project. De reden dat ik SASS/SCSS ga gebruiken i.p.v. andere preprocessors is dat SASS/SCSS veruit de meest populaire preprocessors is. Ook wordt de github page van SASS/SCSS regelmatig geupdate in tegenstelling tot andere pre-processors, waaruit we kunnen concluderen dat SASS/SCSS nog steeds geupdate en ondersteund wordt. [SASS Github page](https://github.com/sass/sass)

### Mijn keuze



## API
 De API die ik heb gebruikt voor dit project is de Opensheet API gemaakt door Ben Borgers