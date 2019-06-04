## Användartestning
person 1

#### Användare 2 använder sig av dator

* Har du använt någon liknande applikation innan?
   * Ja men det var många år sedan

* I så fall vilken?
   * Kommer inte ihåg vad den hette. Det var ett Facebook spel.

* Vilken webbläsare använde du dig av?
   * Chrome

* Var det tydligt vad appen handlade om?
   * Ja det tycker jag

* Var det lätt att hitta?
   * Ja

* Var det något speciellt med gränssnittet du reagerade på?
   * Nej inget speciellt
   * Vid 0 poäng så är knappen på träningssidan fortfarande grön.

* Önskemål om användning?
   * Logiskt och bra

* Hittade du eventuella fel?
   * Träning-sida användaren klickar på plustecknet sedan klickar på en annan minustecken. låser allt tar bort send 
     knappen kan låsas upp via plustecken.
***

#### Användare 3 använder sig av dator

* Har du använt någon liknande applikation innan?
   * Nej

* I så fall vilken?
   * -

* Vilken webbläsare använde du dig av?
   * Firefox

* Var det tydligt vad appen handlade om?
   * Ja det tycker jag

* Var det lätt att hitta?
   * Ja

* Var det något speciellt med gränssnittet du reagerade på?
   * Placeholder på change description måste man ta bort. Kan upplevas störande.
   * Man kan skriva sin description hur långt som helst.

* Önskemål om användning?
   * Nej

* Hittade du eventuella fel?
   * Man kan skicka en tom kommentar.
   * CSS blir inte cashat i offline
   * Träning sida. Uppdaterar spelare och byter spelar innan man skickar så dras det poäng som försvinner.
   * Träning sida. Trycker på plus knappen trycker på minus på en annan så försvinner send knappen.

## Enhetstestning på servern 18/4 -19

* Testfall 1.2 M.1 Login

![alt-text](https://github.com/1dv430/nn222ia-project/blob/master/document/testImg/testning18-4Login.PNG "Test Login")

### förbättringspunkter

* Bättre validering utav inkommande data
* Förbättra meddelande som skickas till klienten

## Analys
Systemet är i god form och skickar felmeddelande som det ska även om det kan finnas förbättringar.
Systemet tar hand om de delar där användaren skickar fel indata eller inget indata.
Respons status kan vara diskuterbart om man ska skicka 400 eller en annan statuskod för felhantering.

***

## Enhetstestning på servern 2/5 -19

* Testfall 1.1 M.1 Registrering

![alt-text](https://github.com/1dv430/nn222ia-project/blob/master/document/testImg/testning2-5Registrering.PNG "Test Registrering")

### Förbättringspunkter

* Bättre validering utav inkommande data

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

* -

## Analys
Testningen går ut på att en webdriver navigerar sig igenom mina sidor och utför olika uppgifter som är kopplade till kraven i kravspecifikationen. Detta är ett bra sätt att veta om mina routes fungerar som de ska och att man kan göra kommentarer mm.