# Toelichting

Achtergrond, leerdoelen, hardware-specs, en docent-instructies. Niet voor de kinderen — wel voor Vince, de lerares, en toekomstige hergebruikers van het lesmateriaal.

## Voor wie

- **Vince** — bouwt de les uit, begeleidt op de dag zelf.
- **De lerares** — staat ervoor, moet vragen kunnen pareren, koppelt terug aan ouders.
- **Toekomstig hergebruik** — iemand die hetzelfde lesplan over een paar jaar weer wil draaien moet hieruit de keuzes en valkuilen kunnen reconstrueren.

## Schrijfregels

Mag dieper en technischer dan `docs/les/`. Maar:

- **Geen jargon zonder uitleg.** Vince leest dit zelf, de lerares idem. Ga niet uit van een Arduino- of didactiek-achtergrond.
- **Beslis-rationale altijd erbij.** Schrijf niet alleen "we kiezen Mind+" maar **waarom** (welke alternatieven, welke afweging). Toekomstige hergebruikers moeten dezelfde beslissing kunnen maken of beargumenteerd anders kiezen.
- **Tijdsinschattingen reëel.** Aangeven per onderdeel hoeveel klastijd verwacht; flag of het in één sessie past of moet splitsen.
- **Valkuilen expliciet.** Wat ging in pilot/eerdere lessen verkeerd? Wat moet de lerares specifiek in de gaten houden?
- **Bronnen citeren** waar je een didactisch principe of hardware-feit uit een externe bron haalt. Minimaal de URL.

## Twee soorten bestanden

### Lesnotes — bij elke les uit `docs/les/`

Naamgeving spiegelt de les: `01-elektronica-notes.md` hoort bij `docs/les/01-elektronica.md`. Vaste secties:

```
# Lesnotes <onderwerp>

**Leerdoelen (docent-niveau):** <hier de kennis-/vaardigheids-/houdingsdoelen, niet kindertaal>
**Tijdsverdeling:** <opbouw met minuten per blok>
**Materiaal:** <wat moet klaarliggen, ook voor de groep-met-juf>
**Vooraf-check:** <wat moet de lerares al weten / oefenen voor ze de les draait>

## Didactische opbouw
<wat doet welk stuk les pedagogisch, wat is de volgorde-rationale>

## Valkuilen
<concreet wat fout kan gaan + hoe de lerares dat opvangt>

## Bij vragen van kinderen
<voorbereide antwoorden op te verwachten verdiepingsvragen — vooral van Uilen>

## Bronnen
<gebruikte didactiek-bronnen, eventuele onderzoeksverwijzingen uit research/>
```

### Project-brede toelichting — staat op zichzelf

Hardware-specs, tool-keuzes, planning, veiligheid. Eén bestand per onderwerp, vrije vorm — maar wel met een **Concrete output**-regel boven aan zodat een lezer in één blik ziet wat het document oplevert.

## Index

_Vul aan zodra documenten opgeleverd zijn._

- `componenten-lijst.md` — Seeed Grove modules in de set + Wiki-specs. **Status:** in-progress (B-002, eigenaar techneut).
- `blokken-tool-keuze.md` — Eén blokken-tool gekozen, met onderbouwing. **Status:** in-progress (B-001, eigenaar techneut).
- `hardware-per-groep.md` — Bill-of-materials per kit (basis-set + gedifferentieerd deel). **Status:** nog te maken (B-008). _Niet drie identieke kits — zie hieronder._
- `lesplanning.md` — Aantal sessies, klastijd per onderdeel. **Status:** nog te maken (B-007).
- `veiligheid.md` — Half-A4 docent-checklist (ESD, kabels, polariteit, plug-veiligheid Grove). **Status:** nog te maken (B-009).
- `01-elektronica-notes.md` — Lesnotes onderdeel 1. **Status:** nog te maken (B-004).
- `02-programmeren-unplugged-notes.md` — Lesnotes onderdeel 2. **Status:** nog te maken (B-005).
- `03-arduino-grove-notes.md` — Lesnotes onderdeel 3. **Status:** nog te maken (B-006).
- `research/` — Researcher-output (D). Per onderzoeksvraag één bestand `YYYY-MM-DD-<slug>.md` met vaste researcher-secties (Vraag / Korte conclusie / Bevindingen / Bronnen / Aandachtspunten / Open vragen).

## Project-brede keuzes (snel-referentie)

- **Drie kits, NIET volledig identiek.** Eerste praktijkproject in onderdeel 3 met **basis-set** die in alle drie kits zit (lage drempel, iedereen leert basis); daarna **gedifferentieerd**: elk groepje een eigen sensor + eigen opdracht. Sluit af met presentatiemoment. Componenten-lijst en hardware-per-groep markeren expliciet welke modules basis-set zijn en welke gedifferentieerd.
- **Grove-only voorkeur.** Plug-veiligheid voor leerlingen — geen losse jumpers / breadboard / schroefterminals. Custom hardware (motordriver e.d.) alleen na overleg met Vince.
- **Wateranalogie consistent door onderdeel 1.** Niet halverwege overstappen op elektronen-model.
- **Twee niveaus per les:** Uiltjes (groep 3-5, peil 5) als hoofdtekst; Uilen (groep 6-7) in aparte verdiepings-secties.
