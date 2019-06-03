### Analys av föregående iteration

Veckan började väldigt snårigt med svårigheter med att lägga upp applikationen i produktion. Efter några dagar så gjorde jag äntligen allting rätt. Nu ligger appen uppe på www.thespecialone.se med en reversed-proxy, med hjälp av nginx, framför där jag skaffat mig ett certifikat från Let´s Encrypt och den redirectar till https. Därigenom så fungerar service-workern som den ska så nu kan man ladda in appen trots att man är offline. Steget är mycket närmare nu till att göra en Progressive-web-app som jag drömde om i början på projektet. Har även denna vecka fokuserat på CSS och användarvänlighet, Gjort fler tester till alla routes på servern, och har börjat att göra tester på klientsidan i form utav selenium-webdriver där jag testar de olika routes och innehåll. Denna vecka ska mest fokusera på att få PWA att fungera och att göra tester samt ta hand om buggar.

| Krav           |ID   |  Uppgift                            | Status    | Skattad tid (min)     | Verklig tid (min)    |
|:---------------|-----|:------------------------------------|-----------|:---------------------:|:--------------------:|
|Projektkrav     | --  |Handledarmöte                        |Klart      |60                     |       60             |
|Funktionell krav| M.1 |Sätta upp välkomstsidan med bild och text|Klart  |180                    |       346            |
|Funktionell krav| M.9 |Få applikationen att fungera som en PWA|Klart    |260                    |       180            |
|Funktionell krav| S.16|Lägga till fler events till matchmotorn|Klart    |40                     |       60             |
|Projektkrav     | --  |Skriva tester på klient-sidan med selenium Webdriver|Klart|280           |       432            |
|Projektkrav     | --  |Se till så test tar bort användare som skapas av tester på serversidan|Klart|140|374            |
|Projektkrav     | --  |Ta hand om buggar från testning      |Klart      |200                    |       263            |
|Projektkrav     | --  |Arbete med dokumentation             |Klart      |40                     |       20             |
|                ||                                     |**Summa**       |**1200/ 20 timmar**    |**1735/28.55 timmar** |
|                ||                                     |Tid får föregående iteration |     |**1230/ 20.40 timmar**     |
|                ||                                     |**Total tid Projekt**        |     |**146.18 Timmar**          |

### Lista på Buggar från testning
* ~~Matchklocka ska visa "sekunder"~~
* ~~Vid match slut, visa vem som vann~~
* ~~Testningen som skapar användare ska automatiskt ta bort användare och spelare~~