---
name: onion-design
description: "Basode: egy projekt tervrajza nulláról vagy átszervezéshez — kérdőív a target systemről (mire való, ki dönt, ki használja, ki üzemelteti, mekkora a kockázat, ki dolgozik rajta), és ebből szerepkör-struktúra (hagymahéjak), docs_of_* fa, repó-topológia, mappa-elrendezés és priv/ térkép. Tervet ad; nem hajt végre."
---

# Hagymahéj-tervrajz (basode, a projekt alakja)

Ez a skill egy projekt delivery systemjének **alakját** tervezi meg: milyen hagymahéjak (syslayerek) vannak,
ki dolgozik bennük, hol élnek a dokumentumaik, hány git repó van, és mi hol van a fájlrendszerben. A
kiindulópont a target system: amit építünk, abból vezethető le, hogyan gyártjuk.

**Módszer:** a basode hagymahéj-modellje ([`basode_hu.md`](https://github.com/akos-torok-docca/basode/blob/main/basode_hu.md),
3–4. fejezet, „izoláció agent eltérítési veszélyek miatt”). A skill nem ismétli, hanem alkalmazza.

**Utána:** a `syslayer-silos` (oprendszer-userek, jogok, telepítő script) és a `stakeholder-design`
(stakeholder-panel) a tervrajzból dolgozik.

## Kérdőív (a humán döntéshozóval, egy körben)

1. **Mi a rendszer, és mire való?** Egy bekezdés: kinek milyen problémáját oldja meg. Termék, belső eszköz
   vagy ügyfélprojekt?
2. **Ki dönti el, hogyan működjön?** Termékgazda, megrendelő, szabályozó (adatvédelem, pénzügy), alapító.
   Ki hagy jóvá egy specifikációt, és ki egy architektúra-döntést?
3. **Kik használják?** Felhasználói körök (végfelhasználó, admin, fizető ügyfél); van-e közöttük külső
   szervezet (multi-tenant)?
4. **Ki üzemelteti a környezetét?** Hol fut (felhő, saját gép), hány környezet van (dev, UAT, PROD), ki
   deployol PROD-ra, kinél vannak a titkok?
5. **Mekkora a kockázat?** Kezel-e pénzt, jogosultságot, személyes adatot? Ezek az al-domainek külön `priv/`
   vagy külön repó jelöltjei.
6. **Ki dolgozik rajta?** Emberek (hányan, milyen szerepben) és agentek (melyik harness, melyik modell).
7. **Mi létezik már?** Zöldmezős vagy futó projekt; meglévő repók, doksik, CI.

## Tervrajz (a kimenet)

1. **Szerepkör-struktúra (héjak).** Alapkészlet: founder, delivery architect (DA), product owner (PO),
   ops/infra, dev. A kérdőív alapján összevonsz (YAGNI: egy ember + egy agent projektben a founder és a PO
   egy héj lehet) vagy szétválasztasz (szabályozott al-domain → saját héj). Héjanként: ki dolgozik benne,
   mi a bemenete (DL1, read-only), mi a kimenete (DL2/DL3, a következő héj DL1-e).
2. **`docs_of_*` fa.** Héjanként egy `docs_of_<héj>/` mappa, benne `doclayer1_of_<héj>/` …
   `doclayer3_of_<héj>/`. A target system kézikönyvei a target repóban élnek.
3. **Repó-topológia és mappa-elrendezés.** Ajánlott alapállás:

   ```
   <workspace>/                  ← delivery repo (<projekt>-delivery)
     CLAUDE.md, AGENTS.md        ← a harness a session indulási könyvtárából tölti
     .claude/  .agents/          ← harness-konfig
     docs_of_<héj>/  kanban/  canvas/  hack/
     target/                     ← target repo (<projekt>), külön klón, a delivery repo ignorálja
       apps/  docs/  .github/  AGENTS.md (csak kód-konvenció)
   ```

   - A harness (Claude Code) a `CLAUDE.md`-t és a `.claude/`-ot a session indulási könyvtárából és a
     szülőiből tölti, nem a git repó gyökeréből. Ezért a target repó lehet egy szinttel lejjebb; a `target/`
     alatti `AGENTS.md` / `CLAUDE.md` akkor töltődik, amikor az agent ott dolgozik.
   - **A repó-tagságot a mappa adja, nem egy ignore-lista:** ami a `target/` alatt van, a target repóé,
     minden más a delivery repóé. Nincs két git-könyvtár egy munkafában, nincs fájlonkénti besorolási lista,
     nincs izolált commit-script.
   - **A generikus delivery-réteg a basode plugin.** A háromrészes vágás így adódik: generikus delivery
     (plugin) + projekt delivery data (`<workspace>/`) + target (`target/`).
   - Ára: a target CI-je és worktree-i a `target/`-ből indulnak (`git -C target worktree add …`), a
     scriptek pathjai `target/`-tel kezdődnek.
   - Az agentnek olvashatatlan tartalom (rejtett eval-készlet, kanári-konfiguráció) csak külön repóban,
     a héjak fáján kívül, az agent tokenje által nem olvashatóan élhet.
4. **`priv/` térkép.** Mely mappák kapnak `priv/` almappát (`syslayer-silos` „`priv/` konvenció”): a
   delivery repóban a kapu-scriptek a téma szerinti mappájuk alatt (`hack/<téma>/priv/`); a harness-konfig
   (`.claude/`, `CLAUDE.md`) helyét a harness rögzíti, ezért az explicit védett listán van; a target
   repóban a deploy-vezérlés és a contract-fájlok, amelyeket az implementer véletlenül sem írhat át.
5. **Átadás.** A tervrajz egy fájl a delivery repóban
   (`docs_of_delivery_architect/doclayer1_of_delivery_architect/blueprint.md`), a humán jóváhagyásával.

## Végrehajtás

A skill tervet ad: a tervrajz-fájlt írja meg, a humán döntéshozó jóváhagyásával. Userek, jogok, repók
létrehozása a `syslayer-silos` dolga, a projekt agent-módosítási kapuja szerint.

**Referencia-implementáció:** a Docuversum (közös munkafa két git-könyvtárral — a fenti alapállás ennek
tanulságából ered), a `repo_split_three_way_1580` és az `agent_repo_gate_2171` jegy.
