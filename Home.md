Welcome to the slutprojektWSP21 wiki!

p.s Heads up jag har varit väldigt o motiverad till att plugga på distans så jag hamnade väldigt mycket efter. Men för några dagar sedan så fick jag tillbaka min energi och försökte ta tillbaka allt som jag missade att göra. Som du kan tänka dig så var det också Webbserverprogrameringen. Men jag satt väldigt länge i tre dagar och gjorde mitt bästa för att få en bra sida som skulle visa mina egenskaper. Jag vet att det är några saker som missas som t.ex Relativitets tabell och Yardock men jag ville bara säga att jag siktar på ett C och uppåt så om det är massa saker som jag ska fixa för att upnå det så kan jag fixa alla :)

04-25



04-24
Idag jobbade jag med att att skapa två vyer, en för webbaplicationens hem sida där man skulle kunna se alla olika filmer som fanns att reviewa och en annan vy där man ska kunne se sin profile med alla filmer man har lagt in och sina reviews, samt kunna edita dessa genom att använda CRUD- funktioner / Update, som taler med min Databas. Jag la också till en form där man kunde skapa sina movies där man också kan lägga in bilder så att de sparas i public mappen och Routen sparas i min databas för senare användning när bilden ska displayas. Hade lite problem med detta men fick hjälp av Lara som också inte fick det vatt fungera tidigare och som fick hjälp av den andra läraren (kommer inte håg vad han hette). Så istället för att använda File.write så använde jag för FileUtils som är ett rubygem. Jag la också till en annan gem som heter Securerandom som gör att mina bild filer får ett random namn i min publicmapp. Detta gör att man inte kan hackare inte lätt kan hitta specifica bilder och gör det också möjligt för flera användare att lägga in bilder som har samma namn utan att koden mixar ihop dem. 


v.12
Idag jobbade jag med min inlog vy. Jag fokuserade på att fixa min login funktion med en lite dålig validering då man blir bort tagen från Webbaplication och kan inte komma tillbaka och testa igen men det är en bra start. Jag använde mig av lite CRUD-kod och fick webbaplicationen att skicka usernames och passwords till en server/databas där det kunde sparas för att authenticeras senare. Så det blev en ganska bra dag där jag kan nu enkelt och smidigt göra konton och skicka dem till servern och sedan logga in. Jag fixade ochså en public-mapp där jag lade min css-kod så min client kunde hämta informationen och göra min aplication inte död tråkig ut

v.10
Idag jobbade jag med att läsa på mer om missade presentationer och allmänt läste på igen hur CRUD funktionerna fungerade i SQL och hur man kunde inplementera dem i min kod för att göra den funktionell. Jag la också till några få vyer till, jag spendera min mesta tid att repetera och läsa på det jag hade missat från adra lektioner som te.x att försöka fixa en relativites tabell men jag har väldigt svårt att veta hur man gör en. 

v.8
Idag jobbade jag på att fixa min databas och göra klart den så alla reletions finns och jag kan börja designa min kod
En jobbig sak som jag har nu är att jag inte riktigt vet hur man gör reletions i db browser och försöker titta lite online hur man gör för jag fattar ju på papper och hur de borde fungera på datorn jag ska bara ta reda på hur man faktiskt gör det