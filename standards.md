# Coding standards

Om mijn code zo overzichtelijk mogelijk te houden, vond ik het belangrijk om een aantal Coding Standards aan te houden.
Zo is het namelijk belangrijk om duidelijke namen te gebruiken, dan kan hier later geen verwarring over komen als iemand anders de code leest. Ook heb ik mijn code netjes geformat doormiddel van de extenties Prettier & Beautify.

Ook heb ik overal in mijn code comments gezet. Dit doe ik zodat het nog duidelijk wordt voor andere mensen wat bepaalde stukken code doen.

## Mijn coding standards
### CSS remedy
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
### CSS remedy
Vaak gebruik ik comments om zo mijn code leesbaarder te maken voor andere mensen die mijn code willen lezen. Vaak deel ik mijn normale CSS op een gedeeltes die ik onderscheid met het volgende:
```css
/* *******************************************
**************** MID SECTION 1 ***************
******************************************* */
```
Tijdens dit blok heb ik dit echter weinig gedaan omdat ik SASS/SCSS heb gebruikt en hiermee mijn SCSS bestanden heb ingedeeld, wat het nog overzichtelijker heeft gemaakt dan wat ik hierboven heb beschreven.

