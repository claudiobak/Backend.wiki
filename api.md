#API
## Wat is een API?
API is een acroniem voor "Application Programming Interface". Dit is een software intermediary die er voor zorgt dat twee applicaties met elkaar kunnen communiceren. In andere woorden, een API is een messenger die een request kan afleveren bij de provider waarvan je de request aanvraagt, vervolgens levert het ook de response weer af.

![image](https://user-images.githubusercontent.com/83574823/162503506-3fe128d0-a15b-4363-b2e4-a2eaa67bbde7.png)

Een voorbeeld van een API is de Google Maps Platform API. Deze API zorgt ervoor dat developers Google Maps in hun website, webapp of mobile app kunnen embedden. Ook kan je de API gebruiken om data te verzamelen.

![image](https://user-images.githubusercontent.com/83574823/162503437-adefdb95-f4c8-471e-bd87-2218b3a4fe9e.png)



## Mijn API
## Opensheet
De API die ik heb gebruikt in mijn app heet "Opensheet". Met deze API kan je gemakkelijk Google Sheets ophalen als JSON. [Opensheet API](https://github.com/benborgers/opensheet) 

## Hoe gebruik je Opensheet?
De API geeft de gebruiker een Google Sheet terug als JSON data.

Om dit te kunnen gebruiken moet de gebruiker eerst een Google Sheet aanmaken. En vervolgens de link sharing aanzetten zodat iedereen met de link de Google Sheet kan bekijken.

De format voor deze API is als volgt:
```
https://opensheet.elk.sh/spreadsheet_id/sheet_name
```

In mijn geval is dit:
```
https://opensheet.elk.sh/1q7OH3nXXC9zpWChWU3uzynQ28DHxPJcZdUgdfOXxVl8/Blad1
```
