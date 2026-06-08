# Changelog

All notable changes to SchoolCode are documented here. Format based on [Keep a Changelog](https://keepachangelog.com/).

## [Unreleased]

### Added
- Initial repo scaffold: `docs/`, change/release trail (`CHANGELOG.md`, `docs/releaselog.md`, `docs/release-notes/`), crosslog, project-local `CLAUDE.md`, `.gitignore`, `README.md`.
- `sessions/` map met `README.md` voor narratieve session logs per werksessie. Gelinkt vanaf `docs/README.md`.
- `docs/backlog.md` — voorgestelde features/changes als discrete items (B-001..B-009), met conventies voor status, files, size, dependencies en parallel werk via git worktree. Gelinkt vanaf `docs/README.md`.
- `docs/multi-chat-coordinator.md` — coördinator/worker-patroon voor parallelle Claude-sessies in dit project: Chat A is coördinator, B/C/… zijn workers; heartbeat-regel (worker elke 60s, coördinator monitort elke 30s); claim/verificatie-flow; conflict- en faalmodi. `crosslog.md` Protocol-sectie wijst naar dit document.
- `docs/team-roles.md` — drie worker-rollen: **B=lesbouwer** (didactiek, lesinhoud, sheets, juf-uitleg), **C=techneut** (Arduino + Grove + blokken-tool), **D=researcher** (internet-detective, werkt op verzoek). Verwijst naar agent-definities in `E:\MyAI\claude\agents\schoolcode-{lesbouwer,techneut,researcher}.md`. Bevat opdracht-template voor opstart worker-chat én uitleg agent vs. worker-chat.
- `docs/worker-quickstart.md` — bindend startup-document voor elke worker-chat. Drie ijzeren regels (heartbeat ≤60s, crosslog vóór elke werk-actie, stop bij blocked), stap-voor-stap startup-checklist, heartbeat-triggers + catch-up-vorm, communicatie-paden (binnen team via crosslog, Vince alleen via Chat A), anti-patronen, mentale checklist per actie. Gelinkt vanuit `docs/team-roles.md` en `docs/README.md`.
- `docs/les/` en `docs/toelichting/` mappen met elk een eigen `README.md` die doelgroep, schrijfregels en index uitlegt (B-003). Lesbouwer-output gaat strict in één van beide — nooit gemengd. `docs/les/README.md` voor kinderen (korte zinnen, veel beeld, één metafoor per onderwerp, begripscheck na elk concept, max ~15 min stilzittend blok). `docs/toelichting/README.md` voor docent (Vince, lerares, hergebruikers) met vaste lesnotes-structuur en project-brede keuzes als snel-referentie. `docs/README.md` linkt beide.
- `docs/toelichting/blokken-tool-keuze.md` — B-001 finaal: **DFRobot Mind+** gekozen op brede criteria (offline Windows, Arduino Nano-CH340-target, NL-labels, gratis, code-view, K-12-oriëntatie). mBlock 5 valt af op Grove-coverage + NL-consistentie; ArduinoBlocks valt af op offline-eis. Per-module-rijen voor TM1637/MY9221/Ultrasonic/OLED/LCD-RGB als **verificatie-niet-blocking** gemarkeerd — bevestigd tijdens kit-setup (B-008), met Arduino-C-blok wrapper-fallback als een dedicated blok ontbreekt.
- `docs/toelichting/componenten-lijst.md` — B-002 skeleton: 9-module-lijst met tabel + per-module-secties (Seeed model, Wiki, Interface, Werking, Inzet, Notes), bron-discipline-regel, fase-markering (basis-set 3x / gedifferentieerd 1x) per design-directive Vince. Specs voor 4 modules ingevuld op basis van researcher (Chat D) Wiki-lookups; resterende 5 modules TBD.

### Changed
- Onderdeel 3 (Arduino + Grove praktijk): drie kits zijn **niet volledig identiek** (directive Vince 2026-05-15). Eerste praktijkproject met identieke basis-set (alle drie groepen, lage drempel — bv. 3x LED Button); daarna gedifferentieerd — elk groepje een eigen sensor + eigen opdracht; afsluiting met presentatiemoment. Raakt B-006 (lesontwerp 3), B-008 (hardware-per-groep), en de componenten-lijst in B-002 (markeren per module: basis-set 3x vs gedifferentieerd 1x). Project-memory `project_uiltjes_les.md` bijgewerkt.

### Changed
- `docs/multi-chat-coordinator.md` "Heartbeats en monitoring" sectie herschreven: 30s timer-polling is **niet haalbaar** op het platform (`ScheduleWakeup` clampt op 60s minimum). Vervangen door event-driven `Monitor` op `crosslog.md` mtime, 3s poll-interval; bij elke wijziging wordt de coördinator binnen 3s gewekt. Sterker dan de oorspronkelijke 30s eis, en geen idle polling.

### Changed
- Timestamp-regel in `crosslog.md` (en project `CLAUDE.md`, niet committed) van bash `date '+%Y-%m-%d %H:%M'` naar PowerShell `Get-Date -Format "yyyy-MM-dd HH:mm"` zodat het project niet meer naar de Bash-tool trekt waar PowerShell de default is.

### Fixed
