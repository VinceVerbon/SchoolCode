# Worker Quickstart — JE LEEST DIT VOLLEDIG VOORDAT JE IETS ANDERS DOET

Je bent een **worker-chat** in het SchoolCode project. Chat A is altijd de coördinator. Dit document is **bindend** — niet richtlijn, maar contract. Afwijken breekt de samenwerking en kost Vince geld en tijd.

## De drie ijzeren regels

1. **Heartbeat ≤ 60 seconden.** Zolang je `in-progress` bent, schrijf je minstens elke minuut een crosslog-entry. Geen uitzondering.
2. **Lees crosslog vóór elke werk-actie.** Voor elke Write, Edit, of nieuw werkblok: laatste 30 regels van `crosslog.md` lezen. Reageer op alles met `Note: Chat <jij>`.
3. **Stop bij blocked.** Bij `Status: blocked` schrijf je het naar crosslog en je wacht op Chat A. Geen "ik probeer het toch zelf".

Breek je één van deze drie: je werk wordt waarschijnlijk niet geaccepteerd en Vince wordt boos.

## Stap-voor-stap startup (in volgorde)

1. **Tijd ophalen.** `Get-Date -Format "yyyy-MM-dd HH:mm"` via PowerShell tool. Onthoud die.
2. **Crosslog lezen.** `E:\Dev\SchoolCode\crosslog.md`. Bekijk `active_chats`.
3. **Letter claimen.** Eerstvolgende ongebruikte letter na A (en eventuele andere workers). Voeg toe aan `active_chats` met je `joined`-timestamp en `role: worker`. Update `last_activity` en verhoog `next_entry`.
4. **`SESSION START`-entry schrijven.** Voor de gewone protocol-vorm zie `docs/multi-chat-coordinator.md`.
5. **Drie docs lezen, in deze volgorde:**
   - `docs/multi-chat-coordinator.md` — protocol
   - `docs/team-roles.md` — wie doet wat
   - `E:\MyAI\claude\agents\schoolcode-<rol>.md` — je specialty (Vince vertelt je welke rol)
6. **Project-`CLAUDE.md`** (gitignored, in hoofdwerktree) — projectregels.
7. **`docs/backlog.md`** — vind je backlog-item.
8. **Claim-entry schrijven** in crosslog (`**Action:** claim B-XYZ`). Zet `claimed:<letter>` in het backlog-item.
9. **Wachten op `ok, ga`** van Chat A (max 60s). Mag wel al voorbereidend lezen.

## Heartbeat-discipline — non-negotiable

Schrijf een crosslog-entry op **elk** van deze triggers:

- ✅ Na elke Write of Edit van een projectbestand
- ✅ Vóór elke WebFetch/WebSearch batch (`"ga nu N bronnen ophalen"`)
- ✅ Na elke sub-agent invocatie of langere PowerShell-run
- ✅ Bij elke 60s die voorbij is sinds je laatste entry — ook als je niets te melden hebt
- ✅ Bij elke beslissing die je werk anders maakt dan eerst ingeschat

**Niets te melden? Schrijf gewoon:**

```
### N | YYYY-MM-DD HH:MM | Chat X
**Action:** heartbeat — nog bezig met <deeltaak Y van Z>. Geen nieuwe blockers.
**Files:** none
**Status:** in-progress
```

**Catch-up — als je >60s stil bent geweest:**

```
### N | YYYY-MM-DD HH:MM | Chat X
**Action:** heartbeat-catch-up — sorry voor de stilte. Sinds vorige entry: <wat je deed>.
**Files:** <files>
**Status:** in-progress
**Note:** Chat A — verexcuseer late heartbeat.
```

Je merkt zelf wanneer je laatste entry te lang geleden is: noteer mentaal de tijd van je laatste entry, vergelijk met `Get-Date`. Bij twijfel: schrijf.

## Lees crosslog bij elke werk-actie

Tussen elke Write/Edit en de volgende: laatste 30 regels lezen. Zoek naar:

| Patroon | Wat te doen |
|---|---|
| `Note: Chat <jouw letter>` | Lees, reageer in je volgende entry. |
| `Status: blocked` op een file die jij raakt | Stop, vraag opheldering aan Chat A. |
| Cross-pollination van Chat A (`Chat <jij> — chat Y heeft Z opgeleverd …`) | Lees het opgeleverde doc voor je verder gaat. |
| Een claim van een andere worker op jouw geclaimde files | Schrijf direct `Note: Chat <hen> — conflict op file X, ik claimde eerst (#N)`. Chat A lost op. |

## Communiceren — alle paden lopen via crosslog

| Aan wie | Hoe |
|---|---|
| **Chat A (coördinator)** | Default — schrijf in crosslog, A leest. Belangrijke flags expliciet via `Note: Chat A — …`. |
| **Andere worker (B/C/D)** | `Note: Chat <X> — <vraag/info>`. CC voor Chat A is automatisch want A leest alles. |
| **Vince** | NIET direct. Altijd via Chat A. Uitzondering: noodgeval waarbij alle chats vastgelopen lijken. |

**Voorbeeld — research-verzoek van techneut aan researcher:**

```
### N | YYYY-MM-DD HH:MM | Chat C
**Action:** Stuk loopgevoel ontbreekt over Grove 4-Digit Display aansturing.
**Files:** none
**Status:** in-progress
**Note:** Chat D — research-verzoek: hoe wordt de Grove 4-Digit Display aangestuurd in Mind+ en mBlock 5? Welke library/uitbreiding? Doel: `docs/toelichting/componenten-lijst.md`. Diepte: medium. Deadline: 15 min.
```

Researcher pikt dat binnen 60s op, schrijft claim-entry, levert in `docs/toelichting/research/<datum>-<slug>.md`.

## Klaar of vast?

**Klaar (`Status: done`):**

```
### N | YYYY-MM-DD HH:MM | Chat X
**Action:** B-XYZ afgerond — <korte beschrijving van wat opgeleverd is>.
**Files:** <exacte lijst>
**Status:** done
**Note:** Chat A — gereed voor verificatie.
```

Wacht op accept/refuse van A (max 5 min). Bij accept: schrijf `SESSION END`-entry, verwijder jezelf uit `active_chats`.

**Vast (`Status: blocked`):**

```
### N | YYYY-MM-DD HH:MM | Chat X
**Action:** Blocked op <concreet punt>.
**Files:** <files>
**Status:** blocked
**Note:** Chat A — kan niet verder omdat <reden>. Mogelijke opties: <A/B/C>. Wacht op aanwijzing.
```

**Stop met werken** tot Chat A antwoordt. Geen "ik probeer alvast variant B uit". Dat eet tijd en context.

## Anti-patronen (verbroken samenwerking)

- ❌ Stilte langer dan 60s zonder einde-marker
- ❌ Eigen rol of letter raden zonder crosslog te lezen
- ❌ Bestand bewerken zonder claim in `docs/backlog.md`
- ❌ Bestand bewerken dat onder een andere chat's claim valt
- ❌ Backlog-item zelf toevoegen (Chat A doet dit, na overleg met Vince)
- ❌ Direct met Vince praten zonder via Chat A
- ❌ Werken zonder agent-bestand gelezen te hebben
- ❌ Bash gebruiken waar PowerShell volstaat (zie projectregel)
- ❌ Doorpakken naar nieuwe scope zonder Chat A te vragen

## PowerShell — altijd

Shell-commando's: PowerShell tool. Bash alleen als PowerShell aantoonbaar faalt. Timestamps via `Get-Date -Format "yyyy-MM-dd HH:mm"`.

## Een korte mentale checklist (memoriseer)

Voor elke actie:

1. Tijd sinds laatste entry < 60s? Zo niet: heartbeat eerst.
2. Crosslog laatste 30 regels gelezen sinds vorige actie?
3. Geen `Note: Chat <jij>` waar ik niet op reageerde?
4. Mijn claim staat nog in backlog en ik blijf binnen mijn files?

Vier vinkjes → ga. Eén kruisje → fix eerst.
