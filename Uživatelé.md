# Uživatelé

V systému existují celkem 3 role **master** (Hlavní správce), **admin** (Správce) a **parent** (Rodič). 

- Do administrátorské části má přístup pouze master a admin.
- Spravovat uživatele může ale pouze Hlavní správce - master.
  - Lze vytvořit nového uživatele, zobrazit si detail uživatele, či uživatele upravit (včetně změny hesla). 

## Mazání vs blokace

Uživatele lze smazat pouze za předpokladu, že na něj nejsou navázány žádné akce v systému. Tj **nevytvořil** žádnou přihlášku nebo **nevložit platbu** do systému. Pokud uživatele nelze smazat, je možné jej **zablokovat**. Poté se nebude moct do systému přihlásit a v případě přihlášení je okamžitě odhlášen. Poté je samozřejmě možné uživatele také odblokovat.
