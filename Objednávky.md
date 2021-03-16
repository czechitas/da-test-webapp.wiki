# Objednávky

## Vytvoření objednávky

Je možné i **bez přihlášení**. Po vyplnění formuláře je odeslán email na email zadaný v objednávce a také na email z konfigurace `config('czechitas.admin_mail')`. Pokud se tyto emaily shodují, je odeslán pouze 1 email.

Při doplnění IČO jsou automaticky z **ARES**u načteny informace o daném subjektu a doplněny do příslušných polí AJAXem.

## Správa objednávky

V administraci jsou vypsány veškeré objednávky a lze v nich také vyhledávat. Zadaný text se **vyhledává v polích** Odběratel, kontaktní osoba, telefon, email a IČO.

Objednávky mohou být ve 2 stavech - **Vyřízená/Zpracovaná** a **nevyřízená**. 
- Nevyřízené objednávky je možné upravovat a doplnit další administrátorská pole. Objednávku lze případně smazat. Dojde ale pouze k **soft-delete**. Objednávku v systému nepůjde najít, ale v databázi zůstane.
- Pokud je objednávka **označena za vyřízenou**, je odeslán email zadavateli a také se zamezí dalším úpravám případně mazání dané objednávky.