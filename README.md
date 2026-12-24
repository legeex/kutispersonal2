# Kutis Personal – web

Statický web (čisté HTML/CSS/JS, bez build kroku) nasazovaný na Vercel z tohoto repozitáře.
Německá verze pro firmy hledající subdodavatele, česká verze pro řemeslníky a firmy,
nizozemská stránka pro Nizozemsko a Vlámsko, francouzská pro Valonsko a Brusel.

## Struktura
| Cesta | Obsah |
|---|---|
| `index.html` | Německá úvodní stránka |
| `subunternehmer/` | Rozcestník + 8 stavebních oborů a 3 stránky pro montážní party (regály, prodejny a veletrhy, průmysl) |
| `e7c4a91f5d3b4e0c8a26f17b90d2c653.txt` | Veřejný klíč IndexNow: po změně obsahu jím ohlásíme stránky Bingu (není to tajný údaj) |
| `ratgeber/` | Rozcestník + „Checkliste 2027“ + „Tschechische Firma prüfen“. Minimální mzdy v tabulce a u oborů každý rok v lednu zkontrolovat |
| `anfrage.html` | Německý poptávkový formulář |
| `impressum.html`, `datenschutz.html` | Německé právní stránky |
| `cz/` | Česká verze: úvod, registrace, provozovatel webu, ochrana údajů |
| `nl/` | Nizozemská úvodní stránka (stejné sekce jako německá), `aanvraag.html` = formulář, `privacy.html`. Sekci „Regels“ každý rok v lednu zkontrolovat |
| `fr/` | Francouzská úvodní stránka pro Belgii (stejné sekce jako německá), `demande.html` = formulář, `confidentialite.html`. Sekci „Règles“ každý rok v lednu zkontrolovat |
| `assets/` | `site.css`, `site.js`, písma (lokálně, bez Googlu), obrázky, favicon, logo, OG obrázky (DE, NL, FR) |
| `vercel.json` | Přesměrování starých adres (`/de/…`, `/cs/…`) a hlavičky |
| `sitemap.xml`, `robots.txt` | Pro vyhledávače |
| `api/send.js` | Vercel funkce, která posílá formuláře e-mailem přes Gmail |
| `package.json` | Knihovna pro odesílání e-mailů (nodemailer) |

Když se změní německá úvodní stránka, je potřeba stejně upravit i `nl/index.html` a `fr/index.html`.
Stránky oborů a rádce jsou jen německy; nizozemské a francouzské dlaždice oborů vedou rovnou do formuláře (`?gewerk=…`).

## Oznámení o volných partách
Rámeček pod nadpisem (`class="kp-avail"`) na úvodních stránkách DE/NL/FR, na rozcestníku oborů a u 11 oborů.
Od data v `data-until` se sám neukazuje. Musí být pravdivý: když party volné nejsou, řádek smazat nebo posunout datum.

## Formuláře
Všechny formuláře posílají data na `/api/send` (Vercel funkce), která pošle e-mail přes Gmail.
Nizozemský a francouzský formulář jsou firemní poptávka se skrytým polem `sprache` (NL/FR): jazyk je pak v předmětu,
v e-mailu i na Discordu. Hodnoty výběrů zůstávají německé, přeložený je jen text.
Ve Vercelu (Settings → Environment Variables) musí být nastaveno:

| Proměnná | Hodnota |
|---|---|
| `SMTP_USER` | Gmail adresa, ze které se posílá |
| `SMTP_PASS` | heslo aplikace z Google účtu (16 znaků) |
| `MAIL_TO` | volitelně – kam poptávky chodí (výchozí = SMTP_USER) |
| `DISCORD_WEBHOOK` | volitelně – webhook kanálu na Discordu, kam přijde upozornění na novou poptávku firmy |
| `DISCORD_WEBHOOK_REGISTRACE` | volitelně – webhook kanálu pro registrace z českého webu (když chybí, jdou do `DISCORD_WEBHOOK`) |

Na Discord jde jen profese, počet, termín a místo (u řemeslníka praxe a němčina). Jméno, firma ani kontakt ne –
kdyby tam měly chodit, musí se Discord nejdřív doplnit do `datenschutz.html`, `cz/ochrana-udaju.html`, `nl/privacy.html` a `fr/confidentialite.html`.

Ochrana proti spamu: skryté pole, minimální doba vyplnění, kontrola duplicit, limit 5 odeslání / 10 min z jedné IP
a pravidlo firewallu Vercelu pro `/api/send`. Web nepoužívá cookies.

## Lokální náhled
```bash
python3 -m http.server 8080
```

## Nasazení
Každý push do `main` Vercel automaticky nasadí. Nastavení projektu: Framework **Other**, bez build command, root `.`.

## SEO po spuštění
1. Google Search Console: ověřit doménu a odeslat `https://www.kutispersonal.com/sitemap.xml`.
2. Google Business Profile + recenze od zákazníků.
3. Zpětné odkazy: Auftragsbank.de, wlw.de, LinkedIn, weby partnerů.
4. Každý měsíc nový článek nebo stránka.

## Fotky
`assets/img/dachdecker.*` a `assets/img/baustelle.*` jsou ilustrační fotky z fotobanky (převzaté ze starého webu).
Vlastní fotky z vašich staveb nahraďte se stejným názvem souboru (`.jpg` i `.webp`).
