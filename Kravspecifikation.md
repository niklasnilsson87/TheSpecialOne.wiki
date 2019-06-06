## Inledning

För att få en bättre fördela mina krav så lägger jag upp dom enligt MoSCoW metoden. Det är utifrån en mall där man tydligare ser vad som ska vara implementerat och vad som inte är helt nödvändigt i applikationen.  
M - Must, Krav som måste finnas i applikationen.  
S - Should, Krav som borde vara med men det är inget som applikationen står och faller på.  
C - Could, Krav som kan användas i applikationen men som inte påverkar något annat i applikationen.  
W - Would, Krav som jag vill ha med men det kommer att påverka hela applikationen kan implementeras senare.  

Prioritetsskala : Mycket låg, Låg, Medel, Hög 

## Must

| ID |  Beskrivning                                             | Typ | Prioritet| status    | Test      |
|:--:|:---------------------------------------------------------|:---:|:---------|:----------|:---------:|
|1   |Användaren bli mottagen på startsidan med bild och välkomsttext|  M |Låg   |Klart   | [Klient-test / Användartest](https://github.com/1dv430/nn222ia-project/wiki/Test-Specifikation) |
|2   |Applikationen ska ha en Home, Manager, Player, Matches och Training sida|M  |   Hög  |Klart   | [Klient-test / Användartest](https://github.com/1dv430/nn222ia-project/wiki/Test-Specifikation) |
|3  |Användaren ska kunna navigera mellan olika sidor via en navigerigsmeny|  M  |   Hög    |Klart   | [Klient-test / Användartest](https://github.com/1dv430/nn222ia-project/wiki/Test-Specifikation) |
|4   |Användaren ska kunna registrera sig och logga in/ut.      |  M  |   Hög    |Klart | [Klient-test / Användartest / Server-test](https://github.com/1dv430/nn222ia-project/wiki/Test-Specifikation)|
|5   |Användaren ska få tillgång till sitt eget lag med spelare under Players-sidan.|M|Hög    |Klart   | [Klient-test / Användartest / Server-test](https://github.com/1dv430/nn222ia-project/wiki/Test-Specifikation) |
|6   |Användarens lag ska kunna spela matcher mot andra lag på Matches-sidan.|  M  |  Hög |Klart   | [Användartest / Server-test](https://github.com/1dv430/nn222ia-project/wiki/Test-Specifikation) |
|7   |Användaren ska få poäng om man vinner / spelar lika mot motståndaren.|  M  |   Hög    |Klart   | [Användartest / Server-test](https://github.com/1dv430/nn222ia-project/wiki/Test-Specifikation) |
|8   |Spelarna i lagen ska vara unika genererade personas       |  M  |   Medel  |Klart   | [Användartest](https://github.com/1dv430/nn222ia-project/wiki/Test-Specifikation) |
|9   |Applikationen ska vara en Progressive Webb App.           |  M  |   Låg    |Klart   | [Användartest](https://github.com/1dv430/nn222ia-project/wiki/Test-Specifikation) |
|10   |Applikationen ska kunna spara ditt lag i en databas       |  M  |   Hög    |Klart   | [Klient-test / Användartest / Server-test](https://github.com/1dv430/nn222ia-project/wiki/Test-Specifikation) |
|11   |Applikationen ska visa spelade matcher på Matches-sidan   |  M  |  Medel   |Klart   | [Användartest](https://github.com/1dv430/nn222ia-project/wiki/Test-Specifikation) |

## Should

| ID |  Beskrivning                                             | Typ | Prioritet| status    | Test      |
|:--:|:---------------------------------------------------------|:---:|:--------:|:----------|:---------:|
|12  |Användaren ska kunna träna sina spelares egenskaper på Training-sidan|  S  |Hög        |Klart   |[Användartest / Server-test](https://github.com/1dv430/nn222ia-project/wiki/Test-Specifikation) |
|13  |Applikationens Manager-sida ska innehålla info som är redigerbar för användaren|S|Hög   |Klart   | [Användartest / Server-test](https://github.com/1dv430/nn222ia-project/wiki/Test-Specifikation) |
|14  |Spelarna ska ha en unik genererad avatar.                 |  S  |    låg   |Ej påbörjad| Ej testad |
|15  |Applikationen ska generera en tabell efter poängsystem.   |  S  |    Låg   |Ej påbörjad| Ej testad |
|16  |Applikationen ska använda sig utav en spelmotor.          |  S  |Mycket Låg|Klart   | [Användartest](https://github.com/1dv430/nn222ia-project/wiki/Test-Specifikation)|

## Could

| ID |  Beskrivning                                               | Typ | Prioritet| status    | Test      |
|:--:|:-----------------------------------------------------------|:---:|:---------|:----------|:---------:|
|17  |Användaren ska kunna skicka meddelande till andra användare på Manager-sidan.|  C|Låg    |Klart   | [Klient-test / Användartest / Server-test](https://github.com/1dv430/nn222ia-project/wiki/Test-Specifikation) |
|18  |Användaren ska kunna ställa upp sina spelare på en spelplan.|  C  |Mycket Låg|Ej påbörjad| Ej testad |
|19  |Applikationen ska ha en Leaderbords-sida som listar vem som har flest poäng.|C|Mycket Låg|Ej påbörjad|Ej testad|

## Would

| ID |  Beskrivning                                             | Typ | Prioritet| status    | Test      |
|:--:|:---------------------------------------------------------|:---:|:---------|:----------|:---------:|
|20  |Användarens lag ska ha en egen fanklubb med medlemmar.    |  W  |Mycket Låg|Ej påbörjad| Ej testad |
|21  |Användaren ska kunna köpa och sälja spelare.              |  W  |Mycket Låg|Ej påbörjad| Ej testad |
|22  |Användaren ska få tillgång till egen ekonomi.             |  W  |Mycket Låg|Ej påbörjad| Ej testad |
|23  |Applikationen ska ha ett forum.                           |  W  |Mycket Låg|Ej påbörjad| Ej testad |
|24  |Applikationen ska ha ett seriesystem.                     |  W  |Mycket Låg|Ej påbörjad| Ej testad |
