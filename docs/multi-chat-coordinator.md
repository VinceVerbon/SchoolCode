# Multi-chat coördinator-patroon

Wanneer meerdere Claude Code chats parallel werken aan SchoolCode, geldt onderstaande coördinator/worker-rolverdeling. Dit document is **single source of truth** — elke chat (coördinator én worker) leest dit bij startup.

## Rollen

### Coördinator (Chat A)

- Houdt de letter **A** gedurende de hele werksessie. Wisselt nooit naar worker-rol.
- Verdeelt backlog-items uit `docs/backlog.md` over actieve worker-chats.
- Monitort `crosslog.md` **elke 30 seconden** op done-signalen, blocked-signalen, en heartbeats van workers.
- Controleert opgeleverd werk per item; markeert `done` in `docs/backlog.md` of stuurt terug met concrete feedback via crosslog.
- Houdt workers op de hoogte van elkaars output door verwijzingen naar nieuwe documenten/commits in crosslog-entries.
- Schrijft de session log (`sessions/YYYY-MM-DD-<slug>.md`).
- **Doet zelf geen worker-werk** zolang er actieve workers zijn. Uitzondering: micro-fixes (<1 min) die niemand blokkeren.

### Worker (Chat B, C, D, …)

- Krijgt van Vince bij start een opdracht: een specifiek backlog-item plus de aanwijzing om dit document te lezen.
- Claimt het toegewezen item door:
  1. Crosslog-entry te schrijven met `claim B-XYZ`.
  2. Status in `docs/backlog.md` aan te passen naar `claimed:<eigen letter>`.
- **Heartbeat-regel — schrijft minstens elke minuut een crosslog-entry** zolang het werk loopt (`Status: in-progress`). Mag minimaal zijn ("voortgang: Seeed Wiki spec voor 5/9 modules binnen"). Doel: coördinator (en Vince) zien dat de chat niet vastgelopen is.
- Bij voltooien: crosslog-entry met `Status: done` plus lijst van geraakte bestanden.
- Bij blokkade: crosslog-entry met `Status: blocked` plus expliciete vraag aan Chat A. Stopt met werken tot Chat A antwoord geeft.
- Werkt in eigen git worktree (`E:\Dev\worktrees\SchoolCode\<branch>`) zodat parallelle file-edits elkaar niet raken.

## Werkverdeling — flow

1. Vince start een nieuwe chat en zegt: *"Je bent worker chat in SchoolCode, pak backlog-item B-XYZ op. Lees `docs/multi-chat-coordinator.md`."*
2. Worker leest `crosslog.md`, claimt eerstvolgende letter, leest dit document, leest het backlog-item, schrijft een `SESSION START`-entry.
3. Worker schrijft een entry met `**Action:** claim B-XYZ` en zet `claimed:<letter>` in `docs/backlog.md`.
4. Coördinator detecteert dit binnen 30s, controleert:
   - **Dependencies** uit het backlog-item zijn `done`.
   - **Files** in het item botsen niet met een ander `claimed:`-item.
5. Coördinator antwoordt in crosslog: *"ok Chat X, ga"* of *"wacht — conflict met Chat Y op file Z"*. Worker handelt naar dat antwoord.

## Heartbeats en monitoring

- **Worker:** elke 60s een crosslog-entry zolang `in-progress`. Een entry zonder voortgang ("nog bezig met deeltaak 3 van 5") is OK — vasthouden aan cadans is belangrijker dan inhoud. Volledige discipline staat in `docs/worker-quickstart.md`.
- **Coördinator:** monitort `crosslog.md` **event-driven** in plaats van met een vaste timer (zie sectie hieronder). Bij elke mutatie zoek naar:
  - Nieuwe `Status: done` van workers → start verificatie.
  - Nieuwe `Status: blocked` → antwoord met aanwijzing of escaleer naar Vince.
  - Worker zonder update >90s zonder einde-marker → ping in crosslog (*"Chat X — heartbeat?"*).

### Coördinator monitor-mechanisme — event-driven, niet timer-based

**Achtergrond:** een eerdere versie van dit document zei dat de coördinator elke 30s `crosslog.md` herleest. Dat blijkt **technisch niet haalbaar** als autonome wake-up: het Claude Code platform clampt `ScheduleWakeup` op een minimum van 60 seconden, dus een echte 30s timer-cyclus zonder gebruikersinteractie is onmogelijk.

**Oplossing:** een persistente `Monitor` op de `crosslog.md` mtime, met een PowerShell/bash polling-loop op 3 seconden interval. Bij elke wijziging emit het script één regel naar stdout, wat een notification triggert. De coördinator wordt zo binnen 3 seconden gewekt na een crosslog-mutatie — **strenger dan de oorspronkelijke 30s eis**, en bovendien event-driven (geen idle-polling).

Commando dat de coördinator start (Bash-tool, persistent):

```bash
PREV=""
while true; do
  CUR=$(stat -c %Y /e/Dev/SchoolCode/crosslog.md 2>/dev/null || echo "0")
  if [ "$CUR" != "$PREV" ] && [ -n "$PREV" ]; then
    echo "[CROSSLOG-CHANGED] $(date '+%Y-%m-%d %H:%M:%S') mtime=$CUR"
  fi
  PREV="$CUR"
  sleep 3
done
```

Werkt vanaf Bash-tool (Git Bash) — `stat -c %Y` levert mtime als Unix epoch. Eerste iteratie produceert geen event (PREV is leeg), daarna emit op elke wijziging. Persistent=true, timeout 3600000ms (1 uur) — herstart aan het begin van elke nieuwe coördinator-sessie.

Wanneer een sessie start: coördinator (Chat A) start dit watcher-proces als allereerste actie nadat hij zichzelf in `active_chats` heeft gezet. Wanneer alle workers `SESSION END` hebben en de sessie afsluit: TaskStop op de watcher.

## Verificatie en done-marking

Bij `Status: done` van een worker:

1. Coördinator leest de in de entry genoemde files.
2. Checkt:
   - Voldoet aan **Concrete output** van het backlog-item?
   - Taal Nederlands (zie projectregel)?
   - Juiste doc-tak (les vs. toelichting)?
   - Geen scope-creep buiten het item?
3. **Accepteer:** zet backlog-item op `done`, voeg bullet toe aan `CHANGELOG.md` `[Unreleased]`, schrijf crosslog-entry *"B-XYZ geaccepteerd; bedankt Chat X"*.
4. **Weiger:** laat backlog-item op `claimed:X`, schrijf crosslog-entry met concrete fixes (*"Chat X — graag X.Y herzien, want Z"*). Worker leest dit bij volgende heartbeat, pakt op, schrijft opnieuw `in-progress`.

## Cross-pollination

Als output van Chat B input is voor Chat C's werk: coördinator schrijft een crosslog-entry gericht aan Chat C met de verwijzing.

Voorbeeld:

```
### 12 | 2026-05-15 14:50 | Chat A
**Action:** Cross-pollination — Chat B leverde net `docs/toelichting/componenten-lijst.md` op (B-002 done). Relevant voor Chat C die werkt aan B-006. Chat C — graag die lijst gebruiken voor module-keuze, niet zelf raden.
**Files:** none
**Status:** info
```

Workers lezen zulke entries als onderdeel van hun heartbeat-cyclus.

## Worker chat — startup checklist

Bij sessie-start, in volgorde:

1. Lees `crosslog.md`. Claim de eerstvolgende ongebruikte letter (B, C, …). Vul je in onder `active_chats`.
2. Lees dit document (`docs/multi-chat-coordinator.md`) helemaal.
3. Lees `docs/backlog.md` om je toegewezen item te vinden.
4. Lees het project-`CLAUDE.md` (gitignored — in de hoofdwerktree). Als je in een aparte worktree zit zonder `CLAUDE.md`, kopieer hem éénmalig vanuit hoofdwerktree of werk vanuit hoofdwerktree-checkout.
5. Schrijf een `SESSION START`-entry in crosslog met je toewijzing.
6. Schrijf een claim-entry; zet `claimed:<letter>` in `docs/backlog.md`.
7. Wacht op `ok, ga` van Chat A (max 60s) — of pak gerust al niet-destructief voorbereidend werk op (lezen, structureren).
8. Start je werk. **Eerste heartbeat binnen 60s** na `ok, ga`.

## Coördinator chat — operating procedure

- Bij startup van session: stel je voor als coördinator, lees backlog + crosslog status.
- Zodra eerste worker `claimed:<letter>` zet: begin de 30s-monitorcyclus.
- Verstuur opdrachten/feedback door crosslog-entries te schrijven. Workers lezen via heartbeat-cyclus.
- Bij geen actieve workers meer (alle `SESSION END`): stop de cyclus, schrijf session-log samenvatting.
- **Doe zelf geen worker-werk** terwijl workers actief zijn — context-switch tussen monitoren en typen verstoort de monitorcadans.

## Conflict- en faalmodi

| Situatie | Aanpak |
|---|---|
| Twee workers claimen hetzelfde item | Eerste claim wint (vroegste crosslog-entry); coördinator wijst tweede chat naar ander item. |
| Worker schrijft buiten zijn item-files | Coördinator stopt de worker via crosslog (`Status: blocked` afdwingen) en escaleert naar Vince. |
| Worker stopt met heartbeats >5 min | Coördinator vraagt Vince of de chat nog leeft; eventueel item terug naar `proposed`. |
| Worker doet `git push` zonder PR | Niet doen; alle workers werken in worktree-branch, coördinator (of Vince) merget. |
| Coördinator zelf vastgelopen | Vince activeert nieuwe coördinator-chat; oude wordt worker of beëindigd. |

## Relatie tot andere logs

- `crosslog.md` — real-time coördinatie, kort, append-only. Cadans-spul.
- `sessions/<datum>-<slug>.md` — narratieve sessie-log door coördinator achteraf samengesteld.
- `CHANGELOG.md` — release-georiënteerd, alleen `done` items.
- `docs/backlog.md` — items + status. Bron van waarheid voor "wat moet er gebeuren".
