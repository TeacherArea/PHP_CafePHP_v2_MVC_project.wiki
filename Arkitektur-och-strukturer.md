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

Se relevanta kursmaterial i Google Classroom för mer information.

## Arbetsgång för momentet:
Café PHP använder ramverket MVC (Model View Controller)

1. **Models:** Skapa modeller som representerar och hanterar data från dina databastabeller. Modellerna ska inkludera funktioner för att hämta, infoga, uppdatera och ta bort data.

2. **Views:** Designa vyer som visar data till användaren. De bör endast hantera presentation och inte innehålla affärslogik eller direkt databasinteraktion.

3. **Controllers:** Utveckla kontroller som tar emot användarens input och begäran, använder modeller för att hämta eller ändra data, och sedan väljer en vy för att presentera den data.

4. **Databasabstraktion:** Använd en databasabstraktionslager som PDO (PHP Data Objects) eller ORM (Object-Relational Mapping) för att kommunicera med databasen. Detta minimerar riskerna med SQL-injektioner och gör koden mer portabel.

5. **CRUD-Operationer:** Implementera CRUD (Create, Read, Update, Delete) operationer inom dina modeller. Starta med enkel funktionalitet, som att lägga till en användare eller ett blogginlägg, och bygg vidare därifrån.

6. **Säkerhet:** Säkerställ att alla databasförfrågningar är skyddade mot SQL-injektioner genom att använda förberedda uttalanden och parameteriserade frågor.

## Ytterligare
Förklaring av kodseparereing, MVC, databasdesign, modeller och relationer mellan databastabeller.