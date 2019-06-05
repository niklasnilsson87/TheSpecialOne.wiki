## Enhetstestning på servern 18/4 -19

* Alla berörda testfall från testrapporten på serversidan och klientsidan.

![alt-text](https://github.com/1dv430/nn222ia-project/blob/master/document/testImg/serverTesting6-5.PNG "Test Login")
![alt-text](https://github.com/1dv430/nn222ia-project/blob/master/document/testImg/klientTesting5-6.PNG "Test Login")

## Användartestning 6/5 -19

* Har du använt någon liknande applikation innan?
   * **Användare 1**: Ja men det var många år sedan
   * **Användare 2**: Nej
   * **Användare 3**: Nej

* I så fall vilken?
   * **Användare 1**: Kommer inte ihåg vad den hette. Det var ett Facebook spel.
   * **Användare 2**: -
   * **Användare 3**: -

* Vilken webbläsare använde du dig av?
   * **Användare 1**: Chrome
   * **Användare 2**: Firefox
   * **Användare 3**: Chrome för android

* Använde du dator eller mobil?
   * **Användare 1**: Dator
   * **Användare 2**: Dator
   * **Användare 3**: Mobil

* Om mobil används, får du frågan om att installera appen?
   * **Användare 1**: -
   * **Användare 2**: -
   * **Användare 3**: Nej, jag besökte dock sajten i inkognito men eftersom jag redan avfärdat meddelandet i normal vy så dyker det inte upp igen (uppskattat!)

* Var det tydligt vad appen handlade om?
   * **Användare 1**: Ja det tycker jag
   * **Användare 2**: Ja
   * **Användare 3**: Ja

* Var det lätt att hitta?
   * **Användare 1**: Ja
   * **Användare 2**: Ja
   * **Användare 3**: Ja

* Var det något speciellt med gränssnittet du reagerade på?
   * **Användare 1**: Vid 0 träningspoäng så är knappen på träningssidan fortfarande grön.
   * **Användare 2**: Placeholder på "Change Description" måste man ta bort. Kan upplevas störande, Man kan skriva sin Description hur långt som helst.
   * **Användare 3**: Good looking fade på startsidan. Enkel navigering, tydligt med kort-liknande rutor när jag loggat in.

* Önskemål om användning?
   * **Användare 1**: Logiskt och bra
   * **Användare 2**: Inget speciellt
   * **Användare 2**: Inget speciellt

* Hittade du eventuella fel?
   * **Användare 1**: Träning-sida användaren klickar på plustecknet sedan klickar på en annan minustecken. låser allt tar 
       bort skicka knappen kan låsas upp via plustecken.
   * **Användare 2**: Man kan skicka en tom kommentar.  
CSS blir inte cashat i offline vid en hot reload.  
Träning sida. Uppdaterar spelare och byter spelar innan man skickar så dras det poäng som försvinner.  
Träning sida. Trycker på plus knappen trycker på minus på en annan så försvinner send knappen.
   * **Användare 3**: Lite svårt att navigera i mobilmenyn om man inte har bra precision. Fick inget meddelande om att mina skills har "skickats" efter att jag uppgraderade en spelare. Fick felmeddelande när jag tittade på tidigare matcher på sidan Matches.

***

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

* Inget speciellt att anmärka

## Analys
Testningen går ut på att en webdriver navigerar sig igenom mina sidor och utför olika uppgifter som är kopplade till kraven i kravspecifikationen. Detta är ett bra sätt att veta om mina routes fungerar som de ska och att man kan göra kommentarer mm.