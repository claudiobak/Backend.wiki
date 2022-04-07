# Linters
Lint of een linter, is een static code analysis tool die gebruikt wordt om fouten, errors, bugs of stylistische errors in je code zichtbaar te maken. De term komt origineel van een Unix Utility die C language source code inspecteerde (Wikipedia, 2022).
Tegenwoordig zijn linters dan ook essentieel geworden voor developers om gemakkelijk het aantal errors in je code te verminderen en de algehele kwaliteit van je code te verbeteren doordat je sneller code errors kan vinden en oplossen.


Ik heb een aantal populaire linters opgezocht en met elkaar vergeleken. Zo heb je bijvoorbeeld:

## JSHint
JSHint helpt net zoals de andere linters, de developers met het detecteren van potentiële bugs. JSHint is een linter speciaal voor Javascript, JSHint scant de source code en reporteerd vervolgens alle fouten in de code, errors en potentiële bugs.

![image](https://user-images.githubusercontent.com/83574823/162266898-45c83b89-b2eb-4b7f-8529-ca6ef75792c3.png)


## ESLint
ESLint is een linter die speciaal gecreeërd is met de focus op het zelf instellen van de linting rules. De default rules zijn geschreven net als elke ander plugin. ESLint lijkt ook erg op JSHint, alleen is ESLint wat uitgebreider. Zo support ESLint 'right out of the box' bijvoorbeeld JSX syntax, terwijl JSHint deze functionaliteit niet heeft (Testim, 2020).

![image](https://user-images.githubusercontent.com/83574823/162275572-1cd9201a-5ca5-4f62-8602-17bddf8294dc.png)

## CSS Lint
CSS Lint is een linter die speciaal gericht is op CSS code. Deze linter voert basic syntax checking uit en hanteert een aantal regels binnen de code waarin de linter checkt op problematische patterns of inefficiëntie. De regels zijn allemaal pluggable, dus je kan gemakkelijk aanpassen welke regels er worden gehanteerd. 

![image](https://user-images.githubusercontent.com/83574823/162278035-e0684b4b-7e8c-4134-a8bf-4cd9d1690696.png)


* **JS hint:**
> Waarmee je alle linting options zelf kan costumizen. Ook support het Js libraries zoals Node.js Mocha en jQuery.

* **ESLint:**
> Hiermee kan je zelf je linting options costumizen, en je kan ze vervolgens ook intergreren met code editors.

* **CSS Lint:**
> Hiermee kan je ook je opties costumizen, en CSS Lint laat je kiezen tussen watvoor type errors and warnings je wilt weergeven.

Ik heb uiteindelijk voor ESLint gekozen. Dit komt omdat ik de manier waarop de errors weergegeven worden erg prettig vindt en je het makkelijk kan intergreren met mijn code editor.

# Formatters

Als formatter maak ik het meest gebruik van Beautify maar voor dit project heb ik ook Prettier geïnstalleerd. Met Prettier kun je namelijk ook andere talen formatten naast HTML en CSS, zoals Javascript en SCSS. 

![image of Prettier and ESLint logo](https://github.com/claudiobak/Backend/blob/main/images/eslintandprettier.png)



