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
![image](https://user-images.githubusercontent.com/83574823/161530606-03b0adf3-dcf7-4349-9f33-8a7074cb036e.png)

Pug is een templating engine voor Node en de browser. Pug compiles de code naar HTML en heeft een relatief simpele syntax. Dit is handig omdat je hierdoor productiever en beter leesbare code kan schrijven. Pug maakt het makkelijk om reusable HTML ye schrijven en data te renderen die uit een database of API komt.
*plaatje van pug

## Handlebars
![image](https://user-images.githubusercontent.com/83574823/161529195-e59e0510-3c7c-4128-bcfe-ad2e02f7a438.png)

Handlebars is een logic-less templating engine die dynamisch de HTML pagina genereerd. Het is een extentie van Mustache en heeft een aantal additionele features. (Sitepoint.com, 2015)

![image](https://user-images.githubusercontent.com/83574823/161525201-1927bc28-38e2-4377-a530-7a278547b84d.png)
Zoals ook in het plaatje hierboven te zien is, kan de manier waarop Handlebars werkt samengevat worden als volgt:

1. Handlebars neemt de template met de variabalen en compiles dit als een functie.
2. Deze functie is wordt dan uitgevoerd door een JSON object als een argument. Dit JSON object wordt gezien als context en bevat de values en de variabelen die gebruikt worden in de template.
3. Wanneer dit wordt uitgevoerd, geeft de function de benodigde HTML terug nadat de variabelen van de template vervangen zijn door de overeenkomende variabelen.

## EJS
![image](https://user-images.githubusercontent.com/83574823/161529537-28e83a1b-ca13-4916-bd4f-72b2a042512b.png)

EJS of Embedded Javascript Templating is een template engine die gebruikt wordt voor Node.js. Net als de andere template engines helpt het de developer een HTML template te creeëren aan de client side en produceerd het de final HTML. EJS is een simpele templating language die gebruikt wordt om HTML markup met plain Javascript te genereren. Het helpt ook Javascript te intergreren in de HTML pagina's. 

## Mijn keuze
Ik heb uiteindelijk toch voor Handlebars gekozen. De docent raadde dit aan en de documentatie van Handlebars is ook redelijk goed. Ik ben hier niet te lang op blijven hangen omdat ik aan de slag wilde gaan met het bouwen van de app. De reden dat ik voor Handlebars heb gekozen is omdat

* Het houd de HTML pagina clean en onderscheid de logic-less templates van de business logic in de Javascript files, hiermee verbeterd het de structuur van je applicatie (en ook de maintainability an opschaalbaarheid).
* Het simplificeerd de taak van het manually updaten van datat in de view.
* Het wordt ook veel gebruikt in populaire frameworks en platforms zoals Ember.js, Meteor.js, Derby.js en Ghost (Sitepoint.com, 2022)

### Syntax
Hierbij een korte introductie aan de syntax van Handlebars.

#### Expressions
Je kan expressions gebruiken om data in te laden binnen de HTML dit doe je doormiddel van de double curly braces {{}} en schrijf je als volgt:
```html
My name is {{name}}
``` 

#### Escaping 

Handlebars kan de value van een expression escapen. Bijvoorbeeld het < teken wordt omgezet in &lt. Als je niet wilt dat Handlebars een value escaped, dan kan je de variabele omringen met de triple curly braces {{{variablename}}}. Dat schrijf je als volgt:

```html
I am learning {{language}}. It is {{{adjective}}}.
```
En wordt gebruikt met de context variabele hieronder: 

```javascript
var context = {
  "language" : "<h3>Handlebars</h3>",
  "adjective": "<h3>awesome</h3>"
}
```

#### Comments
Ook kun je in Handlebars comments schrijven. De sytnax voor Handlebars comments is {{!TypeYourCommentHere}}. Echter elke comment met }} erin of een andere symbol met een speciale waarde in Handlebars moet als volgt worden geschreven: {{!--TypeYourCommentHere--}}. Handlebars comments zijn niet zichtbaar in de HTML. Als je ze wel zichtbaar wilt maken kun je <!--comments--> hiervoor gebruiken.

Als we de volgende concepten samenvoegen krijgen we de volgende code:
```html
<!-- I am learning {{language}} -->
I am learning {{language}}. It is {{!--adjective--}}
```
Als we dan de vorige template variable genaamd context gebruiken:
```javascript
var context = {
  "language" : "Handlebars",
  "adjective": "awesome"
}
```

Zal de HTML output het volgende zijn:
```html
<!-- I am learning Handlebars -->
I am learning Handlebars. It is
```



