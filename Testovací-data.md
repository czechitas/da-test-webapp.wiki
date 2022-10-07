Při instalaci aplikace automaticky vytváří schéma databáze a 2 základní účty. Součástí aplikace jsou ale další data, které je možné importovat také.

## Vytvoření databázového schématu a základních účtů

Při instalaci na Heroku jsou automaticky spuštěny skripty definovány v composer.json v sekci `post-install-cmd`.

1. Příkaz `php artisan migrate --force` provede migrace definované v `database/migrations`
1. V souboru `2021_03_01_214449_seed_data.php` je spuštěn import dat ze souboru `database/seeds/DatabaseSeeder.php`
1. Po čerstvé instalaci jsou tedy **vloženy 2 uživatelské účty** definované ve [zmíněném souboru](https://github.com/czechitas/da-test-webapp/blob/master/database/seeds/DatabaseSeeder.php).

### Oprava 2 hlavních uživatelských účtů

Po čisté instalaci je vložen `master` a `admin` účet, viz link výše. Účastnice si často tento jediný master účet zablokují nebo změní heslo apod. Pro opravu obou účtu stačí spustit tento SQL skript.

```sql
INSERT INTO users(name, email, password, is_blocked, role, created_at, updated_at)
VALUES ('Robin Master', 'da-app.master@czechitas.cz', '$2a$10$9.s3g73qFiLWzEF9JJrdNOvXpR7BGnoa6LJPdlqUWf0XyY22XF9fS', 0, 'master', NOW(), NOW()),
('Lišák Admin', 'da-app.admin@czechitas.cz', '$2a$10$m7J/m9aXXJheS6vCmEiIp.0ltjVKcQL.iNmqviCRYMMAQFTWoCAey', 0, 'admin', NOW(), NOW())
ON DUPLICATE KEY UPDATE name=VALUES(name), email = VALUES(email), password = VALUES(password), is_blocked = 0, role = VALUES(role), updated_at = NOW();
``` 

## Smazání existujícího DB schématu a znovu vytvoření

Pro smazání všech dat a znovu vytvoření lze spustit `artisan` příkaz:

```bash
php artisan migrate:refresh
```

> :information_source: Jak spustit `artisan` příkazy v Heroku popisuje [kapitola níže](#spouštění-artisan-příkazů-v-běžící-aplikaci)

## Testovací data včetně objednávek, termínů a přihlášek

Kromě dvou základní účtů je možné importovat také dodatečná data:

- **2 objednávky** - od každého typu jedna
- **4 kategorie** - 2 první úrovně a 2 druhé úrovně
- **2 termíny** - jeden již proběhlý, další 4 měsíce v budoucnu od aktuálního data
- **10 přihlášek** - 4 pro proběhlý termín (1 odhlášená, 1 zrušená) a 6 pro budoucí termín (1 odhlášená 1 zrušená)
- **4 platby** - 3 pro žáky z proběhlého termínu a 1 pro žáka z budoucího termínu

Data je možné importovat spuštění a `artisan` příkazu:

```bash
php artisan db:seed --class=TestDataSeeder
```

> :information_source:  Jak spustit `artisan` příkazy v Heroku popisuje [kapitola níže](#spouštění-artisan-příkazů-v-běžící-aplikaci)

#### Automatické vložení všech dat při vytvoření aplikace

Pokud je žádoucí, aby se při migraci ihned vložila všechna data, je možné v souboru `database/seeds/DatabaseSeeder.php`
odkomentovat řádek `Artisan::call('db:seed', ['--class' => 'TestDataSeeder' ,'--force' => true]);`.

## Spouštění `artisan` příkazů v běžící aplikaci

Příkazy se v Heroku spouští přes konzoli

1. Otevřít detail aplikace
1. Přes tlačítko *More* a *Run Console*
1. Vložit požadovaný příkaz


