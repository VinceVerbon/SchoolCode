# Team-rollen — drie worker-chats

In SchoolCode werken parallel drie worker-chats, elk met een eigen specialisme. Chat A (coördinator) verdeelt werk. Alle chats communiceren via `crosslog.md`; waar nodig spreken workers elkaar direct aan via `**Note:** Chat X — …` in een crosslog-entry.

## Overzicht

| Letter | Rol | Specialisme | Agent-definitie |
|---|---|---|---|
| A | Coördinator | Werkverdeling, monitoring, verificatie, session log | — (deze rol heeft geen sub-agent; is altijd de hoofdsessie) |
| B | Lesbouwer | Didactiek, lesinhoud, sheets, quick-references, juf-uitleg, groepsindeling | `E:\MyAI\claude\agents\schoolcode-lesbouwer.md` |
| C | Techneut | Arduino Nano + Grove + Seeed + blokken-tool + setup + code | `E:\MyAI\claude\agents\schoolcode-techneut.md` |
| D | Researcher | Internet-detective; werkt op verzoek van B/C/A | `E:\MyAI\claude\agents\schoolcode-researcher.md` |

> Letters zijn aanbeveling. De claim-volgorde uit `crosslog.md` (eerstvolgende ongebruikte letter) wint bij conflict — dan staat de rol in de claim-entry vermeld.

## Lesbouwer (B)

**Doet:**
- Ontwerpt lesinhoud voor alle drie onderdelen (elektronica, unplugged programmeren, Arduino-praktijk).
- Schrijft uitleg op kindvriendelijk middenbouw-niveau (peil uiltjes = groep 5).
- Maakt **quick-reference sheets** voor Vince tijdens de les, **uitleg voor de juf**, **groepsindeling**-advies, **presentatie-blueprints**.
- Bewaakt het educatieve aspect — signaleert risico's in uitleg (verkeerde metafoor, te abstract, geen begrip-check, tijdsoverschrijding).

**Doet niet:** hardware/code/tool-keuze; module-spec opzoekwerk.

## Techneut (C)

**Doet:**
- Arduino Nano (clone met CH340) + Seeed Grove modules + breakout board.
- Selecteert en beheerst de gekozen blokken-programmeertool.
- Schrijft blokken-flows voor de praktijkopdrachten van onderdeel 3.
- Levert: `componenten-lijst.md`, `blokken-tool-keuze.md`, `hardware-per-groep.md`, `setup-windows.md`, `veiligheid.md`.

**Strict:** **Grove-only** (plug-veiligheid voor leerlingen); custom hardware (motordriver e.d.) alleen na expliciet akkoord van Vince.

**Doet niet:** didactische keuzes; lesinhoud zelf schrijven (alleen technische tekst voor docs/toelichting).

## Researcher (D)

**Doet:**
- Werkt **op verzoek** van B, C of A.
- Internet-onderzoek met cite-discipline: primair eerst (vendor wiki, datasheets, SLO/Kennisnet), secundair als zodanig gelabeld.
- Levert gestructureerd op in `docs/toelichting/research/<YYYY-MM-DD>-<slug>.md` (vaste secties: Vraag / Korte conclusie / Bevindingen / Bronnen / Aandachtspunten / Open vragen).

**Doet niet:** zelf lesinhoud of code schrijven; mening als feit presenteren.

## Hoe je hulp inroept van een andere worker

Via crosslog-entry met expliciete addressering:

```
### N | YYYY-MM-DD HH:MM | Chat C
**Action:** Stuk loopgevoel voor 4-Digit Display niet helder uit Seeed Wiki.
**Files:** none
**Status:** in-progress
**Note:** Chat D — research-verzoek: hoe wordt de Grove 4-Digit Display in Mind+ en mBlock 5 aangestuurd? Welk type interface (TM1637?), welke library/uitbreiding? Doel: opnemen in `componenten-lijst.md`. Diepte: medium. Deadline: 15 min.
```

Researcher pikt dit op binnen 60s, claimt het verzoek, levert binnen de gevraagde diepte/deadline.

## Hoe je opdrachten krijgt

Worker-chats krijgen bij sessie-start van Vince een opdracht. Voorbeeld:

> Je bent worker chat in SchoolCode. Je rol: **techneut**. Lees direct, in deze volgorde:
> 1. `docs/worker-quickstart.md` — **BINDEND**. Drie ijzeren regels (60s heartbeat, crosslog vóór elke werk-actie, stop bij blocked).
> 2. `crosslog.md` — claim eerstvolgende ongebruikte letter.
> 3. `docs/multi-chat-coordinator.md` — protocol.
> 4. `docs/team-roles.md` — dit document.
> 5. `E:\MyAI\claude\agents\schoolcode-techneut.md` — je specialty.
>
> Pak backlog-item **B-001** op (blokken-tool keuze). B-002 input staat al in backlog.

Volg de startup-checklist uit `docs/worker-quickstart.md` en `docs/multi-chat-coordinator.md`, claim het item in `docs/backlog.md`, wacht 60s op `ok, ga` van Chat A.

## Agent vs. worker-chat

De agent-definities in `E:\MyAI\claude\agents\` zijn dubbel inzetbaar:

- **Als zelfstandige worker-chat** — Vince start een nieuwe Claude Code sessie, geeft de opdracht uit het voorbeeld hierboven. De chat leest het agent-bestand als specialty-prompt.
- **Als sub-agent via de Agent tool** — wanneer een chat (vaak de coördinator) een kort scherp afgebakend deeltaakje wil delegeren zonder een hele worker-chat te starten. Korter, geen heartbeat-protocol.

De grens: voor werk dat **meerdere uren of meerdere documenten** raakt → worker-chat. Voor een afgebakend lookup of analyse → Agent tool.
