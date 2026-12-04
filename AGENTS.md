# AGENTS.md – közös szabálykönyv AI-ügynököknek

Ez a fájl minden AI-ügynökre vonatkozik, amely ebben a repóban dolgozik (Cursor, Claude, Claude Code stb.).
Feladat előtt olvasd el. Ha egy issue vagy a felhasználó mást kér, az az irányadó, de az eltérést írd le a PR-ban.

## 1. Szerepek

| Ki | Mit csinál |
|---|---|
| **Krisztián** (tulajdonos, UX/product designer) | Dönt, priorizál, mergel. Csak ő mergel a `master`-be. |
| **Claude** (claude.ai) | UX-elemzés, specifikáció, GitHub issue-k megírása, PR-review UX / a11y / design ↔ kód szempontból. |
| **Cursor-ügynök** | Implementáció issue alapján, saját branchen, PR-ral. |

Munkafolyamat: **issue (spec) → branch → PR → review → merge (Krisztián)**.

## 2. A projekt

Angular 9 alkalmazás (Angular CLI 9.1, TypeScript 3.8), több kisebb saját projekt egy helyen.

| Útvonal | Komponens | Állapot |
|---|---|---|
| `/` | `src/app/home/` – projektlista | karbantartott |
| `/rstr-life` | `src/app/rstr-life/` – RSTR márka landing (HU) | **aktív fejlesztés** |
| `/orarend` | `src/app/orarend/` (`or2*` komponensek) | 2020-as tanulóprojekt, **ne módosítsd**, hacsak az issue nem kéri |

- Az útvonalak az `src/app/app.module.ts`-ben vannak (`RouterModule.forRoot`), nincs külön routing modul.
- `db.json`: json-server mock adat az órarendhez. Ne töröld, ne írd át.
- Parancsok: `npm start` (dev szerver, `localhost:4200`), `npm run build`, `npm run lint`, `npm test`.

## 3. Git és PR szabályok

- **Soha ne pusholj közvetlenül a `master`-re.** Mindig branch + PR.
- Branchnév: `<ügynök>/<rövid-leírás>-<rövid-id>`, pl. `cursor/rstr-saas-rename-d867`, `claude/agents-md-1a2b`.
- Egy PR = egy issue / egy téma. Ne keverj bele nem kért refaktort vagy formázást.
- PR-cím magyarul, tömören: `RSTR wedding: dupla expozíció szekció`.
- PR-leírásba kötelező:
  - hivatkozott issue (`Closes #12`), ha van
  - mi változott és miért (2–5 pont)
  - **hogyan ellenőrizhető** (melyik útvonal, mit kell nézni)
  - képernyőkép vagy rövid leírás desktop **és** mobil nézetről, ha UI változott
  - eltérés a speckótól, nyitott kérdések
- Függőséget (npm csomagot) ne adj hozzá és ne frissíts kérés nélkül. Angular-verzióváltás csak külön issue alapján.

## 4. Kódolási konvenciók

- `.editorconfig` szerint: 2 szóköz, UTF-8, záró újsor, TS-ben szimpla idézőjel.
- Komponensenként külön `.ts` / `.html` / `.css`, Angular CLI-elnevezéssel (`kebab-case` mappa és fájl, `PascalCase` osztály).
- Stílus komponens-szinten (`*.component.css`). A globális `src/styles.css`-be csak indokolt esetben írj.
- CSS-osztálynevek: rövid, leíró, kötőjeles (`hero-copy`, `cta-primary`). Új blokkoknál BEM-szerű logika: `blokk`, `blokk-elem`, módosító osztály (`.in`, `.scrolled`).
- Mértékegység: `rem`, folyékony méretezéshez `clamp()`. Pixel csak határvonalra / apró részletre.

## 5. RSTR Life – design tokenek

A tokenek CSS custom property-ként a `rstr-life.component.css` `:host` blokkjában élnek. **Új színt, betűt, easinget ne „égess be”: használd vagy bővítsd a tokeneket.**

| Token | Érték | Szerep |
|---|---|---|
| `--ink` | `#14110f` | fő szöveg |
| `--graphite` | `#1c1916` | sötét felületek |
| `--amber` / `--amber-deep` | `#e8a23a` / `#c47a18` | kiemelés, CTA |
| `--cobalt` | `#2a5f8f` | másodlagos akcentus |
| `--glass` | `#6eb0c9` | üveg/mozaik akcentus |
| `--fog` / `--paper` / `--white` | `#f0ebe3` / `#f7f3ec` / `#fffdf9` | háttérrétegek |
| `--mute` | `#7a736a` | másodlagos szöveg |
| `--line` | `rgba(20,17,15,.12)` | elválasztók |
| `--ease` | `cubic-bezier(0.22, 1, 0.36, 1)` | minden átmenet |

- Betűk: **Syne** (márka, címsorok), **Manrope** (szövegtörzs). Betöltés: `src/index.html`.
- Töréspontok: mobil-first, `min-width` media query-k (jelenleg 720 / 800 / 860 px). Új töréspontot csak indokolt esetben vezess be.
- Szekció-felépítés: `section.section` + `id` (horgony a navigációhoz) + `data-reveal="kulcs"` + `[class.in]="visible.kulcs"`. Új szekciónál a kulcsot a `visible` objektumba is vedd fel a `.ts`-ben.

## 6. UX-minimum minden UI-változtatásnál

- **Állapotok**: üres, betöltés, hiba és siker (ahol értelmezhető), ne csak a happy path.
- **Akadálymentesség**: szemantikus elemek (`button` kattintáshoz, `a` navigációhoz), `alt` / `aria-label` a képeknek és ikonoknak, látható `:focus-visible`, legalább 4.5:1 kontraszt a szövegnél.
- **Mozgás**: minden animáció tartsa tiszteletben a `prefers-reduced-motion` beállítást (van rá blokk a CSS végén).
- **Mobil**: 375 px szélességen is ellenőrizd; érintési célterület legalább 44×44 px.
- **Szövegek**: magyar UI-szöveg, tegező, rövid. Ne találj ki tartalmat (árakat, adatokat, ügyféllistát); ha hiányzik, használj egyértelmű placeholdert, és jelezd a PR-ban.

## 7. Amit ne csinálj

- Ne módosítsd az `orarend/` modult és a `db.json`-t issue nélkül.
- Ne törölj meglévő RSTR-ágat vagy szekciót, csak ha az issue kifejezetten kéri.
- Ne tegyél titkot (API-kulcs, token, jelszó) a repóba. **A repó publikus.**
- Ne másolj be harmadik féltől származó képet, logót vagy szöveget engedély nélkül.

## 8. Issue-k

UX-feladathoz használd a `.github/ISSUE_TEMPLATE/ux-feladat.md` sablont. Ha egy issue-ból hiányzik az elfogadási feltétel vagy az edge case-ek listája, implementáció előtt kérdezz vissza az issue-ban.
