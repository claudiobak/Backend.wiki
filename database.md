# Database

Voor de database gebruiken we MongoDB. Ik heb voor MongoDB een account aangemaakt en heb een server toegevoegd. Deze moest ik vervolgens met een key in mijn project files zetten zodat ik een connectie kon maken met de database. Dit was even uitvogelen hoe dit nou precies werkte maar uiteindelijk is het gelukt. 

Voor de structuur in mijn database heb ik Mongoose gebruikt. Dit vond ik redelijk ingewikkeld, zeker omdat MongoDB al helemaal nieuw voor mij was en dit al helemaal. Uiteindelijk heb ik een schema gemaakt waar de gegevens van de user in komen te staan wanneer hij/zij een account registeerd in de app. Deze gegevens worden vervolgens via het Mongoose Userschema naar MongoDB gestuurd.

![mongodb illustration](https://github.com/claudiobak/Backend/blob/main/images/mongodbimg.png)

## Mongoose

Voor de structuur in mijn database heb ik Mongoose gebruikt. Het voordeel van het gebruiken van Mongoose is dat je gemakkelijk een schema aan kan maken die je vervolgens gaat gebruiken voor je applicatie. Een ander groot voordeel is dat het built in data validation heeft. Als ik dit zelf zou willen maken kost dit een stuk meer tijd. Ik heb mijn schema op de volgende manier ingedeeld:

```javascript
const mongoose = require('mongoose')
// const Schema = mongoose.Schema

const UserSchema = new mongoose.Schema({
    username: {
        type: String,
        required: true,
    }, 
    email: {
        type: String,
        required: true,
        unique: true
    }, 
    password: {
        type: String,
        required: true,
    }, 
    schoolname: {
        type: String,
        required: true,
    }, 
});

const User = mongoose.model('User', UserSchema)
module.exports = User
```

The benefit of using Mongoose is that we have a schema to work against in our application code and an explicit relationship between our MongoDB documents and the Mongoose models within our applicatio
