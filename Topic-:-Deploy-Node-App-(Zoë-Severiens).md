## Glitch

### Maak een .env_sample aan

Creëer in je map die je wilt deployen eerst een file genaamd `.env_sample`. De .env file die je al hebt wordt namelijk niet mee gedeployed naar Glitch. Vervolgens kopieer je in `.env_sample` je huidige .env variabelen **MAAR** vervang je deze voor nu door dummy variabelen.

### Import van Github

Vervolgens ga je naar _glitch.com > New project > Import from GitHub > plak volledige URL van je repository > ok_

### Verander .env_sample

Als laatst verander je `.env_sample` naar `.env`, je ziet nu ook een klein slotje naast de file staan. Nu kun je je dummy variabelen veranderen door de echte variabelen.

**Pros**

- Het is een web editor in de browser, nadat je je code gedeployed hebt kun je deze direct ook editen in Glitch
* Het deployen zelf is niet moeilijk

**Cons**

- Je code op Git synchroniseert niet automatisch met Glitch, je moet je files dus steeds opnieuw uploaden

---

## Heroku

### PORT

Heroku gebruikt een eigen port, deze wordt willekeurig gekozen wanneer je de server opstart. Als je je port van te voren al aangeeft kan die port misschien niet beschikbaar zijn. Hierdoor is het belangrijk om in de server het volgende aan te geven

```javascript
.listen(process.env.PORT || 3000)
```

Door `||` te gebruiken kun je alsnog een een eigen port aangeven. `||` staat voor 'of'.

### Procfile

Maak een nieuwe file aan genaamd `Procfile` en plak het volgende erin:  
`web: node <naam van server file>`

In ons project is dat dus  
`web: node index.js`

Dit is belangrijk want Heroku moet weten welk command uitgevoerd moet worden om je app te starten.

### Download & installeer Heroku CLI

Voer de volgende commands uit in je terminal  
`$ brew tap heroku/brew && brew install heroku`  
`$ heroku login`

### Maak een nieuwe app aan

Ingelogd op heroku.com ga je naar _New > Create new app > vul de data in > Create_

### Voeg heroku remote toe aan bestaande Git repository

`$ heroku git:remote -a <app naam van heroku>`

### Push files naar master branch op Heroku

`$ git push heroku master`

### .env variabelen

De variabelen in je `.env` worden niet meegestuurd naar Heroku, het is dus belangrijk aan te geven wat deze variabelen zijn.

Op heroku.com _ga naar je app > Settings > Reveal config var > vul de KEY en VALUE in > Add_
<img src="https://github.com/zoeseveriens/dating-app/blob/master/wiki-img/config.png" width="900">

**Pros**

- Je kan nog steeds Git gebruiken om data te pushen en pullen, ook kun je tegelijk naar Heroku pushen

**Cons**

- Er kan ondertussen veel fout gaan aangezien je veel stappen moet ondernemen

---

## Conclusie
Beide hostingplatformen zijn prima platformen om je node applicatie op te deployen. Het ligt er dan ook aan met wat voor project ik bezig ben om een keuze te kunnen maken tussen deze twee. Glitch is goed te doen wanneer je een project hebt dat niet al te groot en ingewikkeld in elkaar zit, ik heb ook gemerkt dat het heel erg lang duurde om de app te deployen aangezien er veel files in zaten. Voor applicaties die groter en ingewikkelder zijn zou ik kiezen voor Heroku, vooral als je van plan bent veel met GitHub je code te pushen en pullen via de terminal.

***


### Bronnen

_FreeCodeCamp. (2018, 29 augustus). How to deploy a NodeJS app to Heroku from Github (without installing Heroku on your machine). Geraadpleegd op 23 juni 2020, van https://www.freecodecamp.org/news/how-to-deploy-a-nodejs-app-to-heroku-from-github-without-installing-heroku-on-your-machine-433bec770efe/_

_Heroku Dev Center. (z.d.). Set up. Geraadpleegd op 23 juni 2020, van https://devcenter.heroku.com/articles/getting-started-with-nodejs#set-up_

_Heroku Dev Center. (z.d.). Define a Procfile. Geraadpleegd op 23 juni 2020, van https://devcenter.heroku.com/articles/getting-started-with-nodejs#define-a-procfile_

_The Coding Train. (2019, 28 juni). 3.5 Web Application Deployment (Glitch and Heroku) - Working with Data and APIs in JavaScript. Geraadpleegd op 23 juni 2020, van https://youtu.be/Rz886HkV1j4_
