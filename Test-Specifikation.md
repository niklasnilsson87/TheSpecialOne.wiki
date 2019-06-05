## Test Plan

### Info
* Automatiska enhetstester för att testa serverdelen och klientdelen.
* Användartester där jag kommer att låta några personer testköra min applikation och även skicka med ett formulär med frågor som de ska besvara.

### Verktyg
* Supertest - Används för anrop
* Selenium Webdriver - Ramverk för testning på klientsidan
* Mocha - Ramverk för testning
* Chai - Exekvering av tester

## Testfall enhetstester mot servern

### 1. Testfall Autentisering
1.1 **Testfall Registrering, Krav M.1**
   * Testa om response status är 200.
   * Testa om response är ett objekt med namn, email, lagnamn, beskrivning, fav-lag och fav-spelare.
   * Testa om response skickar felmeddelande "Please enter all fields" om något eller alla fält är tomma.
   * Testa om response skickar felmeddelande "User already exist" om användarens email redan finns i databasen.
   * Testa att lösenordet blir hashat innan det sparas upp i databasen.
   * Testa om användaren får en token.

1.2 **Testfall Login, Krav M.1**
   * Testa om response status är 200 om login lyckas.
   * Testa om response status är 400 om login misslyckas.
   * Testa om response skickar felmeddelande "User does not exist" om ingen användare hittas i DB.
   * Testa om response skickar felmeddelande "Please enter all fields" om inte användarnamn eller lösen skickas.
   * Testa om response skickar felmeddelande "Invalid credentials" om lösenordet inte matchar med det i DB.
   * Testa om response skickar objekt tillbaka med id, namn, email och lagnamn till klienten.

***
### 2 Testfall mot server api/players
2.1 **Testfall Server api/players, Krav M.2**
   * Testa om response status är 200 om spelarna kan hämtas.
   * Testa ifall response är en array av spelare.
   * Testa ifall response skickar tomt objekt ifall spelare inte finns.
***
### 3. Testfall mot server api/comment/
3.1 **Testfall Server api/comment/, Krav C.17**
   * Testa om response är 200 om kommentarer kan hämtas.
   * Testa om response returnerar en array av kommentarer till användaren.
   * Testa om response är ett tomt objekt om det inte finns några kommentarer att hämta.
   * Testa om response skickar felmeddelande "Did you forget to write something?" om inte användaren har skrivit in någon kommentar. 
***
### 4. Testfall mot server api/edit
4.1 **Testfall Server api/edit, Krav M.3**
   * Testa om response status är 200.
   * Testa ifall response är en array av användare från databasen.
   * Testa ifall response skickar tomt objekt ifall inga användare finns.  

4.2 **Testfall edit manager, Krav M.12**
   * Testar ifall response uppdaterar managerns profil och sparar i databasen.

***

## Testfall enhetstester mot Klienten med webdriver
### 5. Testfall Landnings sida
5.1 **Testfall Landningsida, Krav M.1**  
* Ska navigera till www.thespecialone.se
* Ska ha 2st navlänkar
* Navlink 1 ska vara Login
* Navlink 2 ska vara Register
***
### 6. Testfall Login
6.1 **Testfall Login Användare, Krav M.2**
* Ska logga in användare Kalle Karlsson
* Inloggad användare ska vara Kalle Karlsson
* Navlink 1 ska vara Home
* Navlink 2 ska vara Manager
* Navlink 3 ska vara Players
* Navlink 4 ska vara Matches
* Navlink 5 ska vara Training
* Ska finnas en logout knapp i navigeringsmenyn.
***
### 7. Testfall Spelar sida
7.1 **Testfall Player Sida, Krav M.3**
* Navigera till Player sidan
* Första spelaren ska ha "Aggression" som ett attribut
* Andra spelaren ska ha "Aggression" som ett attribut
* Första spelarens namn ska vara Ivan Logan
* Andra spelarens namn ska vara Landon Falsini
***
### 8. Testfall Manager sida
8.1 **Testfall Manager Sida, Krav S.12, C.16**
* Ska navigera till Manager sidan
* Ska finnas ett manager kort med Kalle Karlsson som rubrik
* Ska ha en knapp "Edit profile"
* Posta en kommentar "Selenium Webdriver" till Kalles kommentarer
***
### 9. Testfall Träning sida
9.1 **Testfall Träning Sida, Krav S.11**
* Ska navigera till Training sida
* Ska visa användarens "training points"
* Ska visa en lista med spelare
* Ska visa en lista med spelare där den första spelarens namn är Ivan Logan
***
### 10. Testfall Matches sida
10.1 **Testfall Matches Sida**
* Ska navigera till Matches sida
* Ska visa en lista med lag
* Ska visa en lista med lag där det första lagnamnet är "Janglers IF"
* Ska visa en lista med lag där det första användarnamnet är "Niklas Nilsson"

## Användartester

Formulär att skicka med till testgruppen.

* Används dator eller mobil enhet?
* Om mobil används, får du frågan om att installera appen?
* Har du använt någon liknande applikation innan?
* I så fall vilken?
* Vilken webbläsare använde du dig av?
* Var det tydligt vad appen handlade om?
* Var det lätt att hitta?
* Var det något speciellt med gränssnittet du reagerade på?
* Önskemål om användning?
* Hittade du eventuella fel?

