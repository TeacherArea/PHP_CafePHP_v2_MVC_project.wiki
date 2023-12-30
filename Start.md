# Ett projekt i Webbserverprogrammering 1
**Nivå**: Gymnasie

**Projektnamn**: Cafe PHP v2

**Länk till wiki**: [Café PHPs wiki](https://github.com/TeacherArea/PHP_CafePHP_v2_MVC_project/wiki)

Cafe PHP v2 är ett praktiskt projekt som syftar till att ge elever erfarenhet av att bygga och hantera server-sidans logik för en webbapplikation.

## Projektet inkluderar i förhållande till Skolverkets krav
1. **Dokumentation**. Både i kod (vanliga kommentarer och med externa verktyg som PHPDoc) samt att använda projektets README-fil och GitHubs wiki.

2. **Projektstrukturer**. Projektet följer MVC (Model-View-Controller) för att organisera koden.

3. **Kodstandarder**: PSR för PHP, vilket inkluderar riktlinjer för kodformatering, namnkonventioner och autoladdning. Genom att använda en editor, som VSCode, och installera tillägg som "PHP Sniffer & Beautifier", "PHP Intelephense", "PHP Debug", eller liknande får man hjälp att undvika de värsta fallgroparna.

4. **Säkerhet**. Detta inkluderar skydd mot
    1. XSS (Cross-Site Scripting)
    2. CSRF (Cross-Site Request Forgery)
    3. SQL-injektion.
    4. användning av ramverk med inbyggda säkerhetsfunktioner.

5. **Felsökning** och **loggning**.

6. **Testning**. Detta inkluderar enhetstestning, integrationstestning och andra testmetoder.

## Dessutom behandlas
1. _Prestandaoptimering_, vilket inluderar ämnen som cachning, databasoptimering och asynkron bearbetning.

2. _Versionskontroll_, och arbetet med branches, commits med meningsfulla meddelanden, merge och rebase.

3. _Leverans_ (CI/CD). Kontinuerlig integration och leverans med verktyg som Jenkins, Travis CI eller GitHub Actions.

## Generell arbetsgång

1. Projektet startar med en grundläggande frontend-layout, inspirerad av en mall från [www.w3schools.com](https://www.w3schools.com/css/css_rwd_templates.asp) för att simulera ett realistisk arbetsflöde där en (fikitiv) frontend-utvecklare överlämnat sitt arbete, och där det nu är dags att koncentrerar sig på backend-utveckling. Varsam revidering, tillägg och funktioner – som användning av semantiska element, kodseparereing, menyhantering samt vissa användning av Bootstrap – har bearbetats om från den ursprungliga mallen (OBS: sådan revidering ska genomföras av samtliga elever oavsett mall du använder dig av, det går inte att "skylla" på någon annan för felaktigheter).

2. Projektet ska använda GitHub för versionshantering och dokumentation. Detta bör planeras och påbörjas från start. För utvecklingsserver används XAMPP.

### själva kodarbetet kan se ut ungefär så här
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
9. Testfasen