---
id: YT-002
platform: youtube
url: https://www.youtube.com/watch?v=IMSYKloMFrE
cim: Anthropic's Engineers Stopped Building AI Agents (Here's What They Build Instead)
szerzo: Jay E | RoboNuggets
publikalva: 2026-11-23
feldolgozva: 2026-12-04
tipus: tutorial
temak: [claude-skillek, agentek, kontextus-kezeles]
nyelv: angol
hossz: 17 perc
forras_minoseg: teljes
relevancia: 5
statusz: uj
email_forras: 2026-12-01, „jó ai megközelítés” – „hmm, ai következő lépés”
---

# Skillek egy év után: 6+1 szint

## TL;DR
Az Anthropic mérnökei szerint egy általános agent (pl. Claude Code) + jó skillek többet ér, mint sok külön agent. Analógia: modell = chip, agent = operációs rendszer, skill = app. A videó szinteket mutat a skill-készítéstől az idegen skilleken át a „skill nélküli” futtatásig.

## Kulcs-tanulságok
- **Három réteg:** modell (mindenkinek ugyanaz) → agent harness (rendszerprompt + saját CLAUDE.md + memória) → skillek.
- **Kevés munkaterület-mappa:** egy mappa = egy „agent”. Kevesebb mappa, több skill.
- **A skill nyílt szabvány** (70+ platform: ChatGPT, Cursor, Copilot), tehát szolgáltatóváltáskor is megmarad.
- **A skill nem csak SOP:** van adatbázis skill (linkek az adatokhoz, pl. ügyfelek), artifact skill (design system: színek, fontok, layout), definíciós skill (mit értek egy szón), egysoros skill (pl. „interjúvolj meg egyesével”).
- **„Hobbling”:** a régi, túl részletes utasítások visszafoghatják az okosabb modelleket. A Claude Code csapata 80%-kal rövidítette a rendszerpromptot.

## Azonnal alkalmazható
1. **Skill creator:** kérd, hogy minden új skillt a beépített skill-creator skillel készítsen (Anthropic best practice).
2. **„Csináld meg egyszer, aztán skillesítsd”:** „Ezt most együtt csináljuk; figyeld a javításaimat, a végén csinálj belőle skillt.” Minden további futás finomítja.
3. **Képernyőfelvételes skill:** vizuális, kattintgatós feladatnál a desktop appban „record a skill”, közben narrálva.
4. **Mások skilljei:** az Anthropic marketplace és a skills.sh, de előbb az agenttel ellenőriztesd, hogy biztonságos-e.
5. **A/B próba skill nélkül:** futtasd ugyanazt skillel és anélkül, és hasonlítsd össze.

## Relevancia a saját munkához
- **UX / product design:** az artifact skill = design system tokenek egy helyen, így az AI által generált anyag is márkahű lesz. Ez közvetlenül átültethető a Figma variable / token logikádra.
- **AI fejlesztés:** megerősíti a YT-001-et. Új elem a „hobbling” és a skill-típusok.

## Kapcsolódik
- [[YT-001]] – ugyanaz az Anthropic-előadás a kiindulópont; a YT-001 az 5 szintes gyakorlati utat adja, ez a skill-típusokat és a korlátokat.

## Kritikus megjegyzés
Erős közösségi és affiliate promóció. Egyes számok (600 000 fájl, 70+ platform) a szerző állításai.

## Saját teendő
- [ ] Egy „artifact skill” a saját design systemedhez (tokenek, tipográfia, komponens-szabályok).
- [ ] Egy definíciós skill a gyakran használt UX fogalmaidhoz (pl. mit értesz „edge case lista” alatt).
