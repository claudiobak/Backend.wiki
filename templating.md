# Template engine's

Ik heb een aantal verschillende templating engines met elkaar vergeleken:

Een templating engine helpt de developer om een HTML template te maken met minimale code. Ook kan het data in de HTML template toe voegen aan de clientside en produceert het de final HTML.

![image](https://user-images.githubusercontent.com/83574823/161520709-c3c5215f-9257-4016-8028-7e7253334b50.png)

In het plaatje hierboven is te zien dat de clientside browser de HTML template, JSON/XML data en de template engine library laad vanuit de server. Template engines produceren de HTML die te zien is op de client's browser. Sommige HTML templates processen data en genereren de final HTML page aan de server side.

Er zijn veel verschillende template engines beschikbaar voor Node.js. Elke template engine heeft zijn eigen syntax voor het schrijven van de HTML template en om hier data in te zetten. (Tutorialsteacher.com, 2022)

### Waarom een template engine gebruiken?
1. Verbeterd de productiviteit van een developer.
2. Verbeterd de leesbaarheid en onderhoudbaarheid van de code.
3. Snellere performance.
4. Maximaliseert de client side processing.
5. Single template voor meerdere pagina's.
6. Templates zijn toegankelijk via CDN (Content Delivery Network).

## PUG
Pug is een templating engine voor Node en de browser. Pug compiles de code naar HTML en heeft een relatief simpele syntax. Dit is handig omdat je hierdoor productiever en beter leesbare code kan schrijven. Pug maakt het makkelijk om reusable HTML ye schrijven en data te renderen die uit een database of API komt.
*plaatje van pug

## Handlebars
Handlebars is een logic-less templating engine die dynamisch de HTML pagina genereerd. Het is een extentie van Mustache en heeft een aantal additionele features. 

![image](https://user-images.githubusercontent.com/83574823/161525201-1927bc28-38e2-4377-a530-7a278547b84d.png)
As shown in the above diagram, the way Handlebars works can be summarised as follows:
Zoals ook in het plaatje hierboven te zien is, kan de manier waarop Handlebars werkt samengevat worden als volgt:

1. Handlebars neemt de template met de variabalen en compiles dit als een functie.
2. Deze functie is wordt dan uitgevoerd door een JSON object als een argument. Dit JSON object wordt gezien als context en bevat de values en de variabelen die gebruikt worden in de template.
3. Wanneer dit wordt uitgevoerd, geeft de function de benodigde HTML terug nadat de variabelen van de template vervangen zijn door de overeenkomende variabelen.



Handlebars is a logic-less templating engine that dynamically generates your HTML page. It's an extension of Mustache with a few additional features.
- Simpele syntax
- Goede documentatie
*plaatje van Handlebars


## EJS
- Concept erachter is makkelijk te begrijpen
- Costum template tags <% %>
- Smart error handling
*plaatje van EJS

## Mijn keuze
Ik heb uiteindelijk toch voor Handlebars gekozen. De docent raadde dit aan en de documentatie van Handlebars is ook redelijk goed. Ik ben hier niet te lang op blijven hangen omdat ik aan de slag wilde gaan met het bouwen van de app.


