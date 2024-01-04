## Steg 4: Databasen - Tabeller och Attribut

En väldesignad databas är grundläggande för att stödja applikationens datahantering. I detta steg ska strukturen för databasen defineras, inklusive tabeller och deras attribut, som ska användas av modellen (Model) i MVC-arkitekturen.

1. **Definiera Tabeller:** Identifiera de entiteter som din applikation behöver hantera, såsom användare, blogginlägg, kommentarer, produkter, etc. För varje entitet, skapa en tabell i databasen.

2. **Bestäm Attribut:** För varje tabell, definiera de attribut (eller fält) som behövs. Tänk på datatyper (som int, varchar, datetime, etc.), och om fältet kan vara NULL eller kräver ett unikt värde.

3. **Skapa Relationer:** Bestäm relationerna mellan dina tabeller. Är de one-to-one, one-to-many, eller many-to-many? Skapa nödvändiga främmande nycklar (foreign keys) och index för att effektivisera sökningar och upprätthålla integritet.

4. **Normalisering:** Normalisera dina databastabeller för att minimera redundans och beroenden. Detta förbättrar databasens effektivitet och förenklar framtida underhåll. Detta steg nämns för sakens skull här, men för WSP1 som i praktiken handlar om mycket små tabeller och inte speciellt komplexa databaser så är detta steg inte nödvändigt. Se bara till att du har ett unikt ID för varje tabell, bra namn och endast ett värde i varje cell så räcker det.

5. **Säkerhet och Integritet:** Definiera säkerhetsåtgärder för att skydda din data, såsom kryptering av känslig information och upprättande av rättighetsnivåer för åtkomst av data.