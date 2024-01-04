## Steg för att upprätta en databas

En väldesignad databas är grundläggande för att stödja applikationens datahantering. I detta steg ska strukturen för databasen defineras, inklusive tabeller och deras attribut, som ska användas av modellen (Model) i MVC-arkitekturen.

1. **Definiera Tabeller:** Identifiera de entiteter som din applikation behöver hantera, såsom användare, blogginlägg, kommentarer, produkter, etc. För varje entitet, skapa en tabell i databasen.

2. **Bestäm Attribut:** För varje tabell, definiera de attribut (eller fält) som behövs. Tänk på datatyper (som int, varchar, datetime, etc.), och om fältet kan vara NULL eller kräver ett unikt värde.

3. **Skapa Relationer:** Bestäm relationerna mellan dina tabeller. Är de one-to-one, one-to-many, eller many-to-many? Skapa nödvändiga främmande nycklar (foreign keys) och index för att effektivisera sökningar och upprätthålla integritet.

4. **Normalisering:** Normalisera dina databastabeller för att minimera redundans och beroenden. Detta förbättrar databasens effektivitet och förenklar framtida underhåll. Detta steg nämns för sakens skull här, men för WSP1 som i praktiken handlar om mycket små tabeller och inte speciellt komplexa databaser så är detta steg inte nödvändigt. Se bara till att du har ett unikt ID för varje tabell, bra namn och endast ett värde i varje cell så räcker det.

## Diagram över Café PHP:s databas

Databasen består av sju tabeller, med följande attribut (typ inom parantes). Lägg märke till att tabellerna har pluralis i namnet, medan cellerna singularis (som med klasser vs objekt).

- users
  - user_id (INT AUTO_INCREMENT PRIMARY KEY)
  - user_username (VARCHAR(20))
  - user_firstname (VARCHAR(50))
  - user_lastname (VARCHAR(50))
  - user_password (VARCHAR(255)) // För hashade lösenord
  - user_email (VARCHAR(50))
  - user_website (VARCHAR(200))
  - user_presentation (VARCHAR(2000))
  - role_id (INT) // Främmande nyckel till roles-tabellen
  - user_image (VARCHAR(150))
  - user_active_since (DATETIME)

- roles
  - role_id (INT AUTO_INCREMENT PRIMARY KEY)
  - role_name (VARCHAR(50)) // 'guest', 'staff', 'barista', 'management', 'admin'

- articles
  - article_id (INT AUTO_INCREMENT PRIMARY KEY)
  - user_id (INT) // Främmande nyckel till users-tabellen
  - article_title (VARCHAR(100))
  - article_text (VARCHAR(3000))
  - category_id (INT) // Främmande nyckel till categories-tabellen

- comments
  - comment_id (INT AUTO_INCREMENT PRIMARY KEY)
  - article_id (INT) // Främmande nyckel till articles-tabellen
  - user_id (INT) // Främmande nyckel till users-tabellen
  - comment_text (VARCHAR(3000))
  - comment_date (DATETIME)

- products
  - product_id (INT AUTO_INCREMENT PRIMARY KEY)
  - product_name (VARCHAR(100))
  - // Andra produktattribut beroende på API

- orders
  - order_id (INT AUTO_INCREMENT PRIMARY KEY)
  - user_id (INT) // Främmande nyckel till users-tabellen
  - order_date (DATETIME)

- order_details // Mellantabell för att hantera flera produkter i en order
  - order_id (INT) // Främmande nyckel till orders-tabellen
  - product_id (INT) // Främmande nyckel till products-tabellen
  - quantity (INT)

## Kommunikation med Databasen

Efter att ha upprättat en solid databasstruktur är nästa steg att etablera kommunikation mellan din applikation och databasen. Eftersom detta projekt implementerar MVC-mönstret _måste det vara skapat först_. Annars finns ju ingen $blogPost = new BlogPostModel(); eller en funktion som  $blogPost->insertPost($postData); i kodexemplet längst ner.

Här en arbetsgång för momentet:

1. **Models:** Skapa modeller som representerar och hanterar data från dina databastabeller. Modellerna ska inkludera funktioner för att hämta, infoga, uppdatera och ta bort data.

2. **Views:** Designa vyer som visar data till användaren. De bör endast hantera presentation och inte innehålla affärslogik eller direkt databasinteraktion.

3. **Controllers:** Utveckla kontroller som tar emot användarens input och begäran, använder modeller för att hämta eller ändra data, och sedan väljer en vy för att presentera den data.

4. **Databasabstraktion:** Använd en databasabstraktionslager som PDO (PHP Data Objects) eller ORM (Object-Relational Mapping) för att kommunicera med databasen. Detta minimerar riskerna med SQL-injektioner och gör koden mer portabel.

5. **CRUD-Operationer:** Implementera CRUD (Create, Read, Update, Delete) operationer inom dina modeller. Starta med enkel funktionalitet, som att lägga till en användare eller ett blogginlägg, och bygg vidare därifrån.

6. **Säkerhet:** Säkerställ att alla databasförfrågningar är skyddade mot SQL-injektioner genom att använda förberedda uttalanden och parameteriserade frågor.

### Kodexempel på kommunikation med databasen

Exempel på en enkel kontroller för att lägga till ett blogginlägg kan se ut så här i pseudokod:

```php
// BlogController.php
function addPost($postData) {
    // Skapa en ny instans av BlogPost-modellen
    $blogPost = new BlogPostModel();

    // Anropa modellmetoden för att lägga till ett inlägg
    $result = $blogPost->insertPost($postData);

    // Välj rätt vy baserat på resultatet av insättningen
    if ($result) {
        return $this->view->render('PostAddedView', $postData);
    } else {
        return $this->view->render('ErrorView', 'Ett fel inträffade vid inläggning av posten.');
    }
}
