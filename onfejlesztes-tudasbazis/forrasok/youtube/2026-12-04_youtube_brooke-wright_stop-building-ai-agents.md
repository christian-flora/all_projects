---
id: YT-001
platform: youtube
url: https://youtu.be/aIFSyVv0lQ8
cim: Anthropic Says STOP Building AI Agents (Do This Instead)
szerzo: Brooke Wright – AI Strategist + Educator
publikalva: 2026-11-26
feldolgozva: 2026-12-04
tipus: tutorial
temak: [claude-skillek, automatizalas, prompting, workflow]
nyelv: angol
hossz: 16 perc
forras_minoseg: teljes
relevancia: 5
statusz: uj
email_forras: 2026-12-03, magadnak küldve
---

# Agentek helyett skillek: 5 szint az első skilltől az ütemezett futásig

## TL;DR
Egy erős asszisztens (Claude) + sok „kézikönyv” (skill) hatékonyabb, mint egy csapat agent, amit pásztorolni kell. A skill egy mappa: utasításfájl + sablonok + scriptek. Öt lépésben jut el az ember az interjútól az ütemezett, visszajelző skillig, kód nélkül.

## Kulcs-tanulságok
- **Agent = új munkatárs, skill = betanító kézikönyv.** Több agent = több token, több felügyelet. Egy agent + sok skill olcsóbb és megbízhatóbb.
- **A skill egy mappa:** utasítás (név + egysoros leírás a tetején, ez alapján dönti el a modell, hogy megnyitja-e), sablonok, példafájlok, scriptek.
- **„Claude HQ”:** egyetlen gyökérmappa témánkénti almappákkal és egy „térképpel”, ami megmondja, hol van a kontextus és melyik skill mire jó.
- **Szabály:** amit kétszer többször csinálsz, abból skill lesz. Kezdd a legunalmasabb feladattal, mert ott tudod, milyen a jó eredmény.
- **A legfontosabb input a „mindig kijavított hibák”** (hangnem, kerülendő szavak). Ezeket nem szoktuk promptba írni.

## Azonnal alkalmazható (az 5 szint)
1. **Interjú:** „Interjúvolj meg a feladatról, egyszerre egy kérdést. Mi a jó eredmény, lépések, eszközök, fájlok, mit javítok mindig ki, honnan tudom, hogy kész. Még ne építs semmit.”
2. **Skill + eszköztár:** „Csinálj ebből skillt; a bevált sablonokat, példákat, scripteket mentsd a skill mappájába, és írd bele, hogy ezeket használja újra. Előbb mutasd a tervet.”
3. **Önellenőrzés (a fő trükk):** „Mielőtt bármit mutatsz, teszteld az interjú kritériumai és a példák alapján, javítsd, ami elbukik, és írd le, mit ellenőriztél.” A kritérium legyen mérhető (pl. „200 szó alatt”, „nincs meg nem erősített ár”), ne „legyen jó”.
4. **A skillt javítsd, ne a chatet:** a kézzel javított végeredményt mutasd vissza, és kérd, hogy frissítse a skillt. Ha valamit kétszer javítasz, az egy mondat a skillbe.
5. **Ütemezés:** ha háromszor egymás után jó, menjen ütemezve, és mindig küldjön rövid összefoglalót (mit csinált, miben bizonytalan). Ez a visszacsatolási hurok.

## Relevancia a saját munkához
- **AI fejlesztés:** pontosan ez a minta illik erre a tudásbázisra is: a linkfeldolgozás egy skill (sablon + ellenőrzés), a heti review e-mail az 5. szint visszajelzése.
- **UX / product design:** a „mi a jó eredmény” + mérhető elfogadási kritériumok ugyanaz, mint egy jó design spec vagy definition of done.

## Kulcs-momentumok
- `1:36` agent vs. skill analógia
- `2:14` mi van egy skill mappában
- `5:13` interjú prompt
- `8:51` önellenőrzés, mérhető kritériumokkal
- `11:27` a skill javítása visszacsatolással
- `12:51` ütemezett futás + összefoglaló riport

## Kritikus megjegyzés
A szerző a saját fizetős közösségét is hirdeti, és a „6 számjegyű havi bevétel” állítás nem ellenőrizhető. Az Anthropic-előadásra csak hivatkozik, nem mutat belőle részletet; az eredeti előadást érdemes külön megnézni.

## Saját teendő
- [ ] A linkfeldolgozó workflow-t skillként rögzíteni, mérhető ellenőrző listával (pl. minden jegyzetben van TL;DR, forrásminőség, legalább 1 azonnal alkalmazható pont).
- [ ] Az ismétlődő UX feladataidból (pl. design review, handoff) kiválasztani a legunalmasabbat, és interjúval skillt építeni belőle.
