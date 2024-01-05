# Varför planera arkitektur, ramverk och strukturer?
Eftersom vi människor vanligen inte i huvudet kan hålla reda på tusentals aspekter, och definitivt inte efter några år komma ihåg dem.

Och några fel skäl kan vara

- säkerställer att systemet kan hantera tillväxt över tid, både i termer av användarantal och funktionalitet.
- koden blir mer organiserad, lättare att förstå och underhålla.
- främjar samarbete och förståelse.
- uppmuntrar till säkerhet.
- kan hjälpa till att optimera prestanda.
- underlättar för att skriva tester.
- gör det enklare att anpassa applikationen till nya krav eller tekniker.
- främjar konstnadseffektivitet.

Se relevant kursmaterial i kursens Google Classroom för mer information om och skillnaderna mellan vad som avses med arkitektur, ramverk och strukturer

## "Enkel struktur" eller någon annan (som MVC)?
Du har vid det här laget insett att ett serverprojekt innebär att det blir ganska mycket kod, och att man placerar och hänvisar till den på många olika ställen. En grundläggande orsak med att ha en genomtänkt struktur är behovet av att dels separera olika delar av koden (till exempel skilja mellan användargränssnitt och logik), och dels att samla kod som hör ihop på samma ställe.

En struktur som här kallas "enkel" (det finns inget officiellt namn) är ofta byggd intuitivt och kanske efter viss erfarenhet. Det finns inga regler eller rekommendationer att följa, så resultatet kan skifta rätt rejält. Sådana lösningar har använts och används fortfarande, inte bara av amatörer och nybörjare. Av naturliga skäl medför den lätt stora problem. Den stora styrkan är att man snabbt kommer igång.

Oavsett val av struktur, så **måste** några minimala krav uppnås (om du inte vill bli hackad inom de första minuterna efter lanseringen):

- lägg filer som rör gränssnittet i egen mapp, och ge access till besökare
- lägg logik i separata filer, med ibland viss kontrollerad access för besökare
- lägg all känslig data, som till exempel databasens inloggningsuppgifter, i en mapp/fil besökare inte ges tillgång till 

Så här kan en sådan lite mer genomtänkt mapp- och filstruktur se ut.

![image](https://github.com/TeacherArea/PHP_CafePHP_v2_MVC_project/blob/main/img/enkel-struktur.jpg)

## Arbetsgång för momentet:
Café PHP använder ramverket MVC (Model View Controller). För ett sådant ramverk/struktur används främst tre huvudsakliga mappar (models, views och controllers), men växer snabbt i syfte att ta hand om projektets många olika behov. Så här kan en sådan struktur se ut:

![image](https://github.com/TeacherArea/PHP_CafePHP_v2_MVC_project/blob/main/img/mvc-struktur.jpg)

1. **Models:** Skapa modeller som representerar och hanterar data från dina databastabeller. Modellerna ska inkludera funktioner för att hämta, infoga, uppdatera och ta bort data.

2. **Views:** Designa vyer som visar data till användaren. De bör endast hantera presentation och inte innehålla affärslogik eller direkt databasinteraktion.

3. **Controllers:** Utveckla kontroller som tar emot användarens input och begäran, använder modeller för att hämta eller ändra data, och sedan väljer en vy för att presentera den data.

4. **Databasabstraktion:** Använd en databasabstraktionslager som PDO (PHP Data Objects) eller ORM (Object-Relational Mapping) för att kommunicera med databasen. Detta minimerar riskerna med SQL-injektioner och gör koden mer portabel.

5. **CRUD-Operationer:** Implementera CRUD (Create, Read, Update, Delete) operationer inom dina modeller. Starta med enkel funktionalitet, som att lägga till en användare eller ett blogginlägg, och bygg vidare därifrån.

6. **Säkerhet:** Säkerställ att alla databasförfrågningar är skyddade mot SQL-injektioner genom att använda förberedda uttalanden och parameteriserade frågor.

## Ytterligare
Förklaring av kodseparereing, MVC, databasdesign, modeller och relationer mellan databastabeller.