[Aktuell branch: database](https://github.com/TeacherArea/PHP_CafePHP_v2_MVC_project/tree/database)

## Meny för databasen - tabeller och attribut

1. [Steg för att upprätta en databas](#steg-för-att-upprätta-en-databas)
2. [Måste man skapa en så komplicerad databas?](#måste-man-skapa-en-så-komplicerad-databas)
3. [Diagram över Café PHP:s databas](#diagram-över-café-phps-databas)
4. [Bild på hur tabellen users ser ut i phpMyAdmin](#bild-på-hur-tabellen-users-ser-ut-i-phpMyAdmin)
5. [Kommunikation med Databasen](#kommunikation-med-databasen)
6. [Kodexempel: kommunikation med databasen](#kodexempel-kommunikation-med-databasen)

## Steg för att upprätta en databas

En väldesignad databas är grundläggande för att stödja applikationens datahantering. I detta steg ska strukturen för databasen defineras, inklusive tabeller och deras attribut, som ska användas av modellen (Model) i MVC-arkitekturen.

1. **Definiera Tabeller:** Identifiera de entiteter som din applikation behöver hantera, såsom användare, blogginlägg, kommentarer, produkter, etc. För varje entitet, skapa en tabell i databasen.

2. **Bestäm Attribut:** För varje tabell, definiera de attribut (eller fält) som behövs. Tänk på datatyper (som int, varchar, datetime, etc.), och om fältet kan vara NULL eller kräver ett unikt värde.

3. **Skapa Relationer:** Bestäm relationerna mellan dina tabeller. Är de one-to-one, one-to-many, eller many-to-many? Skapa nödvändiga främmande nycklar (foreign keys) och index för att effektivisera sökningar och upprätthålla integritet.

4. **Normalisering:** <sup>[1]</sup> Normalisera dina databastabeller för att minimera redundans och beroenden. Detta förbättrar databasens effektivitet och förenklar framtida underhåll. Detta steg nämns för sakens skull här, men för WSP1 som i praktiken handlar om mycket små tabeller och inte speciellt komplexa databaser så är detta steg inte nödvändigt. Se bara till att du har ett unikt ID för varje tabell, bra namn och endast ett värde i varje cell så räcker det.

[Tillbaka till menyn](#meny-för-databasen-tabeller-och-attribut)

## Måste man skapa en så komplicerad databas?

### 1) Nja ... eller?

För kursmålen: nej. I skrivande stund (240105) finns det inget som för Webbserverprogrammering 1 säger att du behöver kunna allt om databaser. Det fungerar att använda PHP i kombination med SQL för att hämta ut all slags data ur en eller flera tabeller. Du bör dock ge varje tabell ett unikt id som räknas upp automatiskt.

I det läget är det kanske viktigast att följa det minsta kravet för en databas: se till att ha ett enda och enkelt värde i varje cell. Alltså inte till exempel två mobilnummer i en cell, även om du vill att personen ska kunna ange två nummer. Detta kallas på databas-språk för 1NF, eller den första normalformen. <sup>[1]</sup>

Så här kan PHP-koden då se ut för att sätta in en ny artikel (om du följer samma struktur som i exemplet Café PHP):

```
// Antag att $pdo är en PDO-databasanslutning och att användarens ID och artikelinformation redan har erhållits.
$userId = 1; // Den faktiska användarens ID
$title = 'Min första artikel';
$text = 'Det här är texten i artikeln.';
$category = 'Nyheter';

$stmt = $pdo->prepare("INSERT INTO articles (user_id, title, text, category) VALUES (?, ?, ?, ?)");
$stmt->execute([$userId, $title, $text, $category]);
```

Och för att hämta en artikel tillsammans med användarinformationen:

```
$articleId = 1; // ID för artikeln som ska hämtas
$stmt = $pdo->prepare("SELECT articles.*, users.username FROM articles JOIN users ON articles.user_id = users.user_id WHERE articles.article_id = ?");
$stmt->execute([$articleId]);
$article = $stmt->fetch();

```

> [1] _Normalisering är en process för att organisera databaser på. Det finns sex normalformer, 1NF-6NF (eller sju om man räkna 0NF som betyder att databasen inte uppfyller ens 1NF). 1NF säger i sin helhet att databasen måste uppfylla följande krav_:
> - _Varje kolumn i tabellen ska innehålla atomära värden, vilket betyder att värdena ska vara odelbara. En kolumn ska inte innehålla listor eller uppsättningar av värden_.
> - _Varje kolumn ska ha en unik kolumnrubrik_.
> - _Varje rad i tabellen ska innehålla data som logiskt hör ihop, det vill säga en datarad ska representera en och endast en entitet eller ett förhållande_.
> - _Varje rad ska vara unik, det vill säga det ska inte finnas några dubbletter av rader_.
> - _Ordningen på de lagrade dataraderna ska inte påverka databasens integritet._

### 2) Ja! Och några bra skäl är:

- Dataintegritet: Genom att definiera främmande nycklar i databasen, kan du garantera referentiell integritet. Detta innebär att databasen automatiskt ser till att det inte finns några hänvisningar till icke-existerande data. Till exempel, om du har en tabell för blogginlägg och en annan för kommentarer, säkerställer en främmande nyckel att varje kommentar är kopplad till ett existerande inlägg.
- Underhåll och skalbarhet: När affärslogik och relationer hanteras av databasen blir det lättare att underhålla och skala systemet. Om du någonsin behöver ändra strukturen eller logiken, kan du göra detta centralt i databasen utan att behöva söka igenom och ändra i PHP-kod som är utspridd över flera filer.
- Prestanda: Databaser är optimerade för att hantera data och relationer. Att använda inbyggda relationer och index gör frågor snabbare och mer effektiva än att skriva komplex PHP-kod för att hantera samma uppgifter.
- Konsistens: Att hantera relationer i databasen bidrar till en konsistent hantering av dataåtkomst och -manipulation. Detta hjälper till att undvika problem som kan uppstå när flera instanser av din applikation försöker modifiera data samtidigt.
- Säkerhet: Databasrelationer och -regler kan hjälpa till att skydda mot vissa säkerhetsrisker genom att begränsa hur data kan ändras eller raderas.
- Enkelhet: Genom att lita på databasen för att hantera relationer kan din PHP-kod bli enklare och mer fokuserad på att presentera data och hantera användarinteraktioner snarare än att hantera komplexa datarelationer.

[Tillbaka till menyn](#meny-för-databasen-tabeller-och-attribut)

## Diagram över Café PHP:s databas

Databasen består av sju tabeller, med följande attribut (typ inom parantes). Lägg märke till att tabellerna har pluralis i namnet, medan cellerna singularis (som med klasser vs objekt).

| users |
| ----- |
| user_id (INT AUTO_INCREMENT PRIMARY KEY) |
| user_username (VARCHAR(20)) |
| user_firstname (VARCHAR(50)) |
| user_lastname (VARCHAR(50)) |
| user_password (VARCHAR(255)) <sup>[a]</sup> |
| user_email (VARCHAR(50)) |
| user_website (VARCHAR(200)) |
| user_presentation (VARCHAR(2000)) |
| role_id (INT) <sup>[b]</sup> |
| user_image (VARCHAR(255)) |
| user_active_since (DATETIME) |

_[a] 255 för att få plats med hashade (krypterade) lösenord_

_[b] främmande nyckel till tabellen roles_


| roles |
| ----- |
| role_id (INT AUTO_INCREMENT PRIMARY KEY) |
| role_name (VARCHAR(50)) <sup>[c]</sup> |

_[c] Tanken är att lista statiska roller som 'guest (standardvärdet)', 'staff', 'barista', 'management', 'admin', hellre än enbart nummer. Detta görs genom att standardvärdet för role_name sätts till guest_


| articles |
| ----- |
| article_id (INT AUTO_INCREMENT PRIMARY KEY) |
| user_id (INT) <sup>[d]</sup> |
| article_title (VARCHAR(100)) |
| article_text (VARCHAR(3000)) |
| category_id (INT) <sup>[e]</sup> | 

_[d] Främmande nyckel till users-tabellen_

_[e] Främmande nyckel till categories-tabellen_


| comments |
| ----- |
| comment_id (INT AUTO_INCREMENT PRIMARY KEY) |
| article_id (INT) <sup>[f]</sup> |
| user_id (INT) <sup>[g]</sup> |
| comment_text (VARCHAR(500)) |
| comment_date (DATETIME) |

_[f] Främmande nyckel till articles-tabellen_

_[g] Främmande nyckel till users-tabellen_

| products |
| ----- |
| product_id (INT AUTO_INCREMENT PRIMARY KEY) |
| product_name (VARCHAR(100)) |
| category_id (INT) <sup>[h]</sup>|
| etc. <sup>[i]</sup> |

_[h] främande nyckel till categories-tabellen_

_[i] resterande produktattribut beroende på valt webb-API_


| orders |
| ----- |
| order_id (INT AUTO_INCREMENT PRIMARY KEY) |
| user_id (INT) <sup>[j]</sup> |
| order_date (DATETIME) |

_[j] Främmande nyckel till users-tabellen_

| order_details <sup>[k]</sup> |
| ----- |
| order_details_id (INT) <sup>[l]</sup> | 
| product_id (INT) <sup>[m]</sup> | 
| order_details_quantity (INT) |

_[k] "Mellantabell" för att hantera flera produkter i en order._

_[l] Främmande nyckel till orders-tabellen_

_[m] Främmande nyckel till products-tabellen_

| categories |
| ----- |
| category_id (INT AUTO_INCREMENT PRIMARY KEY) | 
| category_name (VARCHAR(100)) |

_[c] Tanken är att lista statiska categorier som 'varieties' (standardvärdet), 'machines', 'sets', 'fittings', 'cleaning', hellre än enbart nummer._

Som synes kommer databasen att uppdateras i detaljerna. Om inte någon annanstans så syns det i tabellen products, eftersom vi inte ännu vet vad eller vilket webb-api som kommer användas. Men det räcker så här långt.

[Tillbaka till menyn](#meny-för-databasen-tabeller-och-attribut)

### Bild på hur tabellen users ser ut i phpMyAdmin

![image](https://github.com/TeacherArea/PHP_CafePHP_v2_MVC_project/assets/142203738/5755d116-ac0b-4e0d-bcfb-7d430843c8bc)

[Tillbaka till menyn](#meny-för-databasen-tabeller-och-attribut)

### Lägga till en främmande nyckel (koppla två tabeller)
Kikar du i tabellerna ovan ser du flera s.k. _främmande nycklar_. Med det avses att man lägger till en koppling till en (i detta fall) annans tabells id. I tabellen **users** hittar du till exempel ett attribut som heter _role_id_. Den finns i tabellen **roles**. Men det räcker inte att enbart skriva så, vi måste också aktivt s.a.s. koppla ihop dem. Så här gör man:

1. Gå till phpMyAdmin och öppna tabellen där du vill lägga till en främmande nyckel (t.ex. **users**).

2. Klicka på "Struktur"-fliken. Du ska då se dina attribut. Om du skapat alla attribut som ska vara i tabellen, kan du markera det attribut som avses, alltså role_id. Under tabellen man man klicka på ordet "Index" för att skapa ett index för den relevanta kolumnen. Se bild nedan.

![image](https://github.com/TeacherArea/PHP_CafePHP_v2_MVC_project/blob/main/public_html/img/db_index_role.jpg)

3. Efter att indexet är skapat, ska de två tabellerna kopplas ihop. Gå till "Relationsvy" alternativt eller "Designer" (Designer syns som flik om du klickar på namnet på databasen, alltså cafe_php) för att skapa relationen mellan tabellerna. Nedan visas hur det kan se ut under "Relationsvy". Det kan vara bra att ge kopplingen ett talande namn, för att hålla reda på alla kopplingar: fk_role_id där fk står för främmande nyckel.

![image](https://github.com/TeacherArea/PHP_CafePHP_v2_MVC_project/blob/main/public_html/img/db_index_role_connect.jpg)

När allt är klart, och man tittar i "Designer" (en vy som bara syns om man klickar på namnet på databasen) så ser det ut ungefär så här. Där syns hur de olika tabellerna är "kopplade" med främmande nycklar som hänvisar till andra tabeller. På så vis kopplas i detta fallet till exempel en user via det unika id som finns i tabellen **users** till tabellerna **articles**, **comments och **orders**. Det innebär att en artikel, en kommentar och en order kan spåras till en användare, vilket vi vill kunna göra redan på databasnivå. En user måste i sin tur ha någon av rollerna som finns i **roles**, osv.

![image](https://github.com/TeacherArea/PHP_CafePHP_v2_MVC_project/blob/main/public_html/img/designer.jpg)

[Tillbaka till menyn](#meny-för-databasen-tabeller-och-attribut)

## Kommunikation med Databasen

Efter att ha upprättat en solid databasstruktur är nästa steg att etablera kommunikation mellan din applikation och databasen. Eftersom detta projekt implementerar MVC-mönstret _måste det vara skapat först_. Annars finns ju ingen $blogPost = new BlogPostModel(); eller en funktion som  $blogPost->insertPost($postData); i kodexemplet längst ner.

Gå alltså till [Arkitektur och strukturer](https://github.com/TeacherArea/PHP_CafePHP_v2_MVC_project/wiki/Arkitektur-och-strukturer) för att göra detta steg först. Därefter blir nedstående kodexempel relevant.

[Tillbaka till menyn](#meny-för-databasen-tabeller-och-attribut)

### Kodexempel: kommunikation med databasen

Exempel på en enkel kontroller för att lägga till ett blogginlägg kan se ut så här:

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

```

[Aktuell branch: database](https://github.com/TeacherArea/PHP_CafePHP_v2_MVC_project/tree/database) | [Tillbaka till menyn](#meny-för-databasen-tabeller-och-attribut)