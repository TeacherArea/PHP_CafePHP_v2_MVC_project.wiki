[Aktuell branch: architecture](https://github.com/TeacherArea/PHP_CafePHP_v2_MVC_project/tree/architecture)

## Meny för arkitektur och strukturer

1. [Varför planera arkitektur, ramverk och strukturer?](#varför-planera-arkitektur-ramverk-och-strukturer)
2. ["Enkel struktur"](#enkel-struktur)
3. [MVC (Model View Controller)](#mvc-model-view-controller)
   1. [Principer för MVC](#principer-för-MVC)
   2. [MVC med PHP-kod](#MVC-med-PHP-kod)
   3. [Menyhantering](#menyhantering)
   4. [Några ord och kodexempel rörande routing](#några-ord-och-kodexempel-rörande-routing)
4. [Steg-för-steg: Skapa struktur, mappa och filer](#steg-för-steg-skapa-struktur-mappar-och-filer)
5. [Steg-för-steg: integrera ditt gränssnitt till den nya strukturen](#steg-för-steg-integrera-ditt-gränssnitt-till-den-nya-strukturen)

## Varför planera arkitektur, ramverk och strukturer?
Eftersom vi människor vanligen inte kan hålla reda på tusentals aspekter i huvudet, och definitivt inte komma ihåg dem efter några år.

Och några fler skäl till att använda arkitektur, ramverk och struktur kan vara 

- att säkerställa att systemet kan hantera tillväxt över tid, både i termer av användarantal och funktionalitet.
- att koden blir mer organiserad, lättare att förstå och underhålla
- att främja samarbete och förståelse
- att uppmuntra till säkerhet
- att hjälpa till att optimera prestanda
- att underlätta för att skriva tester
- att göra det enklare att anpassa applikationen till nya krav eller tekniker
- att främja kostnadseffektivitet

## "Enkel struktur"
Du har vid det här laget insett att ett serverprojekt innebär ganska mycket kod, och att man placerar och hänvisar till den på många olika ställen. En grundläggande orsak till att ha en genomtänkt struktur är behovet av att dels separera olika delar av koden (till exempel skilja mellan användargränssnitt och logik), dels att samla kod som hör ihop på samma ställe.

En struktur som här kallas "enkel" (det finns inget officiellt namn) är ofta byggd intuitivt och kanske efter viss erfarenhet. Det finns inga regler eller rekommendationer att följa, och resultatet kan därför skifta rätt rejält. Sådana egenanpassade strukturella lösningar har använts och används fortfarande, inte bara av amatörer och nybörjare. Av naturliga skäl medför ett sådant arbetssätt lätt stora problem. Den stora styrkan är att man snabbt kommer igång. Och det är ju något sådant vi använt just för att komma igång i kursen.

Oavsett val av struktur, så **måste** några minimala krav uppnås (om du inte vill bli hackad inom de första minuterna efter lanseringen):

- lägg filer som rör gränssnittet i egen mapp, och ge access till besökare
- lägg logik i separata filer, med ibland viss kontrollerad access för besökare
- lägg all känslig data, som till exempel databasens inloggningsuppgifter, i en mapp/fil besökare inte ges tillgång till 

Så här skulle en sådan lite mer genomtänkt mapp- och filstruktur kunna se ut (om en sådan _hade_ använts för Café PHP):

![image](https://github.com/TeacherArea/PHP_CafePHP_v2_MVC_project/blob/main/public_html/img/enkel-struktur.jpg)

[Tillbaka till menyn](#meny-för-arkitektur-och-strukturer)

## MVC (Model View Controller)

### Principer för MVC
Det finns flera ramverk som använder sig av arkitekturen MVC i relation till PHP. Några av dessa är [Symfony](https://symfony.com/), [Laravel](https://laravel.com/) och [Codelgniter](https://www.codeigniter.com/). Det finns fler fördelar med att använda sig av sådana, då sådana vanligen har rutiner för säkerhet, standardisering, snabbare utvecklingsgång och andra resurser. Men samtidigt kan landskapet av olika webbutvecklingsramverk förvirra, inte minst då deras rekommendationer för var och hur kod ska fungera och var den ska placeras inte alltid är överensstämmande.

Café PHP använder arkitekturen MVC (Model View Controller), men ur ett mer principiellt perspektiv. En grundläggande arbetsgång kan då vara att implementera följande:

1. **Model:** (egen mapp) representerar och hanterar data från databastabeller, inkluderat funktioner för att hämta, infoga, uppdatera och ta bort data

2. **View:** (egen mapp) visar data till användaren och bör endast hantera presentation

3. **Controller:** (egen mapp) tar emot användarens input och begäran, använder _Models_ för att hämta eller ändra data och _Views_ för att visa den

4. **Databasabstraktion:** Använd PDO (PHP Data Objects) eller ORM (Object-Relational Mapping) för att kommunicera med databasen

5. **CRUD:** Implementera CRUD (Create, Read, Update, Delete) i Models. Starta enkelt, som att lägga till en användare eller ett blogginlägg, och bygg vidare därifrån

6. **Säkerhet:** Säkerställ att alla databasförfrågningar är skyddade mot SQL-injektioner genom att använda förberedda uttalanden och parameteriserade frågor

Men var bör till exempel hemsidans html, css, javascript placeras? Helst inte rätt av i mappen _Views_, även om det är lätt att tro det, utan snarare med hjälp av till exempel _include_. Där kan filer som header.php, footer.php, och home.php inkluderas. Dessa filer anses "vyer" eftersom de är ansvariga för att visa innehållet till användaren. Men hela den publika delen av en hemsida ges, precis som med "Enkel struktur" ovan, mår väl av en helt egen mapp i projektmappen; nedan kallad _public_ (se [Principer för att implementera MVC med PHP](#principer-för-att-implementera-MVC-med-PHP) nedan). Och då MVC-strukturen snabbt växer i syfte att ta hand om projektets många olika behov, så _kan_ en sådan struktur komma att se ut så här (Café PHP behöver inte alla dessa mappar, men de tre centrala i app och public kommer användas):

![image](https://github.com/TeacherArea/PHP_CafePHP_v2_MVC_project/blob/main/public_html/img/mvc-struktur.jpg)

Skolverkets ord _kodseparereing_ blir troligen nu lite mer transparent. Det kan se svårt och avskräckande ut i början, men det handlar om (_tro´t om du vill_) om att det faktiskt ska vara lättare att skapa och underhålla hemsidor för dig i framtiden. Har du dessutom gjort en bra dokumentation med lite diagram och annat, så kommer du har full kontroll.

[Tillbaka till menyn](#meny-för-arkitektur-och-strukturer)

### MVC med PHP-kod

Filen Model.php

```
class Model {
    public function getData() {
        // Logik för att hämta data från en databas
    }
}
```

Filen Controller.php

```
class Controller {
    private $model;
    private $view;

    public function __construct($model, $view) {
        $this->model = $model;
        $this->view = $view;
    }

    public function displayData() {
        $data = $this->model->getData();
        $this->view->display($data);
    }
}
```


Filen View.php

```
class View {
    public function display($data) {
        include("template.php");
    }
}
```

Filen template.php ("template" ersätts av den sida som ska visas; som home.php, about.php, etc)

```
<!DOCTYPE html>
<html>
<head>
    <title>Min Webbplats</title>
    <link rel="stylesheet" type="text/css" href="style.css">
</head>
<body>
    <h1>Hello world!</h1>
    <div id="data-container">
        <!-- Data från PHP renderas här -->
        <?php echo $data; ?>
    </div>
    <script src="script.js"></script>
</body>
</html>
```

[Tillbaka till menyn](#meny-för-arkitektur-och-strukturer)

### Menyhantering
Utan en väl fungerande navigering har vi ingen hemsida. Tanken är att man ska ha själva menyn på ett ställe (i html). 

1. Om en besökare klickar på en navigeringslänk skickas den som parameter till filen index.php, som som har en funktion som tar hand om parametern och vidarebefodrar den till
2. **Controller**, som har en funktion som skickar parametern till 
3. **Model**, som avgör om det i databasen finns relaterad data till efterfrågad sida. I så fall hämtas data ut från databasen och returneras till **Controller**. Oavsett om data finns eller inte, anropar **Controller**
4. **View**, som nu tar emot två parametrar: dels en med information om vilken sida som avses, dels en som antingen är tom eller innehåller data från databasen. Därmed ges **View** ansvaret för att visa efterfrågad sida på ett bra sätt.

Ett grafiskt sätt att beskriva processen kan vara:

![image](https://github.com/TeacherArea/PHP_CafePHP_v2_MVC_project/blob/main/public_html/img/navigation.jpg)

Vi börjar i html-menyn, som inte behöver ändras så mycket. Det räcker med att varje länk pekar på index.php, och inkluderar en parameter (page) som sätts till värdet (ex: =home) av den sida som ska visas. Det innebär att man skickar parametern via GET, vilket även syns i webbläsarens adressfönster. Då kan man "fånga upp" parametern via  $_GET['page'] i index.php. Så här kan den då se ut.

```
<nav>
    <ul>
        <li><a href="index.php?page=home">Hem</a></li>
        <li><a href="index.php?page=about">Om Oss</a></li>
        <li><a href="index.php?page=contact">Kontakt</a></li>
        <!-- Fler navigationslänkar här -->
    </ul>
</nav>
```
I index.php behövs det några rader kod som tar hand om den nu skickade parametern. Vi har [tidigare](#principer-för-MVC) lärt att det inte är **View** direkt som ska ta hand om användarens input och begäran, utan **Controller**. Detta hanterar index.php, som _kan_ se ut så här (men då lite större projekt har fler än enbart en fil i mappen **Controllers** så måste man hantera routing mer dynamiskt, se [branch: architecture](https://github.com/TeacherArea/PHP_CafePHP_v2_MVC_project/tree/architecture)) och framför allt i index.php:

```
include_once("Controller.php");
include_once("View.php");
include_once("Model.php");

$model = new Model();
$view = new View();
$controller = new Controller($model, $view);

$page = 'home'; // home som standardvärde
if (isset($_GET['page'])) {
    $page = $_GET['page'];
}

$controller->loadPage($page);
```
Den sista raden i koden ovan anropar **Controller**, som tar emot parametern och i sin tur anropar **Model** med samma parameter. Så här kan **Controller** se ut:

```
class Controller {
    // ...
    public function loadPage($page) {
        $data = $this->model->getDataForPage($page);
        $this->view->display($page, $data);
    }
}
```
Sist i koden ovan anropas **View**. Om vi har en fil vid namn View.php i mappen **View**, så ges den nu ansvaret för att visa data och html på ett bra sätt. Så här kan en sådan se ut:

```
class View {
    // Funktionen display() anropas från Controller.
    // Med $data = null gör att den parametern blir "valfri".
    public function display($page, $data = null) { 
        switch ($page) {
            case 'home':
                include("home.php");
                break;
            case 'about':
                include("about.php");
                break;
            // Lägg till fler sidor här
            default:
                include("error.php");
        }
    }
}
```
Okej. Då var det bara en sak kvar att beskriva, nämligen vad som sker i **Model**. Hur avgör den om det finns data i databasen i förhållande till en viss efterfrågad sida? Så här kan en sådan fil se ut:

```
class Model {
    public function getDataForPage($page) {
        switch ($page) {
            case 'home':
                return $this->getHomeData();
            case 'about':
                return $this->getAboutData();
            default:
                // Hantering då ingen specifik data krävs
                return null;
        }
    }

    private function getHomeData() {
        // Logik för att hämta data från databasen
        // Returnerar data eller null om inget finns
    }

    private function getAboutData() {
        // Logik för att hämta data från databasen
        // Returnerar data eller null om inget finns
    }
    // och så vidare för andra sidor
}
```
I **Models** ska naturligtvis kod för att ansluta till en databas även finnas. Eller snarare, för att vara petig, ett anrop till en annan fil där detta sker.

[Tillbaka till menyn](#meny-för-arkitektur-och-strukturer)

### Några ord och kodexempel rörande routing
Om man i mappen **public** skapar en fil som heter .htaccess och i den skriver

```
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^(.*)$ index.php [L]
```
så betyder det att alla felskrivna och andra felaktiga förfrågningar från en användare som inte matchar befintliga filer eller kataloger, skickas av webbservern till index.php. Det är ju bra. Men ännu bättre är att i det läget ta än mer kontroll. Till exempel genom att i index.php (du har säkert vid det här laget klurat ut att det inte kommer finnas någon html/css/javascript i denna fil, utan att den istället fungerar som en ingång till reste av hemsidan. Nu ges ordet index i namnet en bättre förklaring, eller hur) skriva något åt detta hållet:

```
<?php

// Hämta den begärda URL:en
$requestedUrl = $_SERVER['REQUEST_URI'];

// Implementera routing baserad på URL
if ($requestedUrl === '/about') {
    include 'pages/about.php';
} elseif ($requestedUrl === '/contact') {
    include 'pages/contact.php';
} elseif {
    include 'pages/home.php';
}
} else {
    include 'pages/errorpage.php'; // för att skapa en snygg 404-page.
}
```
[Tillbaka till menyn](#meny-för-arkitektur-och-strukturer)

## Steg-för-steg: Skapa struktur, mappar och filer
Äntligen. Nu är det dags att implementera en MVC-struktur. Men glöm inte att göra ett backup på ditt projekt först.

Glöm heller inte att samtidigt studera aktuell [branch: architecture](https://github.com/TeacherArea/PHP_CafePHP_v2_MVC_project/tree/architecture), då avvikelser förekommer. Ett sådant exempel är att Café PHP ju har mer än en controller-fil i mappen **Controller**. Det behöver lite mer dynamisk routing för att ta hand om fler filer. Och samtidigt passar jag på att även göra en egen "page 404"-sida, alltså en sida som besökaren hamnar på om länk eller url inte finns på servern. Hur som helst ...

1. Skapa den struktur som i någon av ovanstående beskrivna (samtliga mappar är det inte säkert att du behöver). Notera att mapparna Models, Controllers och Views befinner sig i en egen mapp; _app_. 

2. Lägga nu hela din tidigare struktur med html-filer, templates, css, img-mappar, javascript-mappstruktur, etc i en egen mapp du kallar _public_. I den är det lämpligt att ha minst fäljande mappar: css, script, img, pages.  I mappen _pages_ läggs alla offentliga html-filerna, nu med filändelsen *.php istället för *.html. Vid behov måste css, javascript och annat länkas om. Det är även här den viktiga index.html ska skapas.

3. Skapa tomma, eller med exempelkoden tidgare i denna artikel, filer i de olika mapparna (lägg märke till att de filer som är ska bli klasser (OOP) har stor bokstav)

   1. **models**
      1. User.php (representerar användare och dess olika interaktioner med databasen)
      2. Article.php (hanterar artiklar)
      3. Comment.php (hanterar kommentarer)

   2. **views**
      1. View.php
      2. login.php (vy för inloggningsformuläret, kan även ingå i View.php)
      3. register.php (vy för registreringsformuläret, kan även ingå i View.php)
      4. userprofile.php
      5. article_list.php
      6. article_view.php
      
   3. **controllers**
      1. HomeController.php (hanterar startsidan och andra sidor)
      2. UserController.php (hanterar händelser som inloggning och registrering
      3. ArticleController.php (för händelser relaterade till artiklar; som att skapa, visa, redigera och ta bort)
      4. CommentController.php (för att hantera kommentarsåtgärder)

   4. **public**
      1. index.php (och mapparna css, img, pages, script)

   5. **config**
      1. config.php (för att hantera databas- och ev. andra inställningar)
      2. Database.php (hanterar databasanslutningar och används av _models_)

   6. **routes**
      1. routes.php

Den sista filen, routes.php hittas placerad i mappen **app**, i en egen mapp **Http** inuti mappen **app** eller i mappen **config**. För små projekt fungerar även root-mappen (alltså projektmappen) fint. MVC i sig har ingen specifik placering av routes.php, så det handlar om personliga preferenser, och de konventioner eller krav som projektet har. I projektet Café PHP hanteras routingen av index.php, vilket skulle behöva ändras den dag projektet skulle växa. Det är dock viktigt att vara konsekvent och att dokumentationen tydligt förklarar projektets struktur (i MVC-ramverket Laravel ligger motsvarande i en egen mapp som heter routes och i Symfoni ligger routingen vanligen i config/routes.yaml).

[Tillbaka till menyn](#meny-för-arkitektur-och-strukturer)

### Steg-för-steg: integrera ditt gränssnitt till den nya strukturen

4. Klipp ut den kod i din index.html som vanligtvis finns mellan &lt;head&gt; och &lt;/head&gt; taggarna, samt den övre delen av &lt;body&gt; inklusive navigeringsmenyn. Lägg den nu istället i den nya filen header.php. Har du fler filer än enbart index.html? Ta bort denna kod från dessa filer. Detta gör att du har ett ställe för head, start på body, nav och header, inte som tidigare på varje sida. Enklare att uppdatera vid behov.

5. I footer.php, inkludera den HTML-kod som vanligtvis placeras i slutet av HTML-dokumentet, som stängande referenser till javascript, &lt;/body&gt; och &lt;/html&gt; taggar. Detta gör att du har ett ställe för införande av javascript, footer-elementet samt avlutningarna på body och html.

6. I mappen **Views** ska varje fil (alla *.php-filer i views-mappen) börja med att inkludera header.php och avsluta med att inkludera footer.php. Detta kan göras med PHP:s include eller require funktioner. Exempel:
```
<?php require 'path/to/header.php'; ?>

<!-- Här börjar sidans unika innehåll -->
<div>
    <h1>Välkommen till vår hemsida!</h1>
    <p>Det här är startsidan.</p>
</div>
<!-- Här slutar sidans unika innehåll -->

<?php require 'path/to/footer.php'; ?>

```

7. Testa sidorna. Om du har gjort allt som du ska skall inget ska se ut att ha hänt. Än. Om inte, dags att börja felsöka.

[Aktuell branch: architecture](https://github.com/TeacherArea/PHP_CafePHP_v2_MVC_project/tree/architecture) | [Tillbaka till menyn](#meny-för-arkitektur-och-strukturer)