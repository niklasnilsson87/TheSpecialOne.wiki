## Bakgrund

> "Många utav oss sportfanatiker hade som barn en dröm att bli fotbollsproffs. Även om livet tog oväntade vändningar så finns fortfarande ett brinnande intresse kvar för fotboll. Nu finns chansen att ta över ett eget fotbollslag och leda det till framgång!

## Beskrivning

Jag vill bygga en fotbolls simulator som en mobilapplikation. Där en registrerad användare blir manager för ett fotbollslag med spelare att styra över. Tanken är att detta lag ska kunna spela matcher mot en annan användares lag.

## Användar- / Mål-grupper
Mål gruppen för denna applikation är Män/Kvinnor mellan 15 - 30 år med stort fotbollsintresse som vill leva ut sina fantasier och kunna styra sitt egna lag till framgång.

## Marknad
Denna applikation ska kunna användas på mobil plattform och därmed kunna laddas ned. Marknaden för dessa spel finns i stor utsträckning så det gäller att nå ut med en simpel och bra idé för att nå den tänkta målgruppen

## Konkurrerande / Liknande system

Marknaden styrs just nu mycket utav ett par spel som:
* [Top Eleven](https://www.topeleven.com/)
* [Soccer Manager](https://www.soccermanager.com/)
* [Online Soccer Manager](https://en.onlinesoccermanager.com/)
* [Football Manager Mobile](https://www.footballmanager.com/games/football-manager-2019-mobile)
* [Hattrick](https://www.hattrick.org/)

Dessa spel är stora och fullskaliga med 2D och 3D match motorer som sköter den visuella simuleringen utav matcher. Gränssnittet är ungdomligt och med mycket färg. Den primära målgruppen för främst de tre första spelen är mellan 10 till 25 år. De två spelen längst ned på listan är mer text och data baserade och sträcker sig till en högre målgrupp. Den som vi kommer hitta mest inspiration ifrån är Hattrick som jag har följt länge i utvecklingen ( sedan 1998 ). Det vi kommer fokusera på är att hitta en balans och skala som för mastig för en användare att ta in.

## Baskrav / Egenskaper

Spelet kommer att vara ett manager spel där en användare blir tilldelat ett nytt fotbollslag med nya spelare att styra över. Spelarna i sig kommer att kunna träna upp sina egenskaper som managern vill att de ska träna. Laget kommer att hamna i en serie där de får möta andra managers lag.

## Teknik

Spelet kommer att vara skrivet i JavaScript jag kommer använda mig utav:

* Node.js / Express - För att få tillgång till en server för inlogg och databas.
* React / React-Native - För att bygga applikationen till en webb / mobil version.
* Progressive web app - Möjlighet att bygga en mobil app som beter sig som en navtive applikation.
* Service Worker - för att kunna bygga applikationen offline-first samt för att få notifikationer.
