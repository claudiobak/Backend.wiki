# Database

Voor de database gebruiken we MongoDB. Ik heb voor MongoDB een account aangemaakt en heb een server toegevoegd. Deze moest ik vervolgens met een key in mijn project files zetten zodat ik een connectie kon maken met de database. Dit was even uitvogelen hoe dit nou precies werkte maar uiteindelijk is het gelukt. 

Voor de structuur in mijn database heb ik Mongoose gebruikt. Dit vond ik redelijk ingewikkeld, zeker omdat MongoDB al helemaal nieuw voor mij was en dit al helemaal. Uiteindelijk heb ik een schema gemaakt waar de gegevens van de user in komen te staan wanneer hij/zij een account registeerd in de app. Deze gegevens worden vervolgens via het Mongoose Userschema naar MongoDB gestuurd.

![mongodb illustration](https://github.com/claudiobak/Backend/blob/main/images/mongodbimg.png)
