# Backlog

Voorgestelde features en changes. **Niet zelfstandig oppakken** — Vince bepaalt prioriteit, volgorde, en welke chats parallel mogen werken.

## Conventies

- **ID** — kort, kebab-case, stabiel zodra toegekend (`B-005`, `B-006`, …). Hergebruik niet.
- **Status** — `proposed` (in backlog, nog niet gekozen) · `claimed:<chat>` (chat X werkt eraan) · `blocked` (wacht op dependency) · `done` (afgevinkt, verschuift na release naar CHANGELOG).
- **Files** — bestanden die het item raakt. Cruciaal voor parallelle chats: items die overlappende files raken kunnen niet tegelijk lopen. Bij `?` is scope nog niet helder.
- **Size** — S (≤30 min), M (30 min – 2 u), L (>2 u of meerdere sessies).
- **Depends on** — andere backlog-ID's die eerst af moeten.

## Parallel werk via git worktree

Wanneer Vince meerdere items parallel laat oppakken:
1. Elk item krijgt eigen worktree onder `E:\Dev\worktrees\SchoolCode\<branch>` (helper-script kan toegevoegd worden als pattern uitbreidt).
2. Branch-naam volgt item-ID: `backlog/<id>-<korte-slug>` (bijv. `backlog/B-001-blokken-tool-keuze`).
3. Chat A claimt door status `claimed:A` te zetten + crosslog-entry. Andere chats zien dit en pakken iets anders.
4. Bij merge: PR met item-ID in titel, na merge status → `done`, item verschuift naar de CHANGELOG `[Unreleased]` sectie.

Volledige multi-chat coördinatie: `crosslog.md` (project root) + `E:\MyAI\docs\crosslog-coworking.md` (full protocol).

## Items

### B-001 — Blokken-programmeertool kiezen voor Arduino Nano + Grove
**Status:** done (2026-05-15 15:34, finale keuze **DFRobot Mind+** op brede criteria; per-module-rijen markeerd als verificatie-niet-blocking; directive Vince #41-reactie)
**Size:** M
**Depends on:** B-002 (componenten-lijst nodig voor concrete compatibility check)
**Files:** `docs/toelichting/blokken-tool-keuze.md` (nieuw), `CHANGELOG.md`
**Doel:** Eén blokken-tool selecteren voor onderdeel 3 van de les. Werkt offline op Windows, ondersteunt Arduino Nano-clone (CH340), heeft Grove-blokken voor de Seeed-modules die Vince inzet. Schaalt qua complexiteit van uiltjes (groep 5) naar uilen (groep 6/7).
**Concrete output:** een `docs/toelichting/blokken-tool-keuze.md` met shortlist, vergelijkings-tabel per Seeed-module, en finale keuze + onderbouwing.
**Shortlist nu:** DFRobot Mind+ (kop), mBlock 5, ArduinoBlocks (online).

### B-002 — Inventariseren Seeed Grove componenten voor de les
**Status:** claimed:C (2026-05-15 15:21, na directive van Vince "regel dat dit niet meer fout gaat")
**Size:** S
**Depends on:** —
**Files:** `docs/toelichting/componenten-lijst.md` (nieuw)
**Doel:** Lijst opstellen van Grove-modules die Vince fysiek wil inzetten. Per module: Seeed model-nummer, Seeed Wiki-link, korte beschrijving, en bij welke lesgroep ingezet (uiltjes / uilen / beide). Vince levert de eerste lijst aan; ik vul de spec aan via Seeed Wiki.
**Concrete output:** `docs/toelichting/componenten-lijst.md` als single source voor wat de hardware-set bevat.

**Input van Vince (2026-05-15) — startlijst, niet uitputtend:**
1. Grove — 4 Digit Display
2. Grove — Digital Distance Meter (IR)
3. Grove — Ultrasonic Distance Meter
4. Grove — Water Sensor v1.2
5. Grove — LED Bar v2.0
6. Grove — LED Button (3 stuks: geel, rood, blauw)
7. Grove — OLED Display 1.12 inch
8. Grove — Water Atomization v1.0
9. Grove — LCD RGB Backlight v4.0

**Aanvullend principe:** er zijn meer componenten bij Vince in voorraad. **Voordat ik een project/oefening voorstel: check-in met Vince welke specifiek beschikbaar zijn,** en of we eventueel custom hardware (bv. motordriver) erbij willen halen. Voorkeur: blijven bij Grove (plug-veiligheid voor leerlingen).

### B-003 — Mappenstructuur les vs. toelichting aanmaken
**Status:** done (2026-05-15 15:28, lesbouwer B)
**Size:** S
**Depends on:** —
**Files:** `docs/les/README.md` (nieuw), `docs/toelichting/README.md` (nieuw), `docs/README.md`
**Doel:** Concrete `docs/les/` en `docs/toelichting/` mappen met elk een eigen README die index + schrijfregels uitlegt. Aansluiten op de bestaande documentatiesplitsing-regel in CLAUDE.md.
**Concrete output:** twee mappen met index-READMEs; `docs/README.md` linkt beide.

### B-004 — Lesontwerp Onderdeel 1: Basis elektronica met wateranalogie
**Status:** proposed
**Size:** L
**Depends on:** B-003
**Files:** `docs/les/01-elektronica.md` (nieuw), `docs/toelichting/01-elektronica-notes.md` (nieuw)
**Doel:** Lesinhoud schrijven voor het elektronica-deel, met consistent uitgewerkte wateranalogie (waterdruk = spanning, stroming = stroom, weerstand = vernauwing/turbine). Beelden/diagrammen op kinderniveau. Toelichting voor lerares legt vertaling naar fysica-vocabulaire uit (zodat ze vragen kunnen pareren).
**Concrete output:** kindvriendelijke les + docent-toelichting; afgestemd op uiltjes-niveau (groep 5), met uilen-uitbreidingen apart.

### B-005 — Lesontwerp Onderdeel 2: Unplugged programmeren
**Status:** proposed
**Size:** L
**Depends on:** B-003
**Files:** `docs/les/02-programmeren-unplugged.md` (nieuw), `docs/toelichting/02-programmeren-unplugged-notes.md` (nieuw)
**Doel:** Activiteiten ontwerpen waarbij kinderen zelf rollen vervullen (sensor / controller / actuator) en een "programma" uitvoeren. Concrete oefeningen voor: sequentie, conditie (als-dit-dan-dat), herhaling, en "tenzij". Geen schermen, geen code.
**Concrete output:** scripts voor 3-5 oefeningen incl. benodigdheden, rolverdeling, en leerdoelen per oefening.

### B-006 — Lesontwerp Onderdeel 3: Arduino + Grove praktijkopdrachten
**Status:** proposed
**Size:** L
**Depends on:** B-001, B-002, B-003
**Files:** `docs/les/03-arduino-grove.md` (nieuw), `docs/toelichting/03-arduino-grove-notes.md` (nieuw)
**Doel:** Praktijk-projectjes ontwerpen die met de gekozen blokken-tool + beschikbare Seeed Grove modules uitvoerbaar zijn door drie parallelle groepen. **Tweefase-aanpak (directive Vince 2026-05-15):** (1) **Eerste project identiek** voor alle drie groepen — lage drempel, iedereen leert basis, bv. met de 3x LED Button (alle drie groepen krijgen dezelfde basis-set). (2) **Daarna gedifferentieerd** — elk groepje een eigen sensor/module + eigen opdracht. Afsluiting met **presentatiemoment** waarin groepen aan elkaar tonen wat ze gemaakt hebben (didactische winst: kinderen leren presenteren + cross-groep-leren). Oplopend in complexiteit per groep; uilen-uitbreidingen apart.
**Concrete output:** lesblok met (a) één gedeeld instap-project (basis-set), (b) drie gedifferentieerde vervolg-projecten (één per groep), (c) script voor het presentatie-moment, (d) bijbehorende blokken-screenshots/exports. Aandachtspunt: gedifferentieerde projecten gelijkwaardig in "wow"-factor zodat geen groep zich achtergesteld voelt.

### B-007 — Lesduur en aantal sessies bepalen
**Status:** proposed
**Size:** S
**Depends on:** —
**Files:** `docs/toelichting/lesplanning.md` (nieuw)
**Doel:** Bepalen hoeveel klasuren beschikbaar zijn (per groep), hoe de drie onderdelen daarover verdeeld worden, en of het in één of meerdere sessies plaatsvindt. Bepaalt de scope-grenzen voor B-004/B-005/B-006.
**Concrete output:** korte planning-doc, ankerpunt voor scope-discussies later.

### B-008 — Hardware-inventarisatie per groep
**Status:** proposed
**Size:** S
**Depends on:** B-002, B-006 (voor finale verdeling gedifferentieerde modules)
**Files:** `docs/toelichting/hardware-per-groep.md` (nieuw)
**Doel:** Per groep (3 stuks) inventariseren wat er in de kit zit: Nano + breakout + Grove-modules + kabels. **Drie kits zijn NIET volledig identiek** (directive Vince 2026-05-15): er is een **basis-set** die in alle drie kits zit (gedeeld instap-project) plus een **gedifferentieerd deel** waarbij elke kit een eigen sensor + bijbehorende opdracht krijgt. Markeer per module: `basis-set 3x` of `gedifferentieerd 1x (kit X)`. Concrete verdeling van gedifferentieerde modules wordt bepaald door lesbouwer in B-006.
**Concrete output:** bill-of-materials per groep (gedeeld + gedifferentieerd duidelijk gescheiden) + check-lijst per kit.

### B-009 — Veiligheid en omgang materiaal
**Status:** proposed
**Size:** S
**Depends on:** —
**Files:** `docs/toelichting/veiligheid.md` (nieuw)
**Doel:** Korte checklist: ESD, USB-kabels strak houden, hoe omgaan met losse Grove-verbindingen (verbinden voor stroom aan), wat NIET doen (geen 5V op 3.3V-only modules, geen verkeerde polariteit op screw-terminals). Vooral docent-georiënteerd zodat lerares en Vince samen op één lijn zitten.
**Concrete output:** half-A4 checklist die ook in print naast elke groepskit kan liggen.
