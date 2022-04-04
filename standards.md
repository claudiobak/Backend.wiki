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

