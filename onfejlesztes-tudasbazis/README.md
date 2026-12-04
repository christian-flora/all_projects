# Önfejlesztési tudásbázis – működési leírás

Cél: YouTube / Instagram / Behance tartalmakból célzott önképzés (AI fejlesztés, UX/product design).
Minden feldolgozott forrásból egy forrás-jegyzet készül, a tanulságok bekerülnek a **MASTER összefoglalóba**, és a teljes MASTER e-mailben megy ki.

## Mappastruktúra

| Útvonal | Tartalom |
|---|---|
| `00-MASTER-osszefoglalo.md` | A teljes, témák szerint rendezett tudás. Ezt olvassa Claude kontextusként, és ez megy ki e-mailben (mindig egészben). |
| `01-forrasok-index.md` | Minden feldolgozott link egy sorban: dátum, platform, cím, státusz, fájl. |
| `02-kovetett-fiokok.md` | Figyelő konfiguráció: e-mail feladók, szűrés, követett fiókok. |
| `_sablonok/forras-sablon.md` | Egy forrás-jegyzet sablonja. |
| `03-feldolgozasi-sor.md` | A még feldolgozandó linkek (e-mailekből), prioritással. |
| `forrasok/{youtube,instagram,behance,web}/` | Forrás-jegyzetek, platformonként (web = cikk, blog). |
| `_archiv/elvetett/` | Elvetett jegyzetek (nem törlünk, csak ide mozgatunk). |

Fájlnév: `ÉÉÉÉ-HH-NN_platform_szerzo_rovid-cim.md` (kisbetű, ékezet nélkül, kötőjel).
Forrás ID: `YT-001`, `IG-001`, `BE-001`, `WEB-001` (folyamatos sorszám platformonként).

## Feldolgozási workflow (linkenként)

1. **Link fogadása** → platform felismerése, duplikáció-ellenőrzés az indexben (ugyanaz az URL = nincs új jegyzet, csak jelzés).
2. **Kinyerés** (Claude beépített böngészője a gépeden):
   - YouTube: cím, csatorna, leírás, fejezetek, teljes átirat (a lejátszó „Átirat megjelenítése” panelje).
   - Instagram: caption, szerző, dátum, carousel képek / reel képkockák vizuális leírása.
   - Behance: projektleírás, eszközök/címkék, modulok szövege, képek vizuális elemzése.
3. **Elemzés** → forrás-jegyzet a sablon szerint (`statusz: uj`).
4. **Beépítés a MASTER-be** → tanulságok a megfelelő témakörbe, forrás ID hivatkozással; duplikált gondolat összevonása, ellentmondás jelölése.
5. **Index frissítése**.
6. **E-mail** → a teljes MASTER a saját Gmail címre. Több link egyszerre = egy e-mail a köteg végén.
7. **Visszajelzés** → válaszban/szálban: `elvet YT-003` → jegyzet `_archiv/elvetett/`-be, tanulság ki a MASTER-ből; `megtart` / `fontos` → relevancia emelése.

## Forrásminőség-jelölés (a jegyzetben `forras_minoseg`)

| Érték | Jelentés |
|---|---|
| `teljes` | Teljes átirat / teljes szöveg + képek elemezve |
| `reszleges` | Csak leírás/caption + vizuális elemzés, átirat nélkül |
| `minimalis` | Csak metaadat (cím, rövid leírás) – a tanulságok bizonytalanok |

## Platform korlátok és fallbackek

| Platform | Ami megy | Korlát | Fallback |
|---|---|---|---|
| YouTube | Átirat, leírás, fejezetek | Felirat nélküli videónál nincs átirat; Shorts-nál gyakran nincs | Leírás + fejezetek + kommentek top szála → `reszleges` |
| Instagram | Publikus poszt captionje | Bejelentkezés nélkül gyakran login-fal; reel hangja nem írható át | Bejelentkezés a beépített böngészőben; különben caption + képkockák → `reszleges` |
| Behance | Leírás, képek, eszközök | Nagy képes projekteknél a szöveg kevés | Vizuális elemzés (layout, tipográfia, színek, komponensek) |
| Privát / törölt / régióhoz kötött | – | Nem elérhető | Index sor `statusz: nem-elerheto`, jelzés neked |
