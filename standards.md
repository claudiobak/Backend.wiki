# Coding standards

Om mijn code zo overzichtelijk mogelijk te houden, vond ik het belangrijk om een aantal Coding Standards aan te houden.
Zo is het namelijk belangrijk om duidelijke namen te gebruiken, dan kan hier later geen verwarring over komen als iemand anders de code leest. Ook heb ik mijn code netjes geformat doormiddel van de extenties Prettier & Beautify.

Ook heb ik overal in mijn code comments gezet. Dit doe ik zodat het nog duidelijk wordt voor andere mensen wat bepaalde stukken code doen.

Het is voor een developer belangrijk dat de code aan een bepaalde standaard voldoet. Is dit niet het geval dan kan de code al heel gauw onoverzichtelijk raken waardoor je alleen maar jezelf in de weg zit. O

Om ervoor te zorgen dat code die je schrijft overzichtelijk blijft is het belangrijk om een bepaalde coding standaard voor jezelf te bepalen. Deze guidelines zorgen ervoor dat je code leesbaar blijft.

Elk bedrijf heeft tevens ook zijn eigen coding standards/preferences, waarbij het belangrijk is dat alle developers dezelfde code standards gebruiken zodat het samenwerken makkelijker maakt.
De grootste voordelen van coding standards zijn in het kort:
1. Je code is makkelijker te lezen.
2. Je code is makkelijker te begrijpen.
3. Je code is makkelijker te onderhouden.

## Mijn coding standards
### CSS
Om te beginnen zet ik meestal het volgende bovenaan de stylesheet om alle margins en paddings etc. te resetten.
```css
*,
*::after,
*::before {
    box-sizing: border-box;
}

* {
    margin: 0;
    padding: 0;
}
```
Ook heb ik SASS/SCSS gebruikt om variables aan te maken wat ervoor zorgt dat de code overzichtelijk blijft en tegelijkertijd kan je snel de styling van de hele applicatie aanpassen:
```scss
// colors
$main-color: #6168F3;
$main-color-dark: darken(#6168F3, 20%);
$btn-primary-hover: #2d328f;
$btn-secondary-hover: #828ba5;
$validate-color: #63d64c;
$warning-color: #8b0000;
$input-border-color: #B8C0D7;
$input-bg-color: #F4F6FC;
$black-color: black;
$white: white;
$light-color: #ECF0FB;
$light-color-dark: darken(#ECF0FB, 20%);
$errorpage-bg: #2C3338;
$bg-icons: #D5DCF0;
```

### Comments
Vaak gebruik ik comments om zo mijn code leesbaarder te maken voor andere mensen die mijn code willen lezen. Vaak deel ik mijn normale CSS op een gedeeltes die ik onderscheid met het volgende:
```css
/* *******************************************
**************** MID SECTION 1 ***************
******************************************* */
```
Tijdens dit blok heb ik dit echter weinig gedaan omdat ik SASS/SCSS heb gebruikt en hiermee mijn SCSS bestanden heb ingedeeld, wat het nog overzichtelijker heeft gemaakt dan wat ik hierboven heb beschreven.

Ook heb ik comments gebruikt om bij complexere code te beschrijven wat ik heb getypt zodat het makkelijk leesbaar blijft:

```javascript
// Adding a class to a form so it slides in when user clicks on the edit button
const openButton = document.querySelector('#open-btn');
const closeButton = document.querySelector('#close-btn');
const editForm = document.querySelector('#editform');

// adding the classlist
openButton.addEventListener('click', (event) => {
	editForm.classList.add('.editOpen')
} );
					
// removing the classlist
closeButton.addEventListener('click', (event) => {
	editForm.classList.remove('.editOpen')
});
```

