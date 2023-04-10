## Introductie
Deze week zijn we begonnen met het maken van een interface op een Squadpage met veel data.

## 🔍 Analyseren
Tijdens de analysefase heb ik meerdere workshops gevolgd. De Workshop Squadpage over het ontwerpen van een interface met veel data en Workshop Filteren en Sorteren over het Filteren en Sorteren van data. 

We hadden groepjes gemaakt en gingen ideeën verkennen hoe veel data gesorteerd en wat voor data zou kunnen gesorteerd worden. 

In de laatste week moesten we één van de websites uitwerken in het groepje. We hebben hier nogmaals de analyse fase toegepast door te kijken welke websites er zijn gemaakt en onze websites aan elkaar te presenteren. Nadat we in teamverband elkaars websites bekeken hadden hebben wwe besloten met welke website we verder wouden gaan. We hebben uiteindelijk gekozen voor de squadpage die ik gemaakt had. 

We hebben elkaars inzichten besproken en hebben respectvol samen gewerkt aan elkaars ideeën en elkaars meningen gerespecteerd. 

## 🎨 Ontwerpen
Tijdens de ontwerpfase hebben we met onze squad verschillende ideeën geschetst. Iedereen heeft voor zichzelf meerdere schetsen gemaakt, door het maken van meerdere schetsen heb ik veel ideeën opgedaan. Uiteindelijk heb ik een breakdown schets gemaakt.

### Ideeën verkennen website met veel date:

### Breakdown schets eindontwerp:

### Voor mijn Dialog/Pop up interactie heb ik een wireframe geschetst. Je kan mijn wireframe hieronder vinden:

## 🔧 Bouwen
Tijdens de bouwfase heb ik mijn gegevens opgehaald uit de Rest API van http://whois.fdnd.nl/, vervolgens heb ik alle gegevens uit de API opgehaald uit mijn squad en deze gesorteerd op alfabetische volgorde. Je kan de gegevens per squad sorteren.

Verbind de head met de index.ejs
```js
<%- include('./partials/head') %>
```

Verbind de foot met de index.ejs
```js
<%- include('./partials/foot') %>
```

Animatie voor de dialog. Door middel van keyframes gaat het dialog buiten het beeld omlaag het beeld in.
```css
@keyframes show {
  from {
    transform: translateY(-110%);
  }

  to {
    transform: translateY(0%);
  }
}
```

Deze code zorgt er voor dat de "https://github.com/" vast geplakt wordt aan de member.gitHubHandle. Door middel van member.gitHubHandle wordt iemands github handle opgehaald. Deze heb je nodig om te linken dus door deze twee gegevens aan elkaar vast te maken werkt de <a href>.
```js
<a href="<%= "https://github.com/" + member.gitHubHandle %>" target="_blank">
```

De avatar van een member wordt opgehaald uit de API. Als de avatar niet laad of als er sprake is van een error bij een avatar uit de database wordt er gekeken naar een placeh9lder image en wordt deze gebruikt. 
```js
            <img src="<%= member.avatar %>" alt="De avatar van <%= member.name %>"
              onerror="this.onerror=null;this.src='https://i.pinimg.com/originals/85/78/bf/8578bfd439ef6ee41e103ae82b561986.png';" />
            <% }else{ %>
              <img src="https://i.pinimg.com/originals/85/78/bf/8578bfd439ef6ee41e103ae82b561986.png"
                alt="Placeholder avatar" />
              <% } %>
```

Deze code zorgt ervoor dat de Dialog geopent kan worden. Eerst word de class id-card-trigger geselecteerd, door de eventlistener kan de popup verschijnen. Om de popup te sluiten is er een eventlistner met de class close.
```js
const allTriggers = document.querySelectorAll('.id-card-trigger')

allTriggers.forEach((trigger) => {
    trigger.addEventListener('click', () => {
        const dataId = trigger.dataset.id
        const card = document.getElementById(dataId)
        // card.classList.add('active')
        card.showModal();

        const close_buttons = document.querySelectorAll(".close");
        close_buttons.forEach((close) => {
            close.addEventListener("click", () => {
                card.close()
            });
        })

    })
})
```

Haalt de github handle van een member uit de API op. Mocht een member zijn of haar githubhandle niet hebben ingevuld wordt deze vervangen met de tekst: Niet Ingesteld.
```js
                  <%= member.name %>
                </h2>
                <% if(member.gitHubHandle) { %>
                  <p><%= member.gitHubHandle %></p>
              <% } else { %>
                  <p><span>Niet Ingesteld</span></p>
              <% } %>
```

NodeJS zorgt voor de organisatie van Javascript op een server. NodeJs is gebruikt om gegevens uit de WHOis API op te halen.
```js
app.get('/', (request, response) => {
  console.log(request.query.squad)

  let slug = request.query.squad || 'squad-a-2022'
  let orderBy = request.query.orderBy || 'name'
  let squadUrl = url + slug + '?orderBy=' + orderBy + '&direction=ASC'

  fetchJson(squadUrl).then((data) => {
    response.render('index', data)
  })
})
```

Express is het framework dat de routing op mijn website regelt.
```js
const app = express()

// Stel in hoe we express gebruiken
app.set('view engine', 'ejs')
app.set('views', './views')
app.use(express.static('public'))
```

## 🚀 Integreren
Open de terminal in Visual Studio Code en installeer Node doormiddel van het commando ``npm init``. Voer hierna ``npm install`` uit. Om de pagina te open start je een server op door middel van ``npm start``. Als de server weer gesloten moet worden kan je ``control + c / ^c`` gebruiken.

In de intergratie fase heb ik mijn Squadpage naar Github gepusht. Via cyclic.sh heb ik deze repo geselecteerd om zo mijn website via cyclic.sh online te zetten. 

De link die cyclic genereerde wasL: [gold-silly-binturong.cyclic.app/](gold-silly-binturong.cyclic.app/)

## ✅ Testen
Tijdens de testfase heb ik mijn website getest op toegankelijkheid, getest op mijn server en getest op de server van cyclic.

De lighthouse test gaf een 100 score op toegankelijkheid.
![image](https://user-images.githubusercontent.com/112857487/220921984-b945d7a8-e1e2-420a-a216-34b33ab81f13.png)

