## Enhetstestning på servern 7/6 -19

* Alla berörda testfall från testrapporten på serversidan och klientsidan.

![alt-text](https://github.com/1dv430/nn222ia-project/blob/master/document/testImg/serverTesting6-5.PNG "Test Login")
![alt-text](https://github.com/1dv430/nn222ia-project/blob/master/document/testImg/klientTesting5-6.PNG "Test Login")

## Användartestning 6/6 -19

Användarna är män i åldrar 22 till 45 år. En del med fotbollsintresse medans andra inte.

* Använde du dator eller mobil?
   * **Användare 1**: Dator
   * **Användare 2**: Dator
   * **Användare 3**: Mobil
   * **Användare 4**: Dator
   * **Användare 5**: Mobil
   * **Användare 6**: Mobil
   * **Användare 7**: Mobil

* Om mobil används, får du frågan om att installera appen?
   * **Användare 1**: -
   * **Användare 2**: -
   * **Användare 3**: Nej, jag besökte dock sajten i inkognito men eftersom jag redan avfärdat meddelandet i normal vy så dyker det inte upp igen (uppskattat!)
   * **Användare 4**: -
   * **Användare 5**: Inte frågan om installation (Iphone)
   * **Användare 6**: Inte frågan om installation (Iphone)
   * **Användare 7**: Ja

* Vilken webbläsare använde du dig av?
   * **Användare 1**: Chrome
   * **Användare 2**: Firefox
   * **Användare 3**: Chrome för android
   * **Användare 4**: Chrome
   * **Användare 5**: Safari
   * **Användare 6**: Safari
   * **Användare 7**: Chrome

* Har du använt någon liknande applikation innan?
   * **Användare 1**: Ja men det var många år sedan
   * **Användare 2**: Nej
   * **Användare 3**: Nej
   * **Användare 4**: Ja
   * **Användare 5**: Ja
   * **Användare 6**: Nej
   * **Användare 7**: Ja

* I så fall vilken?
   * **Användare 1**: Kommer inte ihåg vad den hette. Det var ett Facebook spel.
   * **Användare 2**: -
   * **Användare 3**: -
   * **Användare 4**: Kändes som Championship Manager från 2002
   * **Användare 5**: Top Manager
   * **Användare 6**: -
   * **Användare 7**: Top Manager

* Var det tydligt vad appen handlade om?
   * **Användare 1**: Ja det tycker jag
   * **Användare 2**: Ja
   * **Användare 3**: Ja
   * **Användare 4**: Ja
   * **Användare 5**: Ja
   * **Användare 6**: Ja
   * **Användare 7**: Ja relativt tydligt.

* Var det lätt att hitta?
   * **Användare 1**: Ja
   * **Användare 2**: Ja
   * **Användare 3**: Ja
   * **Användare 4**: Bra överblick över de olika menyerna från startmenyn samt beskrivning på startmenyn vad man kan förvänta sig och göra i de olika undermenyerna.
   * **Användare 5**: Ja
   * **Användare 6**: Japp
   * **Användare 7**: Ja det var superlätt.

* Var det något speciellt med gränssnittet du reagerade på?
   * **Användare 1**: Vid 0 träningspoäng så är knappen på träningssidan fortfarande grön.
   * **Användare 2**: Placeholder på "Change Description" måste man ta bort. Kan upplevas störande, Man kan skriva sin Description hur långt som helst.
   * **Användare 3**: Good looking fade på startsidan. Enkel navigering, tydligt med kort-liknande rutor när jag loggat in.
   * **Användare 4**: Älskar nostalgi känslan mot Championship manager som man spelade i ungdomen.
   * **Användare 5**: Inget speciellt.
   * **Användare 6**: Snyggt gränssnitt.
   * **Användare 7**: Näe inget speciellt jag reagerade på.

* Önskemål om användning?
   * **Användare 1**: Logiskt och bra.
   * **Användare 2**: Inget speciellt.
   * **Användare 3**: Inget speciellt.
   * **Användare 4**: Det skulle vara roligt om man kunde sända ut scouter för x antal poäng för att värva nya spelare, vi vill alla hitta den nya Messi.
   * **Användare 5**: Skulle vilka se vilken position spelarna har på träningen så man vet vad man ska öka.
   * **Användare 6**: Matchpauser.
   * **Användare 7**: Att kunna ändra lösenord och kunna köpa mer poäng.

* Hittade du eventuella fel?
   * **Användare 1**: Träning-sida användaren klickar på plustecknet sedan klickar på en annan minustecken. låser allt tar 
       bort skicka knappen kan låsas upp via plustecken.
   * **Användare 2**: Man kan skicka en tom kommentar.  
CSS blir inte cashat i offline vid en hot reload.  
Träning sida. Uppdaterar spelare och byter spelar innan man skickar så dras det poäng som försvinner.  
Träning sida. Trycker på plus knappen trycker på minus på en annan så försvinner send knappen. Jag löste det genom att klicka på plus igen så kommer "send" knappen tillbaka.
   * **Användare 3**: Lite svårt att navigera i mobilmenyn om man inte har bra precision. Fick inget meddelande om att mina skills har "skickats" efter att jag uppgraderade en spelare. Fick felmeddelande när jag tittade på tidigare matcher på sidan Matches.
   * **Användare 4**: Man måste använda "scrollen" på datormusen för att ta sig upp och ner på sidan, saknas "siddragare". Jag får 10 träningspoäng varje gång jag går in på träningsmenyn.
   * **Användare 5**: Ingenting som användaren tänkte på
   * **Användare 6**: Spelarna i laget kom från olika länder, kanske orealistiskt att inte några kom från samma land. annars är det en välgjord app.
   * **Användare 7**: Skrev fel lösenord när jag skapade användare så jag var tvungen att göra en ny. Validering på lösenord saknades.

## *Summering av användartester*

Överlag så är det en välfungerande app med några små fel som jag ska rätta till i tabellen under. Vissa fel är egentligen bara önskemål, så som scrollen är medvetet borttaggen och att spelarna kommer från olika länder. Intressant att se på mobilanvändarna att inte min PWA fungerar som det ska för Iphone och safari. Men fungerar utmärkt på min android både med Chrome och Samsung internet.

| Bug | Beskrivning | Åtgärd| Status | Kommentar |
|:---:|:-----------:|:------:|:------:|:--------:|
| Tränings sida | Uppdaterar spelare och byter spelar innan man skickar så dras det poäng som försvinner. | Åtgärdad | OK | Problemet åtgärdat genom att man inte kan byta spelare när man är inne och uppdaterar spelaren.|
| Tränings sida | Trycker på plus knappen trycker på minus på en annan så försvinner send knappen. | Ej Åtgärdad | OK | Detta är en liten bug som går att förbise i detta läge ingen annan har haft problem med detta och användaren fixa detta själv genom att klicka på någon annan plusknapp på spelaren så dyker "send" knappen upp igen.|
| Tränings sida | Jag får 10 träningspoäng varje gång jag går in på träningsmenyn.| Åtgärdad | OK | Poängen uppdaterades inte korrekt i databasen vilket gjorde att användaren kunde gå fram och tillbaka på träningssidan och uppgradera spelare utan att det påverkade poängen.|
| Matches sida| Fick felmeddelande när jag tittade på tidigare matcher på sidan Matches.| Åtgärdad | OK | Klick eventet hittade inte "name" attributet på rätt span så det är åtgärdat nu.|
| Manager sida | Man kan skicka en tom kommentar. | Åtgärdat | OK | Blockat användaren från att skicka tomma kommentarer och visar felmeddelande om man bara skickar in blanksteg.|
| Landning sida | Validering på lösenord saknades.| Åtgärdat | OK | Nu finns verifiering av lösenord när man skapar användare så man inte råkar skriva fel lösenord.|
| Alla sidor | CSS blir inte cashat i offline vid en hot reload. | Ej åtgärdat | / | Sidan fungerar bra i offline läge när man stänger av wifi kan man fortfarande klicka sig vidare och titta på spelare och manager osv men tappar CSS om man tvingar sidan att ladda om. Problem som jag vet om men som inte applikationen står och faller på.| 

***

## Enhetstestning på servern 18/5 -19

* Testfall 1.2 M.1 Login

![alt-text](https://github.com/1dv430/nn222ia-project/blob/master/document/testImg/testning18-4Login.PNG "Test Login")

### Förbättringspunkter

* Bättre validering utav inkommande data
* Förbättra meddelande som skickas till klienten

## Analys
Systemet är i god form och skickar felmeddelande som det ska även om det kan finnas förbättringar.
Systemet tar hand om de delar där användaren skickar fel indata eller inget indata.
Respons status kan vara diskonterbart om man ska skicka 400 eller en annan statuskod för felhantering.

***

## Enhetstestning på servern 2/5 -19

* Testfall 1.1 M.1 Registrering

![alt-text](https://github.com/1dv430/nn222ia-project/blob/master/document/testImg/testning2-5Registrering.PNG "Test Registrering")

### Förbättringspunkter

* Bättre validering utav inkommande data.

## Analys
Systemet fungerar bra och skickar felmeddelanden som den ska till klienten. Valideringen kan förbättras genom en annan typ av validator som senare kan användas på klient-sidan. Fick bättre struktur på koden genom denna testning eftersom jag fick bryta ut flera funktioner för att kunna testa dessa.

***

## Enhetstestning på servern 24/5 -19

* Alla berörda testfall från testrapporten på serversidan.

![alt-text](https://github.com/1dv430/nn222ia-project/blob/master/document/testImg/testing24-5.PNG "Test24/5")

### Förbättringspunkter

* Ta bort de registrerade användarna från testningen i databasen efter varje test.
* Ta bort kommentarerna från testningen i databasen efter varje test.

## Analys
Testningen fungerar bra förutom att jag inte kan få bort användarna och kommentarerna i databasen efter varje testning. Annars svarar den som jag vill med felmeddelanden upp till klienten. Har även knutit alla till kravspecifikationen med id från denna.

## Testning på klienten 28/5 -19

* Alla berörda testfall från testrapporten på klientsidan.

![alt-text](https://github.com/1dv430/nn222ia-project/blob/master/document/testImg/klientTesting27-5.PNG "Test28/5")

### Förbättringspunkter

* Inget speciellt att anmärka

## Analys
Testningen går ut på att en webdriver navigerar sig igenom mina sidor och utför olika uppgifter som är kopplade till kraven i kravspecifikationen. Detta är ett bra sätt att veta om mina routes fungerar som de ska och att man kan göra kommentarer mm.