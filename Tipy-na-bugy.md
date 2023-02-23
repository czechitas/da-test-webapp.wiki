## Jak na vlastní bugy - kde co najdu
HTML šablony (včetně šablon pro PDF a emaily) jsou ve složce: `resources/views/`

V šablonách/systému se používají **překladové konstanty**, které jsou v `resources/lang` 
Ty se získávají pomocí
```blade 
{{ trans(file.constants.nested') }}
{{-- nebo --}}
@lang('file.constants.nested.arrays.value')
```

- **CSS** jsou tvořeny pomocí **Bootstrap 4**, které jsou v `resources/assets/sass`
- **JS** je ve složce `resources/assets/js`

Při **změně CSS/JS** je potřeba spustit webpack a znovu zkompilovat pomocí `npm run build`.

## Tipy na bugy

Některé z těchto bugů jsou implementovány ve větvi `bugs-bugs-bugs`.

---

### "Neopravitelný bug" - QR platba nefunguje

QR kód pro platbu zobrazovaný v detailu přihlášky nebo v emailu nefunguje. Lze ověřit pomocí bankovní aplikace v mobilu. Tento bug je zde záměrně a nedoporučoval bych jej opravovat, aby při testování někdo omylem platbu reálně neodeslal. Takže ani neřeknu, jak jej opravit…

---

### Chyby v konfigu - deadline přihlášek/úprav/odhlášení

Požadavky na ukončení možnosti vytvářet přihlášky, měnit je nebo odhlašovat X dní před začátkem/koncem kurzu nesedí.

**Vytvoření bugu**: Změnit konstanty v `config/czechitas.php`

---

### Pád aplikace v rodičovské části při smazání termínu

Rodič vytvoří přihlášku, ta je následně zrušena (a všechny další v termínu) a termín je smazán. Po přístupu do rodičovské části nastane chyba.

**Vytvoření bugu**: V `app/Service/Models/StudentService.php@getListForParent` stačí zakomentovat řádek `$query->withTrashed();`

---

### Vyhledávání žáků podle rodiče/variabilního symbolu/data narození

V administraci nelze vyhledávat Přihlášky podle jména rodiče, variabilního symbolu i data narození. (Normálně má jít)

**Vytvoření bugu**: Stačí zakomentovat v `app/Http/Controlers/Admin/StudentController.php@getTableColumns` následující řádky (nebo jen některé):

```php
->addColumn((new Column('parent_name'))->notInData()->noOrder())
->addColumn((new Column('birthday'))->notInData()->dateSearch('%d.%m.%Y')->noOrder())
->addColumn((new Column('birthday'))->notInData()->dateSearch('%e.%c.%Y')->noOrder())
->addColumn((new Column('variable_symbol'))->notInData()->noOrder())
```

---

### Vyhledávání termínu podle názvu kategorie

V administraci nelze vyhledávat termíny podle názvu kategorie. (Normálně má jít)

**Vytvoření bugu**: Stačí v `app/Http/Controllers/Admin/TermController.php@getTableColumns` u řádku

```php
->addColumn((new Column('category.name'))->jsonAlias('category')->noOrder())
// Změnit na
->addColumn((new Column('category.name'))->jsonAlias('category')->noOrder()->search(null))
```

---

### Lze upravovat a/nebo mazat již vyřízené objednávky

Objednávky ve stavu **Vyřízená/Zpracovaná** lze mazat a/nebo upravovat. Normálně to nelze.

**Vytvoření bugu**: V `app/Policies/OrderPolicy.php@update` a/nebo `@delete` stačí zakomentovat druhou část podmínky. Příklad: 

```php
return $user->isAdminOrMore() && !$order->isSigned();
// změnit na
return $user->isAdminOrMore(); // && !$order->isSigned();
```

---

### Rodič uvidí soukromou poznámku v detailu přihlášky

V detailu přihlášky v rodičovské sekci lze vidět soukromou poznámku, kterou má vidět jen administrátor.

**Vytvoření bugu**: V `resources/views/students/show.blade.php` přidat někde do tabulky (třeba pod poznámku). Pole se zobrazí, pouze pokud je poznámka vyplněna. Lze i vynechat IF a pak tam řádek bude vždy.

```blade
@if (!empty($student->private_note))
    <tr>
        <td>@lang('students.form.note_private'):</td>
        <td>{{ $student->private_note }}</td>
    </tr>
@endif
```

---

### Zablokovaný uživatel se může přihlásit/zůstane přihlášen

Pokud správce zablokuje uživatele, je ihned odhlášen a nemůže se znovu přihlásit. Lze zde vytvořit dvojitý bug.

**První krok**: v `app/Http/Middleware/CheckDisabledUsers.php` zakomentovat vše kromě `return $next($request);`

**Druhý krok**: v `app/Http/Auth/LoginController.php@authenticated` dát `return;` na začátek metody.

Při aplikaci obou kroků zablokovaný uživatel zůstane přihlášen a bude se moct přihlásit. Pokud se aplikuje pouze krok 1, bug bude náročnější. Uživatel se nebude moct přihlásit, ale pokud je přihlášen v době blokace, zůstane nadále přihlášen.

---

### Správce (admin) může spravovat platby u přihlášky

I Správce (**admin**) může spravovat platby u přihlášek. Normálně to může pouze Hlavní správce (**master**).

**Vytvoření bugu**: V `app/Policies/StudentPolicy.php@addPayment` nahradit řádek:

```php
return $user->isRoleMaster();
// za
return $user->isAdminOrMore();
```

---

### Při změně odhlášky či zrušení se odešle email bez ohledu na zaškrtnutí checkboxu

Pokud admin provede změnu Odhlášení či Zrušení a zruší políčko Odeslat rodiči upozornění na změnu, email je stejně odeslán.

**Vytvoření bugu**: V `app/Services/Models/StudentService.php@updateLogout` nebo `@updateCanceled` provést následující změnu:

```php
$sendNotification = $data['send_notification'];
// nahradit za
$sendNotification = true;
```

---

### Systém chce vždy vyplnit pole se zdravotním omezením

Bez ohledu na zaškrtnutí či nezaškrtnutí pole Ano, žák má zdravotní omezení nelze odeslat formulář, pokud pole pro výpis omezení nebo vyplněno.
Zároveň ale při nezaškrtnutí a vyplnění tyto údaje nejsou uloženy.

**Vytvoření bugu**: V `resources/assets/js/partials/student.js` zakomentovat řádek níže 
a spustit `npm run build`.

```js
app.toggleYesInput.init('#restrictions', '#restrictions_yes', app, this);
```

---

### Chyba systému při pokusu o stažení potvrzení o zaplacení

Požadavek skončí chybou 500 při pokusu o stažení potvrzení o zaplacení. (nutné splnit všechny prerekvizity aby se tlačítko zobrazilo).

**Vytvoření bugu**: V souboru `app/Services/Models/StudentService.php@certificatePayment` vyměnit první parametr - název šablony za neexistující:

```php
return $this->generateCertificatePdf('payment', ['paymentDate' => $lastPayment->received_at]);
// Vyměnit 'payment' za něco jiného, třeba takto
return $this->generateCertificatePdf('no_payment',['paymentDate'=>$lastPayment->received_at]);
```

---

### Špatné údaje v potvrzení

V obou potvrzeních (o příhlášení i o zaplacení) se zobrazuje špatné jméno dítěte

**Vytvoření bugu**: V souboru `resources/views/pdf/layout/certificate.blade.php` provést něco takového - natvrdo napsat do šablony jiné jméno:

```html
<div class="row">
    <div class="header">Jméno a příjmení dítěte:</div>
    <div class="value">Pepa Zdepa</div>
</div>
```

---

### Odeslání informace o změně správcem při změně pouze soukromé poznámky

Pokud správce provede v přihlášce změnu pouze soukromé poznámky, odešle se rodičům email. Normálně se to nemá dít.

**Vytvoření bugu**: V `app/Services/Models/StudentService.php@update` provést změnu - zakomentovat podmínku ať se `$student->notify()` volá vždy

```php
try {
    // if (!(\count($dirty) == 1 && isset($dirty['private_note']))) {
        $student->notify(new StudentUpdatedNotification($student));
    // }
} catch (\Throwable $e) {
```

---

### Chyba v exportu do Excelu

Po exportování přeplatků či nedoplatků nejsou ve sloupci Přeplatek či Nedoplatek správné hodnoty.

**Vytvoření bugu**: V `app/Services/ExcelExportService.php@exportOverUnderPaid` na řádku 216 - 217 změnit nějak klasickou Excelovskou formuli

---

### Při úpravě přihlášky rodičem se nic nezmění, ale vyskočí success hláška

Pokud rodič provede změnu v přihlášce, je notifikován, že změna proběhla v pořádku, ale nic se reálně neuloží do DB.
Vytvoření bugu: V `app/Http/Requests/Student/UpdateStudentRequest.php@getData` změnit: 

```php
return $data;
// změnit na
return [];
```

---

### Při změně hesla se nemusí shodovat obě pole pro heslo

Při změně hesla v Profilu uživatele se pole Kontrola hesla nemusí vyplnit, ani se nemusí shodovat s polem Heslo a dojde ke změně hesla.
Vytvoření bugu: V `app/Http/Requests/Profile/UpdateProfileRequest.php@rules` změnit:

```php
'password' => ['nullable', Password::defaults(), 'confirmed'],
// změnit na
'password' => ['nullable', Password::defaults()],
```

---

### Přihláška jde odeslat i bez odsouhlasení podmínek a GDPR

Při vytváření přihlášky rodičem není nutné zaškrtnout pole Souhlasím s … a přihlášku je možné úspěšně vytvořit.

***Vytvoření bugu***:
1. V `resources/views/students/create.blade.php` u elementu `#terms_conditions` odebrat `required` atribut.
2. V `app/Http/Requests/Student/CreateStudentRequest.php@rules`:

```php
$rules = [
    ...
    // Smazat/zakomentovat následující
    'terms_conditions'  => 'accepted',
];
```

---

### Při zadání/změně IČO se nestahují data z ARESu

Při vytváření objednávky se při vyplnění nebo změně pole IČO nestahují data z ARESu. Nic se neděje

**Vytvoření bugu**: V `resources/assets/js/partials/order.js` na řádku 6 zakomentovat:

```js
// zakomentovat nebo smazat, pak spustit npm run build
this.ares.init(app);
```

---

### Požadavky na heslo
Normální situace: Při registraci nebo změny hesla je nutné aby heslo mělo alespoň 6 znaků, musí obsahovat malé i velké písmena a čísla.
Lze vytvořit bug tak, že pravidla budou striktnější nebo méně striktní

**Vytvoření bugu**: V `app/Providers/AppServiceProvider.php` lze změnit nastavení požadavků na hesla
```php
Password::defaults(static fn () => Password::min(6)->letters()->mixedCase()->numbers());
```

---

### Po změně obrázku kategorie browser má ulžeon starý v cache

Když se změní obrázek kategorie, změní se `?v=XXX` v URL aby se invalidovala cache. Bug lze vytvořit tak, že se zruší `?v=XXX` parametr a vrátí se jen URL bez parametru.

> :information_source: Toto může vypadat jako bug, kdy se obrázek neuloží. Stačí ale mít otevřené Dev Tools a zakázanou cache a výměna obrázku bude fungovat. 

**Vytvoření bugu**: V `app/Services/Models/CategoryService.php@getImageUrl` vložit na první řádek funkce:

```php
return UploadStorageService::url($this->getImagePath());
``` 

--- 

### Zobrazení odeslaného emailu vrací error 500

Při zobrazení obsahu odeslaného emailu se zobrazí Error 500 jak v sekci rodiče tak admina.

**Vytvoření bugu**: V `app/Services/Models/SendEmailService.php@getFileContent` vložit na první řádek funkce:

```php
return null;
``` 

### Špatné Czechitas logo ve footeru

V `public` složce je navíc jedno další logo, které není validní logo Czechitas a lze jej použít.

**Vytvoření bugu**: V `resources/views/layouts/__footer.blade.php` vyměnit obrázek:

```blade
<img src="{{ asset('img/logo_footer.png') }}" alt="Logo" class="mb-3">
{{-- Vyměnit za --}}
<img src="{{ asset('img/logo_footer-old.png') }}" alt="Logo" class="mb-3">
``` 

---

### Pomalé načítání seznamu odeslaných emailů v rodičovské sekci

Při vstupu na stránku odeslaných emailů v rodičovské sekci se seznam načítá strašně dlouho `> 10s`.

**Vytvoření bugu**: V `app/Http/Controllers/StudentController.php@sendEmails` vložit na začátek funkce `sleep(10);`

---

### Pod 760px se rozpadá responzivní zobrazení

Nejvíce to lze pozorovat na menu, které se nezmění na "hamburger". Takže na menších displejích přetéká. Po přihlášení je menu většinou menší, takže je to lépe pozorovatelné bez přihlášení.

**Vytvoření bugu**: V `resources/assets/sass/_custom_settings.scss` vložit na konec kód níže a spustit `npm run build`.

```scss
$grid-breakpoints: (
  xs: 0,
  sm: 20px,
  md: 28px,
  lg: 992px,
  xl: 1200px
) !default;
```

---

### XSS (Cross-site scripting) zranitelnost

V systému je pár XSS zranitelností. Nejjednodušší je do daných polí vložit třeba `<script>alert(1);</script>`. To vyhodí jen pop-up. Pro trochu razantnější "útok" lze vložit třeba `<script>document.body.innerHTML=""</script>`.

Nejjednodušší je zakomentovat tento kód v `resources/assets/js/partials/app.js`.

```js
if (this.dtConfig.columns) {
  var targets = [];
  for (var i = 0; i < this.dtConfig.columns.length; i++) {
    targets.push(i)
  }

  if (this.dtConfig.columnDefs) {
    this.dtConfig.columnDefs.push({targets:targets, render: this.preventXSSRenderer});
  }else{
    this.dtConfig.columnDefs = [{targets:targets, render: this.preventXSSRenderer}];
  }
}
```

Poté je možné kód vkládat `<script>` do těchto polí:

  - Uživatelé, pole jméno
  - Objednávky, pole Odběratel
  - Přihlášky, pole jméno i příjmení
 
A možná pár dalších, na které jsem zapomněl


---

### Jiná FE a BE validace při úpravě přihlášky rodičem (Bug no. 39)

1. Pole pro jméno a příjmení je readonly. Pokud se jeho hodnota změní, bude přesto uloženo.
1. Přidáním dalšího pole `term_id` lze změnit také termín přihlášky

**Vytvoření bugu**: V `app/Http/Requests/Student/UpdateStudentRequest.php` zakomentovat všechny řádky s `unset` kromě s `terms_conditions`.

Následně přes vývojářské nástroje:

1. Odebrat `readonly` atribut na stránce editace přihlášky v sekci rodiče a změnit pole.
1. Přidat pole `<input type="text" name="term_id">` a změnit ID termínu a odeslat.