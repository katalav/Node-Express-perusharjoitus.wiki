# Näkymien tuottaminen Express-Handlebars-kirjastolla

Jotta palvelin osaa tuottaa Express-Handlebars-näkymät palvelin on alustettava oikeita kirjastoja. Seuraavassa koodikokoelmassa on tyypilliset palvelimen asetukset. Esimerkissä sovellus on kirjoitettu tiedostoon `app.js`.


```js
// KIRJASTOT 
//-----------

const express = require('express');
const {engine} = require('express-handlebars');

// Luodaan palvelin
const app = express();

// Määritellään TCP-portti, jota palvelin kuuntelee
// Se luetaan ympäristömuuttujasta Port tai jos sitä ei ole käytetään porttia 8080
const PORT =  process.env.PORT || 8080;

// Määritellään polut kansioihin
//Määritellään polku staattisten tietojen kansioon
app.use(express.static('public'));

//Määritellään polku sivujen näkymiin
app.set('views', './views');  

// Tehdään palvelimen express-asetukset
app.engine('handlebars', engine());
app.set('view engine', 'handlebars');
```

Edellä kuvatun koodin jälkeen kirjoitetaan palvelimen ohjelmakoodi,jonka ytimen muodostaa URL-reititys. Viimeisenä riveinä `app.js`-tiedostossa on palvelimen käynnistys ja mahdolliset lokitulostukset.

```js 

app.listen(PORT);
console.log('Started server on port, PORT');
```