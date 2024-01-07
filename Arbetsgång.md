Denna sida beskriver den övergripande arbetsflödet som eleverna _kan_ följa under projektet. Varje steg är kritiskt för att bygga en fungerande och säker webbapplikation som möter de uppsatta målen.

## Meny för arbetsgång
1. [Starta med Frontend-Layout](#steg-1-starta-med-frontend-layout)
2. [Versionshantering och Dokumentation](#steg-2-versionshantering-och-dokumentation)
3. [Grundläggande struktur på väg mot en MVC-struktur](#steg-3-grundläggande-struktur-på-väg-mot-en-mvc-struktur)
4. [Databas och Tabeller](#steg-4-databas-och-tabeller)
5. [Kommunikation med Databasen](#steg-5-kommunikation-med-databasen)
6. [Inkludera olika former av säkerhet](#steg-6-inkludera-olika-former-av-säkerhet)
7. [Moduler](#moduler)
    1. [Blog](#steg-7-blog)
    2. [Webshop](#steg-8-webshop)
    3. [Bordsreservationer](#steg-9-bordsreservationer)
    4. [Kontaktformulär](#steg-10-kontaktformulär)
8. [Testning](#steg-11-testning)
9. [Utvärdering](#steg-12-utvärdering)
10. [Lansering](#steg-13-lansering-ingår-inte-i-kursen)


## Steg 1: Starta med Frontend-Layout

Projektet kan (som detta exempelprojekt) starta med en grundläggande frontend-layout. Välj själv vilken du vill, detta projekts front-end är inspirerat av en mall från [www.w3schools.com](https://www.w3schools.com/css/css_rwd_templates.asp). Orsaken till att göra så är för att simulera ett realistisk arbetsflöde där en (fikitiv) frontend-utvecklare nu överlämnat sitt arbete, och där det nu är dags att koncentrera sig på backend-utveckling.

Det betyder i detta läge att kontrollera så att koden för HTML, CSS och javascript verkligen är _tillräckligt_ korrekt. Med mallen från w3schools innebär det varsam revidering, där tillägg och funktioner har bearbetats om från den ursprungliga mallen.

Här är en lista på vad som gjorts med mallen när detta arbete kan anses (återigen) _tillräckligt_ klart (tanken är ju inte att ändra vad designern gjort mer än nödvändigt):

- införande av semantiska element för innehåll (har du glömt orsaken till semantiska element? Se kurslitteratur för WU1)
  - &lt;nav&gt;
  - &lt;section&gt;
  - &lt;label&gt; i formulär, eller alternativt som i detta fall lägga till aria-label="" då designern vill använda placeholder istället för label 
- korrekt införande av rubriker, då dessa _ska_ visa korrekt hierarki mellan rubriker
- kodseparereing (separerade filer för css, script)
- nerladdade bilder (för att göra dem lokala) och lägga till alt=""
- ändrad menyhantering (för fler sidor, och förbättrade funktioner)
- vissa tillägg av Bootstrap
- tillägg av två sidor: blog och webshop, samt innehåll som platshållare för olika formulär, webshopskort, knappar, en WSIWYG (tinyMCE), etc.

_OBS: sådan revidering ska genomföras av samtliga elever oavsett mall eller eget arbete som används_.

[Aktuell branch: frontend](https://github.com/TeacherArea/PHP_CafePHP_v2_MVC_project/tree/frontend) | [Tillbaka till menyn](#meny-för-arbetsgång)

## Steg 2: Versionshantering och Dokumentation

Detta projektet använder GitHub för versionshantering och dokumentation (för andra tekniska krav, se under _Tekniska krav, installation och förutsättningar_).

Du kan göra samma sak, eller välja att för utvecklingen enbart ha projektet lokalt (inte lika effektivt) och för dokumentationen använda den lite mer enklare dokumentationsmallen du hittar i Google Classroom. Tänk på att ditt projekt måste vara **public** för att använda wiki (betalversioner av GitHub ska kunna använda wiki ändå).

Oavsett vad du väljer: momentet bör planeras och påbörjas redan från start. Som du noterar i denna wiki är det ganska många sidor att göra, och kikar du i mallen för kursens Google Classrom, är det även där ganska omfattande moment det handlar om. Gör inte misstaget att lägga för lite tid på denna del.

[Tillbaka till menyn](#meny-för-arbetsgång)

## Steg 3: Skapa arkitektur och struktur (helst MVC)

Efter att ha separerat HTML, CSS och JavaScript i egna filer och mappar, är det dags att skapa en grundstruktur som leder mot en MVC-arkitektur (Model-View-Controller). MVC är en designmetodik som hjälper till att organisera din kod i modeller, vyer och kontrollers, vilket förenklar utveckling och underhåll av större applikationer.

1. **Konvertera Filer till PHP:** Gör om dina HTML-filer till PHP-filer för att kunna använda PHP:s server-side funktioner. Lägg till en tom `index.html` i varje publik mapp för att förhindra att filernas innehåll listas öppet.

2. **Organisera Mappstruktur:** Skapa en logisk mappstruktur i projektets root-mapp för att hålla isär olika typer av filer. Du kan ha mappar för modeller (som hanterar data), vyer (som presenterar innehåll till användaren) och kontrollers (som hanterar användarens interaktioner med applikationen). Inom varje mapp, lägg till filer som är relevanta för dess syfte.

3. **Skapa Templates:** Separera återanvändbara delar som header, navigering och footer från huvudsidorna. Omvandla dessa delar till PHP-templates och infoga dem i dina sidor med `require` eller `include`. Detta gör att du kan ändra dessa element centralt utan att behöva redigera varje sida individuellt. Tanken är att din index.php (ingångspunkten för applikationen) enbart ska innehålla referenser till olika filer. Du kan behöva göra om routingen. Testa så allt ser ut som tidigar.

4. Finslipa med några väl valda arrayer (kanske för visning av personalkort och menyer), globala variabler (kanske för företagsnamn och sidnamn) och lägg till finesser som anropa serverns klocka för att i footern alltid visa rätt år efter en Copyright symbol, etc.

För en mer detaljer om MVC-strukturen, se avsnittet "Arkitektur och struktur" i wikin. Om du väljer att använda den "Enkla strukturen", så var medveten om att detta kan vara tillräckligt för mindre projekt, men det är inte optimalt för större, mer komplexa system.

[Arkitektur och strukturer](https://github.com/TeacherArea/PHP_CafePHP_v2_MVC_project/wiki/Arkitektur-och-strukturer) | [Tillbaka till menyn](#meny-för-arbetsgång)

## Steg 4: Databas och Tabeller

I detta steg ska strukturen för databasen defineras, inklusive tabeller och deras attribut, som ska användas av modellen (Model) i MVC-arkitekturen.

1. **Skapa användarkonton:** Fundera över vilka kategorier/roller som ska använda databasen, och lägg sen till en användare som ges olika roller med rättigheter. För Café PHP är det
   1. **Utvecklare**. Roll: Admin, ska ha tillgång till alla rättigheter
   2. **Chef/ägare**. Roll: Management, ska har tillgång till drift och personal
   3. **Personal**. Roll: Writer, ska kunna sköta blogg och bordsreservationer
   4. **Medlem**. Roll: Member, ska kunna kommentera blogginlägg och beställa från webbshoppen

2. **Definiera Tabeller:** Identifiera de entiteter som din applikation behöver hantera, såsom användare, blogginlägg, kommentarer, produkter, etc. För varje entitet, skapa en tabell i databasen.

3. **Bestäm Attribut:** För varje tabell, definiera de attribut (eller fält) som behövs. Tänk på datatyper (som int, varchar, datetime, etc.), och om fältet kan vara NULL eller kräver ett unikt värde.

4. **Skapa Relationer:** Steget nämns här, men är inget kurskrav. Se vidare under "Databasen: tabeller och attribut".

5. **Normalisering:** Steget nämns här, men är inget kurskrav. Se vidare under "Databasen: tabeller och attribut".

För en detaljerad guide om hur du utformar och implementerar en databas för ditt projekt, besök wikisidan "Databasen: tabeller och attribut".

[Databasen: tabeller och attribut](https://github.com/TeacherArea/PHP_CafePHP_v2_MVC_project/wiki/Databasen:-tabeller-och-attribut) | [Tillbaka till menyn](#meny-för-arbetsgång)

## Steg 5: Kommunikation med Databasen

Att säkerställa att hemsidan kan kommunicera med databasen är kärnan i detta steg. Här följer en enkel arbetsgång för att upprätta denna kommunikation:

1. **Databasanslutning:** Skapa en konfigurationsfil som innehåller databasanslutningsuppgifter. Använd PDO eller mysqli i PHP för att ansluta till din databas säkert.

2. **Testa Anslutningen:** Skriv ett enkelt skript för att bekräfta att din hemsida kan ansluta till databasen utan fel.

3. **Datainsättning:** Använd din front-end befintliga &lt;form&gt;, eller skapa en enkel extra, på din hemsida som tillåter användare att skicka data. Se till att skicka data till databasen och bekräfta att insättningen fungerar.

4. **Datahämtning:** Implementera en grundläggande funktion för att hämta data från databasen. Du kan börja med att hämta alla poster från en specifik tabell. Välj var på din hemsida du visar upp vad som finns i tabellen.

[Databasen: tabeller och attribut](https://github.com/TeacherArea/PHP_CafePHP_v2_MVC_project/wiki/Databasen:-tabeller-och-attribut) | [Tillbaka till menyn](#meny-för-arbetsgång)

## Steg 6: Inkludera olika former av säkerhet
Dessa består av att införa olika funktioner för att kontrollera användarbeteenden och användarinputs, samt styra databaskopplingar och skydda mot injektioner. Här är några grundläggande säkerhetsaspekterna som bör adresseras:

1. Validera användarinput.

2. Sanitera data med funktioner som htmlspecialchars() och strip_tags() i PHP.

3. Skapa _prepared statements_ för att skydda mot SQL-injektioner.

4. Ta hand om sessionshantering på ett säkert sätt.

5. Lagra lösenord säkert, med till exempel password_hash()` i PHP

6. Undvik att exponera detaljerade systemfelmeddelanden

Se kurslitteratur för mer information, och för implementering av än högre säkerhet.

[Aktuell branch: security](https://github.com/TeacherArea/PHP_CafePHP_v2_MVC_project/tree/security) | [Tillbaka till menyn](#meny-för-arbetsgång)

## Moduler

### Steg 7: Blog

Utveckla kärnfunktioner som behövs för en bloggplattform (eller likande beroende på ditt projekt), samt integrera användarhantering och sessionshantering. Så här kan det se ut:

1. **Blogginlägg:** Implementera funktioner för att skapa, visa, redigera och ta bort blogginlägg. Se till att endast inloggade användare kan skriva och redigera inlägg.

2. **Kommentarer:** Lägg till möjligheten för användare att kommentera på inlägg. Kommentarer ska kunna granskas och godkännas av en administratör innan publicering.

3. **Användarregistrering och Inloggning:** Skapa ett system för användarregistrering och inloggning. Använd säker lagring av lösenord och sessioner för att hantera användarautentisering.

4. **Sessionshantering:** Använd sessions för att hålla användare inloggade när de navigerar mellan olika sidor. Implementera sessionskontroll för att skydda mot session kapning och fixering.

5. **Användarprofiler:** Tillåt användare att skapa och redigera sina egna profiler. Profiler kan inkludera användarnamn, profilbild och en kort biografi.

6. Glöm inte implementera säkerhetsåtgärder

[Moduler](https://github.com/TeacherArea/PHP_CafePHP_v2_MVC_project/wiki/Moduler) | [Tillbaka till menyn](#meny-för-arbetsgång)

### Steg 8: Webshop

I det här steget ska du skapa en grundläggande webshop som integrerar med ett webbaserat API för att hämta och visa produkter. Webbshoppen ska erbjuda funktionalitet för att bläddra bland varor, lägga till dem i en kundvagn och genomföra ett enkelt köp.

1. **API-Integration:** Implementera en funktion som hämtar produkter från ett valt webapi. Se till att du kan hantera och visa information som produktbild, beskrivning och pris, helst med hjälp av CSS-cards.

2. **Produktvisning:** Skapa en sida där produkterna visas. Produkterna ska kunna sorteras och filtreras efter kategori.

3. **Kundvagn:** Utveckla en kundvagnsfunktion där användare kan lägga till och ta bort varor. Kundvagnens innehåll ska behållas under användarens session.

4. **Kassa:** Skapa en enkel kassaprocess där kunden kan granska sin kundvagn och genomföra ett köp. Hantera nödvändiga transaktioner och uppdatera lagerstatus. Det räcker att "köpet" består i ett enkelt budskap, som "Tack för ditt köp av [produkterna] för [xxx] kr" eller något liknande.

5. Glöm inte säkerheten.

[Moduler](https://github.com/TeacherArea/PHP_CafePHP_v2_MVC_project/wiki/Moduler) | [Tillbaka till menyn](#meny-för-arbetsgång)

### Steg 9: Bordsreservationer

Text

[Moduler](https://github.com/TeacherArea/PHP_CafePHP_v2_MVC_project/wiki/Moduler) | [Tillbaka till menyn](#meny-för-arbetsgång)

### Steg 10: Kontaktformulär

Följ dessa steg för att implementera ett säkert och fungerande kontaktformulär:
1. Använd det formulär för "kontakta oss" som finns i din frontend. Se till att varje inmatningsfält (som 'name', 'email', 'message' etc.) och 'submit'-knappen har unika och beskrivande `name`-attribut.

2. När formuläret skickas, använd `$_POST['submitknappensnamn']` för att fånga och hantera inkommande data. Skapa relevanta variabler för varje inmatningsfält och tilldela värden från `$_POST`-arrayen, som `$_POST['name']`, `$_POST['email']`, etc.

3. Glöm inte att använda säkerhetsfunktioner i PHP för att sanera och validera inmatningen.

4. Använd PHP:s mail()-funktion för att skapa och skicka e-postmeddelandet. För att använda Gmail eller liknande tjänster, ställ in korrekta konfigurationer i både mail.php och e-posttjänstens inställningar för att säkerställa att de fungerar korrekt tillsammans. För mer instruktioner/information, se kursens Google Classroom.

5. Efter att e-postmeddelandet har skickats, visa en bekräftelse till användaren att deras meddelande har mottagits. Detta kan vara en enkel meddelandetext på skärmen eller, ännu bättre, en omdirigering till en tack-sida.

[Aktuell branch: mail](https://github.com/TeacherArea/PHP_CafePHP_v2_MVC_project/tree/mail) | [Tillbaka till menyn](#meny-för-arbetsgång)

## Steg 11: Testning
Testning är ett ganska omfattande steg, och kan vid ett professionellt projekt inkludera enhetstestning, integrationstestning, olika funktionella testers, säkerhetstestning, prestandatestning, etc., med verkyg som PHPUnit, Selenium, Apache JMeter, etc.

För denna kurs räcker det med mer grundläggande tester:

1. Testa din applikation manuellt genom att utföra vanliga användaruppgifter, såsom att navigera på webbplatsen, fylla i formulär och interagera med olika funktioner. Kontrollera att sidor laddar korrekt och att inga uppenbara fel uppstår.

2. Gå igenom de säkerhetsåtgärder du har implementerat. Testa till exempel att din applikation hanterar felaktiga inmatningar korrekt och att skydd mot enkla attacker som XSS eller SQL-injektioner är på plats.

3. Kontrollera att din webbapplikation ser bra ut och fungerar på olika enheter och webbläsare. Justera layout och funktionalitet där det behövs.

4. Genomför enkel prestandatestning genom att observera laddningstider för sidor och funktioner, särskilt när sidor innehåller mycket innehåll eller många bilder.

Här är ett exempel på hur du kan genomföra ett manuellt funktionstest:

- Navigera genom applikationen som en slutanvändare.
- Registrera en ny användare och logga in.
- Skapa, redigera och radera ett blogginlägg.
- Lägg till och ta bort varor från kundvagnen i webbshoppen.

Kom ihåg att dokumentera dina tester och eventuella problem du stöter på.

[Tillbaka till menyn](#meny-för-arbetsgång)

## Steg 12: Utvärdering
Skolverket vill ju även att en viss utvärdering ska sker. Den kan du göra antingen i ditt dokumentaionsdokument, om du valt att arbeta där, eller på ett GitHub Wiki. Beroende på vilken nivå du siktar på (E till A), varierar djup och detaljrikedom.

### För Betyg E:
1. Gör en grundläggande beskrivning av de steg du har genomfört.
2. Ge enkel feedback på hur projektet gick, inklusive grundläggande problem du stött på och hur du löste dem.
3. Välj några grundläggande säkerhetsrisker i din applikation och beskriv hur du har hanterat dem.

### För Betyg A:
1. Skapa en detaljerad och omfattande dokumentation av ditt arbete, inklusive alla tekniska och designrelaterade aspekter av projektet.
2. Ge en djupgående analys av projektets framgångar och utmaningar, inklusive detaljerad beskrivning av hur du löste specifika problem.
3. Identifiera och diskutera flera potentiella säkerhetsrisker och sårbarheter. Beskriv avancerade åtgärder du har vidtagit för att säkra din applikation.

### Gemensamma Punkter:
Oavsett betygsnivå, inkludera följande i din dokumentation och utvärdering:
- En beskrivning av applikationens funktioner och användargränssnitt.
- En översikt av den använda kodstrukturen och teknikerna.
- En diskussion om hur projektet kunde förbättras i framtiden.

Denna utvärderingsprocess ger dig möjlighet att reflektera över dina färdigheter och förståelse inom webbutveckling, samt att identifiera områden för framtida lärande och utveckling.

[Tillbaka till menyn](#meny-för-arbetsgång)

## Steg 13: Lansering (ingår inte i kursen)
Nu när din webbapplikation är klar och testad är det dags att lansera den. Detta innebär:

1. Val av webbhotellstjänst. Det finns många alternativ som Amazon Web Services, Google Cloud, eller en mer traditionell webbhotellstjänst.

2. Konfiguration av din valda server. Detta inkluderar att ställa in databasen (då din lokala applikation och valt webbhotells är två olika saker. Vanligen går det att ganska enkelt exportera sin databas och ladda upp den), konfigurera servermiljön, och säkerställa att allt är installerat.

3. Publicering. Ladda upp din applikation till servern och genomför slutliga tester för att säkerställa att allt fungerar som det ska på den miljön.

[Tillbaka till menyn](#meny-för-arbetsgång)