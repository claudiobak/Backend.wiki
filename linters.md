# Linters
Lint of een linter, is een static code analysis tool die gebruikt wordt om fouten, errors, bugs of stylistische errors in je code zichtbaar te maken. De term komt origineel van een Unix Utility die C language source code inspecteerde. (Wikipedia, 2022)

Tegenwoordig zijn linters dan ook essentieel geworden voor developers om gemakkelijk het aantal errors in je code te verminderen en de algehele kwaliteit van je code te verbeteren doordat je sneller code errors kan vinden en oplossen.


Ik heb een aantal populaire linters opgezocht en met elkaar vergeleken. Zo heb je bijvoorbeeld:

## JSHint
JSHint helpt net zoals de andere linters, de developers met het detecteren van potentiële bugs. JSHint is een linter speciaal voor Javascript, JSHint scant de source code en reporteerd vervolgens alle fouten in de code, errors en potentiële bugs.

![image](https://user-images.githubusercontent.com/83574823/162266898-45c83b89-b2eb-4b7f-8529-ca6ef75792c3.png)


## ESLint
ESLint is een linter die speciaal gecreeërd is met de focus op het zelf instellen van de linting rules. De default rules zijn geschreven net als elke ander plugin. ESLint lijkt ook erg op JSHint, alleen is ESLint wat uitgebreider. Zo support ESLint 'right out of the box' bijvoorbeeld JSX syntax, terwijl JSHint deze functionaliteit niet heeft (Testim, 2020).

![image](https://user-images.githubusercontent.com/83574823/162275572-1cd9201a-5ca5-4f62-8602-17bddf8294dc.png)


ESLint actually supports JSX syntax right out of the box. You don't need to set anything additional up; it'll parse and provide linting for your JSX files just the same as your normal JS files. JSHint doesn't have this functionality. It doesn't support JSX files at all upon initial setup.
The primary reason ESLint was created was to allow developers to create their own linting rules. ESLint is designed to have all rules completely pluggable. The default rules are written just like any plugin rules would be. They can all follow the same pattern, both for the rules themselves as well as tests.

## CSS Lint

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



