### Inledning
#### Titel
[The Special One](https://www.thespecialone.se/)

#### Författare
Niklas Nilsson ( nn222ia )

#### Datum
2019-05-07

***

### Abstrakt

Denna rapport är ett resultat av författarens erfarenheter från ett individuellt mjukvaruutvecklingsprojekt från Linnéuniversitetets kurs 1DV430 som pågått under 10-veckor.

Rapporten beskriver webbapplikationen [The Special One](https://www.thespecialone.se/) och hur arbetssätt, metoder och tekniker används. Författaren delar med sig av de positiva- och negativa erfarenheter samt utvecklingspotentialen utav applikationen. Rapporten sammanfattas i ett stycke där författaren berättar om hur upplevelsen har varit att jobba självständigt och med arbetsmetoden SCRUM.

***

### Inledning och Bakgrund

#### Syfte / Mål
Syftet med projektet är att sätta ihop de delar som författaren har lärt sig under sitt första år som webbprogrammerare. Plus att författaren har fått lära sig fler tekniker genom ramverket [React](https://reactjs.org/) för att bygga en [Single Page Application](https://flaviocopes.com/single-page-application/).

Målet med Applikationen är ett fotbollsspel där användaren blir manager för ett fotbollslag och har som mål att vinna matcher och tjäna manager-poäng för att träna sina spelare till framgång.  
Användaren skaffar en konto genom att registrera sig så användaren kan logga in och ut.  
Väl inloggad till applikationen kan managern:

#### Home Sida
Managern blir mottagen utav en Home sida där spelet förklaras och där det finns snabblänkar för att ta sig till de olika sidorna  

<img src="https://github.com/1dv430/nn222ia-project/blob/master/document/post-mortem-bilder/Home-sida.PNG" alt="home" width="650"/>

#### Manager Sida 
Besöka sin egna manager sida där användaren kan redigera sin profil, skriva egna meddelanden och se meddelanden från andra managers.  

<img src="https://github.com/1dv430/nn222ia-project/blob/master/document/post-mortem-bilder/Manager-sida.PNG" alt="manager" width="650"/>


#### Players Sida
Managern kan få en överblick av sina egna spelare  

<img src="https://github.com/1dv430/nn222ia-project/blob/master/document/post-mortem-bilder/Players-sida.PNG" alt="players" width="650"/>

#### Matches Sida
Managern kan spela match mot andra managers lag för att tjäna poäng. Besöka de andra lagens sidor för att se information och skriva meddelanden. Samt se matchrapporter.  

<img src="https://github.com/1dv430/nn222ia-project/blob/master/document/post-mortem-bilder/Matches-sida.PNG" alt="matches" width="450"/><img src="https://github.com/1dv430/nn222ia-project/blob/master/document/post-mortem-bilder/Match-rapport.PNG" alt="report" width="450"/>

#### Training Sida
Managern kan träna sina spelares individuella egenskaper från de poäng man har skaffat sig genom att vinna matcher.

<img src="https://github.com/1dv430/nn222ia-project/blob/master/document/post-mortem-bilder/Training-sida.PNG" alt="training" width="650"/>  


Applikationen är både en [Single Page Application](https://flaviocopes.com/single-page-application/) och en [Progressive web application](https://developers.google.com/web/progressive-web-apps/) som innebär att användaren kan surfa in på webbplatsen som vanligt men om man använder en android mobiltelefon så får man även frågan om att installera applikationen som en mobil app.

### Arbetssätt
Projektet använder sig av SCRUM som arbetssätt genom att under en 10-veckors period använt sig av följande

* Projekt vision
* Kravspecifikation
* Risklista
* Testspecifikation
* Testrapport
* Sprit backlog för att kunna planera veckan som kommer och även följa upp det arbete som utfördes föregående vecka. Samt en personlig analys av veckan som har gått.
* Tidsrapportering
* Gruppmöten i början av varje vecka med handledare och elever för att följa upp veckans arbete.
* Versionshantering av kod

### Genomförande/Teknink

Följande tekniker har används under projektets gång:

* [Visual Studio Code](https://code.visualstudio.com/) Kodredigerare
* [JavaScript](https://sv.wikipedia.org/wiki/Javascript)
* [HTML och CSS](https://www.w3.org/Style/Examples/011/firstcss.en.html)
* [MERN-Stack](https://scotch.io/@deityhub/getting-started-with-the-mern-stack) samlingsord för teknikerna som används under
   * [MongoAtlas](https://www.mongodb.com/) Används för att spara data
   * [Express](https://expressjs.com/) används som ett [RESTful-api](https://en.wikipedia.org/wiki/Representational_state_transfer)
   * [React](https://reactjs.org/) Bibliotek för javascript för hjälp med Single page application
   * [Node.js](https://nodejs.org/en/) För exekvering av JavaScript
* [Moduler från NPM](https://www.npmjs.com/) Pakethanterare
* [Redux](https://redux.js.org/) För att spara och förändra tillstånd i en global behållare
* [Digital Ocean](https://www.digitalocean.com/) För att lägga upp applikationen i produktion
* [NGINX](https://www.nginx.com/) Används som en reversed proxy
* [Let´s Encrypt](https://letsencrypt.org/) Certifikat till [HTTPS](https://sv.wikipedia.org/wiki/Hypertext_Transfer_Protocol_Secure)
* [PM2](http://pm2.keymetrics.io/) Process hanterare
* [FS-Data](https://fsdata.se/) Skaffa domän namn till applikationen thespecialone.se
* [Adobe Photoshop](https://www.adobe.com/products/photoshop.html) Används till logotyp

För testning har följande tekniker används:

* [Mocha](https://mochajs.org/) testramverk
* [Chai](https://www.chaijs.com/) påstående bibliotek
* [Supertest](https://github.com/visionmedia/supertest#readme) Anropar servern
* [Selenium Webdriver](https://www.seleniumhq.org/projects/webdriver/) Används för att testa klient delen
* [Användartester](https://sv.wikipedia.org/wiki/Anv%C3%A4ndbarhetstestning)

### Positiva erfarenheter

Jag är glad över att jag valde att göra en applikation utifrån mitt största intresse (Fotboll) och har alltid fascinerats utav [Football Manager](https://www.footballmanager.com/) där jag nu förstår hur otroligt stort och hur mycket data som måste ingå i det spelet. Motivationen höjdes av React som hade en brant inlärningskurva men när man har fått häng på det är det ett otroligt bra hjälpmedel och att sedan knyta ihop det med en server för att bilda en MERN-stack så har jag kommit till insikt att det är förmodligen detta jag vill jobba med i framtiden.  

Jag är också glad över att jag påbörjade testningen ganska omedelbart på serversidan. När jag satte upp det hittade jag snabbt supertest som hjälpte mig att anropa mina "vägar" för att kunna mäta resultatet man får. Även om jag har suttit fast på testningen också så har det flutit på bättre än förväntat även på klient delen med min webdriver som känns som en mix av enhetstestning och manuella testfall.

Digital Ocean har gått väldigt smidigt även om jag gjorde fel och inte hittade de saker jag har gjort så har jag bara kunnat tagit bort min [droplet](https://www.digitalocean.com/products/droplets/) och gjort en ny så det var också en väldigt trevlig erfarenhet.

En väldigt positiv erfarenhet har varit den iterativa processen med våra SCRUM-möten där vi har samlats en gång i veckan och gått igenom veckan och planer för veckan som kommer. Det har hjälpt mig mycket genom att vara på tå hela tiden och att kunna diskutera olika lösningar eller problem man har haft eller kommer att utsättas för i veckan.

### Negativa erfarenheter

Jag var nog lite stressad i början på projektet och inte riktigt fick till vad jag ville göra med min applikation. Eller rättare sagt jag ville göra lite FÖR mycket. Jag lutade mig mycket åt [Hattrick](https://www.hattrick.org/sv/) där jag ville spela matcher mot andra motståndare men i det stora hela så blev detta lite för mycket och jag fick prioritera om vad som var viktigast. Därför kunde jag ha gjort min vision och kravspecifikation bättre för det finns en enorm utvecklingspotential i applikationen som den är idag.

Även om jag har haft min iterations planering och planerat 20 timmar i veckan så har jag knappt fått ihop det. Vet inte om det har att göra med mina prioriteringar, andra kurser eller att jag inte har kommit in i livet som student eller om jag helt enkelt inte mäter tiden när jag sitter och grubblar över saker och ting.

Läromässigt har jag lärt mig att jag ska planera bättre och tänkta igenom ett stort projekt och bryta ner det i ännu mindre delar och inte bara ta allt för givet.

### Sammanfattning
Sammanfattningsvis så har jag klarat av nästan alla mina krav jag har på applikationen. Jag var väldigt orolig någonstans i mitten av projektet att jag hade tagit på mig för mycket nytt i och med hela full-stack applikationen och att jag ville lägga upp den live med ett domän-namn. Men jag är väldigt glad att jag lyckades göra allt som jag ville även om det skriker i fingrarna på att implementera fler features.


### Framtiden?
Jag har knappt hunnit stanna upp och tänkt på hur mycket jag har faktiskt lärt mig på bara några månader. Jag började från noll och inte förrän jag fick responsen tillbaka från användartestningen av mina vänner och bekanta som undrade om det verkligen var jag som hade gjort denna applikation som verkade så proffsig som lyset gick upp för mig.

Jag är väldigt stolt över det jag har åstadkommit under detta projekt och även detta år även om det säkerligen går att både skriva bättre kod och dokumentation så är jag väldigt nöjd med det jag har gjort.  
Jag lämnar in denna applikation som har otroligt mycket potential om vad man kan göra. Jag fick många förslag från användartesterna som jag kommer att jobba med i sommar några delar är:

* Ha en scout som reser och letar talanger och återkommer med 3-4 spelare som man kan signa.
* Ha ett serie-system
* Klubben ska ha egen ekonomi och fans
* Köpa och sälja/sparka spelare
* Ställa ut vilka spelare man vill spela med på en spelplan

En användare sa till och med att han skulle vilja köpa mer manager-poäng för att träna spelare snabbare och skippa väntetiden mellan matcherna som nu är 4 timmar.

Jag tar definitivt med mig React att jobba med och även själva MERN-stack modellen. Att jobba med [full-stack](https://skillcrush.com/2017/02/27/front-end-back-end-full-stack/) har lärt mig otroligt mycket om många delar inom webbutveckling och suget på att fortsätta med detta.

Det jag vill utveckla mer med mig själv är som jag skrev i de negativa erfarenheterna är att bli bättre på att dokumentera och tänka igenom mer noggrant vad/hur/när jag ska göra det jag ska göra.
 


