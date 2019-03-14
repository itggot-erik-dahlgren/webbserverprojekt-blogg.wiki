2019-02-07

Vad har jag gjort?
Jag har skapat en basic mappstruktur. Layout och index slim filer. Jag har försökt att skapa en databas för användare som ska inkludera lösenord andvändarnamn id och email. Jag har gjort ett sekvensdiagram för inloggnings sidan.

Vilka problem?
Jag har svårt att ens börja.

Vad ska du göra nästa gång?
Jag ska försöka att göra mitt inloggningssystem, med sessions. Efter det kanske arbeta på generella designen på sidan och försöka att kopiera min CRUD kod som referens till hur man skapar användare.

2019-02-21

Vad har jag gjort?
Utvecklat inloggningssystemet

Vilka problem?
När lösenordet stämmer överens med SQL databasen så får jag felet "NameError at /inlogg/verify".

Vad ska du göra till nästa gång?
Fixa inloggningssystemet.

2019-02-28

Vad har jag gjort?
Jag har arbetat på inloggningssystemet. Jag märkte att lösenordet i databasen behöver vara krypterat för kunna jämföra lösenord på sidan.

Vilka problem?
Syntax error i create account del av kod.

Vad ska du göra till nästa gång?
Jag ska fixa syntaxerroret och helt fixa inloggningssystemet. 

2019-03-07
Vad har jag gjort?
Jag har fixat min profilsida med sessions. Dock fungerar inte min unika sida på flera konton. Jag har gjort så att användare kan lägga ut posts i en databas. 

Vilka problem?
Min kod som försöker göra en unik profilsida redirect("/profile/:Username") verkar inte fungera. Ska investigera nästa lektion. 

Vad ska du göra till nästa gång?
Jag ska fixa så att flera användare kan ha unika profilsidor. Jag ska fixa så att flera användare kan posta inlägg på sina profilsidro och dessa inlägg ska vara synliga på sidan.

2019-03-14
Vad har jag gjort?
Jag tror jag lyckades med redirect(":id/profile") delen av min kod. Jag lade till kolumner i posts tabellen i databasen. Jag gjorde det möjligt att gå till profle sidan med mindre klick även om just nu kan man komma in utan vara inloggad.

Vilka problem?
Man kan komma in utan vara inloggad i profile sidan, vet inte riktigt hur jag ska lösa detta. Jag vill kunna printa ut mina post inlägg, har svårt att förstå hur. Det är generellt sätt svårt att hitta information om hur man löser sådana problem utan att fråga konstant andra.

Vad ska du göra till nästa gång?
Visa upp inlägg, kunna redigera inlägg, ta bort inlägg. Jag vill ha en stop mekanism för att man måste vara inloggad.