## 🐱‍👤 Github actions

Omdat de src map van react niet zomaar op een server kan worden neergezet moet het eerst worden omgezet. Hiervoor heeft react zelf een script die heel netjes statische bestanden maakt voor de server. Helaas gaat dit niet zo makkelijk met github pages. Om dit op te lossen heb ik een action geschreven die het build script uitvoert en vervolgens de statische bestanden deployed op github pages. Ik heb hiervoor gebruik gemaakt van de package [gh-pages](https://www.npmjs.com/package/gh-pages).

[Github action](https://github.com/DaanKorver/chippr-beyco-newspage/blob/main/.github/workflows/deploy.yml)