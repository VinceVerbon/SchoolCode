# SchoolCode Docs

Start here for any documentation about this repo.

## Structure

- `les/` — **lesinhoud voor de kinderen.** Korte zinnen, veel beeld, middenbouw-niveau. Per lesonderdeel één bestand. Schrijfregels + index in `les/README.md`.
- `toelichting/` — **docent-toelichting** (Vince, lerares, hergebruikers). Hardware-specs, leerdoelen, valkuilen, didactiek-rationale, project-brede keuzes. Schrijfregels + index in `toelichting/README.md`. Researcher-output staat onder `toelichting/research/`.
- `backlog.md` — voorgestelde features en changes. Vince kiest welke opgepakt worden; ondersteunt parallelle chats via worktree + crosslog.
- `multi-chat-coordinator.md` — coördinator/worker-patroon voor parallelle Claude-sessies (Chat A = coördinator, B/C/… = workers; heartbeat-cadans, claim-flow, verificatie). **Worker-chats lezen dit direct na claim.**
- `team-roles.md` — rolverdeling van de drie workers (B=lesbouwer, C=techneut, D=researcher) inclusief verwijzing naar de agent-definities in `E:\MyAI\claude\agents\`.
- `worker-quickstart.md` — **BINDEND** voor alle worker-chats. Drie ijzeren regels (60s heartbeat, crosslog vóór elke werk-actie, stop bij blocked), stap-voor-stap startup, heartbeat-disciplines, anti-patronen. Lezen voordat je iets anders doet.
- `releaselog.md` — short bilingual (EN/NL) index of every tagged release.
- `release-notes/vX.Y.Z.md` — narrative release notes per version (Summary, Highlights, Known Issues, Deployment notes).
- `../sessions/` — narratief logboek per werksessie (één bestand per sessie). Zie `../sessions/README.md`.

## Documentatie-splitsing les/ vs toelichting/

Hard: alles wat lesbouwer schrijft gaat in **één** van die twee, nooit gemengd. Per lesonderdeel twee bestanden — bv. `les/01-elektronica.md` voor de kinderen, `toelichting/01-elektronica-notes.md` voor de docent. Schrijfregels staan in elk submap-README.

## Conventions

### Documentation lives next to the work
- Subject- or course-specific notes go in `docs/<subject>/`.
- Code projects live in their own top-level dir alongside `docs/` (add subdirs as the repo grows).
- Every new top-level dir gets a short `README.md` explaining what's inside.

### Documentation is updated in the same commit as the change
- Behaviour change → CHANGELOG `[Unreleased]` bullet in the same commit.
- New doc → linked from `docs/README.md` (this file) in the same commit.

### Release ritual
See `../CHANGELOG.md` and the full procedure in the project-local `CLAUDE.md` (not committed; lives in the working tree).
