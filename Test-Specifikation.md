## Test Plan

### Info
* Automatiska enhetstester för att testa serverdelen.
* Manuella tester där jag kommer att skriva testfall kontra det förväntade utfallet på klientdelen.
* Användartester där jag kommer att låta en annan person testköra min applikation där jag sitter bredvid och antecknar synpunkter, vad använder tycker om gränssnittet och vad som kan gå fel i applikationen.

### Verktyg
* Supertest - Används för anrop
* Mocha - Ramverk för testning
* Chai - Exekvering av tester

## Testfall som kommer att testas med enhetstester mot servern

### 1. Testfall Autentisering
1.1 **Testfall M.1 Registrering**
   * Testa om response status är 200.
   * Testa om response är ett objekt med namn, email, lagnamn, beskrivning, fav-lag och fav-spelare.
   * Testa om response skickar felmeddelande "Please enter all fields" om något eller alla fält är tomma.
   * Testa om response skickar felmeddelande "User already exist" om användarens email redan finns i databasen.
   * Testa att lösenordet blir hashat innan det sparas upp i databasen.
   * Testa om användaren får en token.

1.2 **Testfall M.1 Login**
   * Testa om response status är 200 om login lyckas.
   * Testa om response status är 400 om login misslyckas.
   * Testa om response skickar felmeddelande "User does not exist" om ingen användare hittas i DB.
   * Testa om response skickar felmeddelande "Please enter all fields" om inte användarnamn eller lösen skickas.
   * Testa om response skickar felmeddelande "Invalid credentials" om lösenordet inte matchar med det i DB.
   * Testa om response skickar objekt tillbaka med id, namn, email och lagnamn till klienten.

***
### 2 Testfall mot server api/players
2.1 **Testfall M.2 Server api/players**
   * Testa om response status är 200 om spelarna kan hämtas.
   * Testa ifall response är en array av spelare.
   * Testa ifall response skickar tomt objekt ifall spelare inte finns.
***
### 3. Testfall mot server api/comment/
3.1 **Testfall C.17 Server api/comment/**
   * Testa om response är 200 om kommentarer kan hämtas.
   * Testa om response returnerar en array av kommentarer till användaren.
   * Testa om response är ett tomt objekt om det inte finns några kommentarer att hämta.
   * Testa om response skickar felmeddelande "Did you forget to write something?" om inte användaren har skrivit in någon kommentar. 
***
### 4. Testfall mot server api/edit
4.1 **Testfall M.3 Server api/edit**
   * Testa om response status är 200.
   * Testa ifall response är en array av användare från databasen.
   * Testa ifall response skickar tomt objekt ifall inga användare finns.  

4.2 **Testfall M.12 edit manager**
   * Testar ifall response updaterar managerns profil och sparar i databasen.

***

## Testfall som kommer att testas med manuella tester
De manuella testerna kommer att fokusera på användargränssnittet, navigeringen och privata routes på klientdelen.

### 1.1 Testfall Registrering M.1  

Förutsättning: Användaren är inte registrerad på sidan. 

**Test steg**
* Startar när man hamnar på landningssidan
* Användaren klickar på knappen registrera
* Användaren skriver in sina uppgifter i varje fält
* Användaren klickar på knappen submit team

**Förväntat**
* Systemet visar landningssidan där man kan välja att logga in eller registrera
* Systemet omdirigerar användaren till en registreringssida
* Systemet visar registrerings sidan med inputfält som måste fyllas i
* Systemet validerar inputfälten och skapar en ny användaren och nytt lag
* Systemet omdirigerar användaren till landningssidan för inlogg
***
### 2.1 Testfall Inlogg M.1

Förutsättning: Användaren är registrerad på sidan med användarnamn: nikke@gmail.com, lösenord: 123456

**Test steg**
* Startar när användaren startar applikationen
* Användaren skriver in "nikke@gmail.com" i användarnamn och "123456" i lösenords fälten
* Användaren klickar på login knappen

**Förväntat**
* Systemet visar landningssidan där man kan välja att logga in eller registrera
* Systemet validerar inloggningsuppgifterna
* Systemet hittar uppgifterna och omdirigerar till startsidan för laget
***
### 3.1 Testfall Egna spelare M.2

Förutsättning: Användaren är registrerad på sidan med användarnamn: nikke@gmail.com, lösenord: 123456 och har loggat in.

**Test steg**
* Startar när användaren har loggat in på sidan.
* Användaren klickar på "players" uppe i navigeringsmenyn.

**Förväntat**
* Systemet visar home sidan för användaren.
* Systemet hämtar de 14 spelare från databasen som är knutet till användaren.
* Klienten visar varje spelare som ett kort med namn, ålder, födelsedag, land, lag och listar de attributer som spelaren har.
***
