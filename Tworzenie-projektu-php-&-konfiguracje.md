1. Otwieramy command prompot dla node.js ze ścieżki w której chcemy utworzyć projekt

2. composer create-project symfony/skeleton {nazwa projektu}
Jeśli wystąpi: Install of psr/cashe failed to oznacza, że antywirus zabronił w ingerencje pliku

3. Przechodzimy do sciezki w której projekt został utworzony

4. composer require make

5. composer require annotation

6. php bin/console make:controller MainController


PhpStorm - uruchomienie serwera
Po Kliknięciu w Add Configuration klikamy przycisk '+' i wybieramy PHP Built-in Web Server
Zmieniamy port np. na 63343 jeśli nie jest zajęty.
Przed zatwierdzeniem ustawiamy dodatkowo CLI Interpreter poprzez kliknięcie żarówki (Fix) nad przyciskiem Apply

Przemieszczamy się do Deployment i tworzymy serwer na którym będzie uruchamiany
Wpisujemy nazwę serwera po czym w zakładce Connection wskazujemy Folder na lokalizację z htdocs

Zanim uruchomimy strone przechodzimy do Settings (Shiftx2) - w Debugger ustawiamy port ustanowiony wcześniej (63343)

Jeśli w Built-in Web Server zostawiony został domyślny folder wtedy w celu sprawdzenie czy jest ok wchodzimy w link ponizej
http://localhost:63343/public/index.php

Jakkolwiek domyślny folder został zmieniony - link musi być scalony z tym z konfiguracji do index.php


======= Uruchomienie z poziomu node =======
symfony server:start



