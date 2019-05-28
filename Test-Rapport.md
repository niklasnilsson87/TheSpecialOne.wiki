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