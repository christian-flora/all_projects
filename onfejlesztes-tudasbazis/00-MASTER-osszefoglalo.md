---
cim: Önfejlesztési tudásbázis – MASTER összefoglaló
utolso_frissites: 2026-12-04
forrasok_szama: 4 feldolgozva / ~40 a sorban
---

# MASTER összefoglaló

> Témák szerint rendezett, összevont tudás az összes elfogadott és új forrásból.
> Minden állítás mellett a forrás ID-je áll. Ez a teljes anyag megy ki e-mailben.

## Változások a legutóbbi e-mail óta
- Új: **YT-002** (skillek egy év után: típusok, „hobbling”).
- Kivéve a sorból: makett, 3D nyomtatás. Marad: ólomüveg, mozaik.
- A sorban vár még kb. 50 levél linkjei az elmúlt 3 hónapból (`03-feldolgozasi-sor.md`).

## 1. AI fejlesztés
### 1.1 Modellek, prompting, kontextus-kezelés
- **A modellt interjúztatni kell, nem promptot írni neki.** Kérdezzen egyesével: mi a jó eredmény, lépések, eszközök, fájlok, mit javítasz mindig ki. Még ne építsen. `YT-001`
- **Az ellenőrzési kritérium legyen mérhető** („200 szó alatt”, „nincs ellenőrizetlen ár”), ne „legyen jó”, mert a modell különben az átlagos „jót” tippeli. `YT-001`
- **„Hobbling”:** a régi, túl részletes utasítások visszafoghatják az okosabb modellt. Időnként futtasd skill nélkül is, és hasonlítsd össze. `YT-002`
### 1.2 Agentek, automatizálás, eszközök
- **Egy agent + sok skill > sok agent.** A skill egy mappa: utasítás (név + egysoros leírás), sablonok, példák, scriptek. `YT-001`
- **Ha kétszer csinálod, legyen belőle skill.** A legunalmasabb feladattal kezdj. `YT-001`
- **Önellenőrzés a skill végén:** a kimenetet a kritériumok szerint teszteli, és javítja, mielőtt neked mutatja. `YT-001`
- **A javítás a skillbe kerül, nem a chatbe.** Az ütemezett skill mindig küld összefoglalót, ez a visszacsatolás. `YT-001`
- **Rétegek:** modell → agent harness (rendszerprompt, CLAUDE.md, memória) → skillek. Kevés munkaterület-mappa, sok skill. `YT-002`
- **Skill-típusok:** SOP, adatbázis (linkek az adatokhoz), artifact (design system), definíciós (mit értek egy szón), egysoros. `YT-002`
- **Skill készítése:** skill-creatorral, vagy „csináld meg velem egyszer, aztán skillesítsd”, vagy képernyőfelvétellel. `YT-002`

## 2. UX / product design
### 2.1 Szakma, szerep, karrier
- **A sablonos design (komponens-összerakás, layoutok) automatizálódik.** Az érték az üzleti haszonban és a döntésekben van. `WEB-001` (részleges forrás)
### 2.2 UI, design system, vizuális minták
- **„AI-landing sablon” jelei:** pill kicker, kiemelt 2. sor a H1-ben, fényfolt háttér, generikus dashboard. Ha ezt látod a saját munkádban, ott különböztesd meg magad. `WEB-001`
- **Egy akcentszín vezeti a görgetést** sötét háttéren. Erős, de figyelni kell a kontrasztra. `BE-001`
- **A brand konstrukciója (rács, paraméterek) mint storytelling** a case study-ban. `BE-001`
### 2.3 AI a design munkafolyamatban és termékben
- **Artifact skill = design system az AI-nak:** színek, fontok, layout egy skillben, így minden generált anyag márkahű. `YT-002`
- **Az AI-agent vizuális metaforája:** izzó gömb + hangalapú interakció („tartsd lenyomva a szóközt és beszélj”). `BE-001`

## 3. Fotó, retus, színkezelés
_Feldolgozásra vár (5 tétel a sorban)._

## 4. Ólomüveg, mozaik
_Feldolgozásra vár (4 tétel a sorban)._

## 5. Eszközök és erőforrások
| Eszköz | Mire jó | Forrás |
|---|---|---|
| Claude skillek (mappa + SKILL leírás) | ismétlődő feladatok betanítása | `YT-001` |
| Wispr Flow | diktálás, több kontextus gyorsan | `YT-001` |
| skill-creator (beépített skill) | skillek készítése best practice szerint | `YT-002` |
| skills.sh | skill-katalógus (telepítés előtt ellenőrizni) | `YT-002` |

## 6. Nyitott kérdések, ellentmondások
- A WEB-001 „két iránya” zárt (Medium előfizetés). Ha hozzáférsz, kiegészítem.

## 7. Saját teendők (összesítve)
- [ ] A linkfeldolgozást skillként rögzíteni, mérhető ellenőrző listával. `YT-001`
- [ ] Egy ismétlődő UX feladatból (pl. design review) interjúval skillt építeni. `YT-001`
- [ ] Artifact skill a saját design systemedhez. `YT-002`
- [ ] AI-funkciós UI-nál az agent állapotainak (hallgat / dolgozik / kész) vizuális jelzését megtervezni. `BE-001`
