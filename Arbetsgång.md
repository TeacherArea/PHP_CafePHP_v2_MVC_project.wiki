# Möjlig arbetsgång
Denna sida beskriver den övergripande arbetsflödet som eleverna _kan_ följa under projektet. Varje steg är kritiskt för att bygga en fungerande och säker webbapplikation som möter de uppsatta målen.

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
-  vissa tillägg av Bootstrap

_OBS: sådan revidering ska genomföras av samtliga elever oavsett mall eller eget arbete som används_.

## Steg 2: Versionshantering och Dokumentation

Detta projektet använder GitHub för versionshantering och dokumentation (för andra tekniska krav, se under _Tekniska krav, installation och förutsättningar_).

Du kan göra samma sak, eller välja att använda den lite mer enklare dokumentationsmallen du hittar i Google Classroom. Tänk på att ditt projekt måste vara **public** för att använda wiki (betalversioner av GitHub ska kunna använda wiki ändå).

Oavsett vad du väljer: momentet bör planeras och påbörjas redan från start. Som du noterar i denna wiki är det ganska många sidor att göra, och kikar du i mallen för kursens Google Classrom, är det även där ganska omfattande moment det handlar om. Gör inte misstaget att lägga för lite tid på denna del.

## Steg 3: Grundläggande struktur på väg mot en MVC-struktur

Efter den grundläggande kodsepareringen (där du skilt på html, css och js till egna filer/mappar) bör en grundläggande MVC-struktur skapas. Här några steg det innebär:

1. gör dina filer till PHP-filer. Glöm inte lägga till en tom index.html i varje publik mapp!
2. skilj ut header, navigering och footer och gör dem till template-filer, och infoga dem med require eller include.
3. dela upp din struktur i några huvusakliga mappar. I din root ska till exempel finnas olika mappar för olika funktioner, databasdetaljer,  gränssnitt, etc. Och i dessa mappar skall det naturligtvis finnas adekvata filer med kod i

Se vidare här i wikin under "Arkitektur och struktur" (du kan även använda vad kurslitteraturen kallar för "Enkel struktur", även om det inte är optimalt).

## Steg 3: Grundläggande struktur på väg mot en MVC-struktur

Efter att ha separerat HTML, CSS och JavaScript i egna filer och mappar, är det dags att skapa en grundstruktur som leder mot en MVC-arkitektur (Model-View-Controller). MVC är en designmetodik som hjälper till att organisera din kod i modeller, vyer och kontrollers, vilket förenklar utveckling och underhåll av större applikationer.

1. **Konvertera Filer till PHP:** Gör om dina HTML-filer till PHP-filer för att kunna använda PHP:s server-side funktioner. Lägg till en tom `index.html` i varje publik mapp för att förhindra att filernas innehåll listas öppet.

2. **Skapa Templates:** Separera återanvändbara delar som header, navigering och footer från huvudsidorna. Omvandla dessa delar till PHP-templates och infoga dem i dina sidor med `require` eller `include`. Detta gör att du kan ändra dessa element centralt utan att behöva redigera varje sida individuellt.

3. **Organisera Mappstruktur:** Skapa en logisk mappstruktur i projektets root-mapp för att hålla isär olika typer av filer. Du kan ha mappar för modeller (som hanterar data), vyer (som presenterar innehåll till användaren) och kontrollers (som hanterar användarens interaktioner med applikationen). Inom varje mapp, lägg till filer som är relevanta för dess syfte.

För en mer djupgående förståelse av MVC-strukturen och hur man bäst implementerar den, se avsnittet "Arkitektur och struktur" i wikin. Om du väljer att använda den "Enkla strukturen" som nämns i kurslitteraturen, var medveten om att detta kan vara tillräckligt för mindre projekt, men det är inte optimalt för större, mer komplexa system.

## Steg 4: Databas och Tabeller

I detta steg ska strukturen för databasen defineras, inklusive tabeller och deras attribut, som ska användas av modellen (Model) i MVC-arkitekturen.

1. **Skapa användarkonton:** Fundera över vilka kategorier/roller som ska använda databasen, och lägg sen till en användare som ges olika roller med rättigheter. För Café PHP är det
   1. **Utvecklare**. Roll: Admin, ska ha tillgång till alla rättigheter
   2. **Chef/ägare**. Roll: Management, ska har tillgång till drift och personal
   3. **Personal**. Roll: Writer, ska kunna sköta blogg och bordsreservationer
   4. *Medlem*. Roll: Member, ska kunna kommentera blogginlägg och beställa från webbshoppen

2. **Definiera Tabeller:** Identifiera de entiteter som din applikation behöver hantera, såsom användare, blogginlägg, kommentarer, produkter, etc. För varje entitet, skapa en tabell i databasen.

3. **Bestäm Attribut:** För varje tabell, definiera de attribut (eller fält) som behövs. Tänk på datatyper (som int, varchar, datetime, etc.), och om fältet kan vara NULL eller kräver ett unikt värde.

4. **Skapa Relationer:** Steget nämns här, men är inget kurskrav. Se vidare under "Databasen: tabeller och attribut".

5. **Normalisering:** Steget nämns här, men är inget kurskrav. Se vidare under "Databasen: tabeller och attribut".

För en detaljerad guide om hur du utformar och implementerar en databas för ditt projekt, besök wikisidan "Databasen: tabeller och attribut".

## Steg 5: Kommunikation med Databasen

Använda gränssnittet till att kommunicera med databasen (lämplig start kan vara på blog sidan, för att där lägga till användare, blogginlägg, kommentarer, etc). Se till att MVC-logiken fungerar. Det innebär att användargränssnittet enbart kommunicerar med _Views_, som i sin tur kommunicerar med _Controllers_. _Models_ (sköter databasen) ska enbart kommunicera med _Controllers_.

## Steg 6: Inkludera olika former av säkerhet.
Dessa består av att kontrollera både användarbeteenden och användarinputs, samt styra databaskopplingar och skydda mot injektioner.

## Steg 7: Blog-funktioner

Du ska nu lägga till funktioner för blog (eller likannde), användarhantering, sessions.

## Steg 8: Bygg en mindre webshop.

Den ska kunna visa varor (eller liknande) från ett webapi, sortera efter kategori, hantera en enkel kassafunktion där användaren kan lägga till och ta bort varor, etc.

## Steg 9: Kontaktformuläret
Implementera mail.php för kontaktformuläret, samt nödvändig säkerhet.

## Steg 10: Testning
Enhetstestning