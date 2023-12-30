## Tekniska Krav
För att arbeta med Cafe PHP v2-projektet behövs följande tekniska förutsättningar och verktyg

1. **Programmeringsspråk**: PHP version 7.4 eller högre (med aktiverade tillägg som mysqli eller PDO för databashantering).

2. **Webbserver**: Apache version 2.4 eller högre (ingår vanligtvis i XAMPP/LAMP/MAMP/WAMP-paket).

3. **Databas**: MySQL version 5.7 eller högre (eller motsvarande, som MariaDB).

4. **Utvecklingsmiljö**: Visual Studio Code (helst), PHPStorm, eller en annan IDE som stödjer PHP-utveckling. VSCode-tillägg (rekommenderade): "PHP Intelephense", "PHP Sniffer & Beautifier", och "PHP Debug".

5. **Lokal servermiljö**: XAMPP version 7.4 eller högre (eller motsvarande lokal servermiljö).

6. **Webbläsare**: Chrome, Firefox, Safari, Edge, eller en annan modern webbläsare med stöd för senaste webbstandarder.

7. **Versionshanteringssystem**: Git senaste versionen för versionshantering. Plats: Github.

9. **Testning**: PHPUnit, för att skriva och köra enhetstester.

10. **Ytterligare viktiga verktyg**:

    1. Composer (PHP-paket- och beroendehanterare för att hantera externa bibliotek och verktyg).
    2. Node.js (för att köra verktyg som kan användas i byggprocessen; valfritt).
    3. Postman eller Insomnia (för API-testning och utvärdering; valfritt).

## Installation och förutsättnignar

För att komma igång med projektet, måste detta steg implementeras:

1. Installera och konfigurera en lokal servermiljö som [XAMPP](https://www.apachefriends.org/). Tänk på att du måste ändra standardporten (80) till något mellan ca 1000-65 535 för att det ska fungera i de flesta skolmiljöer.

2. Ladda ner och installera [Visual Studio Code](https://code.visualstudio.com/download), samt lämpliga PHP-tillägg som PHP Debug, PHP Intelephense och PHP Sniffer & Beautifier under fliken Extensions inuti VSCode.

3. Klona [projektets repository på GitHub](https://github.com/TeacherArea/PHP_CafePHP_v2_MVC_project.git) till din egna lokala mapp (helst inte servermiljöns htdocs.

4. Skapa en ny databas i MySQL: använd myPHPAdmin som medföljer i XAMPP; enklast nås den via XAMPP Controler Panel när man klickar på knappen Admin vid raden MySQL.

5. Konfigurera databasanslutningar och miljövariabler som krävs.

6. Navigera till projektet i din webbläsare via localhost för att påbörja interaktion med applikationen.

Samtliga steg tar vi ett närmare grepp under lektionstid.