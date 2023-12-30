## Möjlig arbetsgång

1. Projektet startar med en grundläggande frontend-layout, inspirerad av en mall från [www.w3schools.com](https://www.w3schools.com/css/css_rwd_templates.asp) för att simulera ett realistisk arbetsflöde där en (fikitiv) frontend-utvecklare överlämnat sitt arbete, och där det nu är dags att koncentrerar sig på backend-utveckling. Varsam revidering, tillägg och funktioner – som användning av semantiska element, kodseparereing, menyhantering samt vissa användning av Bootstrap – har bearbetats om från den ursprungliga mallen (OBS: sådan revidering ska genomföras av samtliga elever oavsett mall du använder dig av, det går inte att "skylla" på någon annan för felaktigheter).

2. Projektet ska använda GitHub för versionshantering och dokumentation. Detta bör planeras och påbörjas från start. För utvecklingsserver används XAMPP.

### kodarbetet (ungefär)
3. Efter den grundläggande kodsepareringen (där du skilt på html, css och js till egna filer/mappar) bör en grundläggande MVC-struktur skapas.
    1. gör dina filer till PHP-filer. Glöm inte lägga till en tom index.html i varje publik mapp!
    2. skilj ut header, navigering och footer och gör dem till template-filer, och infoga dem med require eller include.
    3. dela upp din struktur i några huvusakliga mappar. I din root ska till exempel finnas olika mappar för olika funktioner, databasdetaljer,  gränssnitt, etc (se vidare i wiki).
4. Skapandet av databas, och lämpliga tabeller.
5. Använda gränssnittet till att kommunicera med databasen (lämplig start kan vara på blog sidan, för att där lägga till användare, blogginlägg, kommentarer, etc).
6. Se till att MVC-logiken fungerar. Det innebär att användargränssnittet enbart kommunicerar med _Views_, som i sin tur kommunicerar med _Controllers_. _Models_ (sköter databasen) ska enbart kommunicera med _Controllers_.
7. Inkludera olika former av säkerhet. Dessa består av att kontrollera både användarbeteenden och användarinputs, samt styra databaskopplingar.
8. Du ska nu lägga till funktioner för blog (eller likannde), användarhantering, sessions.
9. Nu är det dags att ägna sig åt webshopen. Den ska kunna visa varor (eller liknande) från ett webapi, sortera efter kategori, hantera en enkel kassafunktion där användaren kan lägga till och ta bort varor, etc.
8. Implementera mail.php för kontaktformuläret, samt nödvändig säkerhet.
### testning
9. Testfasen