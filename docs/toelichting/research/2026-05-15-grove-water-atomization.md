# Grove Water Atomization v1.0 — interface en aansturing

**Aangevraagd door:** Chat C (techneut) — input voor `docs/toelichting/componenten-lijst.md` (B-002) en blokken-tool screening (B-001)
**Datum:** 2026-05-15
**Diepte:** medium

## Vraag

Wat is de interface, voltage, aansturing en eventuele quirks/risico's van de Grove Water Atomization (mist-maker / verstuiver) — relevant voor blokken-tool keuze, didactische inzet, **en B-009 veiligheid**?

## Korte conclusie

Ultrasone water-verstuiver, **5 V**, simpele HIGH/LOW-aansturing op één digitale pin (geen library). 105 kHz transducer, max 2 W. **Belangrijke veiligheidsnotes:** (1) drier-board piek-output kan 65 V zijn — pinnen op de transducer-interface niet aanraken tijdens werking. (2) Inductor L2 wordt warm. (3) Transducer-onderkant moet in water, bovenkant droog (tissue-aanpak). (4) Mag niet droog draaien. **Hoge prioriteit voor B-009 (veiligheid).** Triviaal voor B-001 matrix (digital write).

## Bevindingen

| Eigenschap | Waarde |
|---|---|
| **Interface** | 1× digital (HIGH=aan / LOW=uit) |
| **Voltage** | 5,0 V DC |
| **Maximaal vermogen** | 2 W |
| **Werkfrequentie** | 105 ± 5 kHz (ultrasoon) |
| **Aansturing-voorbeeld** | `digitalWrite(A5, HIGH); delay(10000); digitalWrite(A5, LOW);` |
| **Library** | Geen — directe `digitalWrite()` |
| **Mechanische opzet** | Transducer-bottomside (holle kant) in water; topside boven water; **tissue-techniek**: stukje tissue in een afgeknipt papieren bekertje met water om vocht naar de transducer te trekken terwijl top droog blijft |

Verbatim uit de Wiki:

> "Operating Voltage: 5.0V(DC)"
>
> "Operating frequency: 105±5kHz"
>
> "**Do not touch transducer interface pins directly because peak output voltage of Drier board can be 65V**"
>
> "The inductor L2...will be heated. So do not touch it directly"
>
> "place some tissue into a trimmed paper cup filled with water"

## Bronnen

- **Primair:** Seeed Studio Wiki — *Grove Water Atomization*. <https://wiki.seeedstudio.com/Grove-Water_Atomization/>

## Aandachtspunten / interpretatie

- **B-009 veiligheids-kandidaten** (hoogste prioriteit van alle modules tot nu toe):
  - **65 V piek** op transducer-interface — leerlingen moeten niet aan de bedrading komen tijdens werking.
  - **L2 inductor wordt warm** — niet aanraken tijdens / kort na gebruik.
  - **Niet droog draaien** — transducer kan beschadigen.
  - **Combinatie water + 5 V elektronica** — connectoren droog houden, geen morsen.
- **Didactisch sterk**: zichtbaar effect (visuele mist) is een wow-trigger. Past in een uilen-opdracht ("regen-machine die afhankelijk van Water Sensor v1.2 aan/uit gaat"). B's #31 voorlopige indeling zet dit niet expliciet; ik stel voor: **uilen-niveau** vanwege veiligheid (geen losse-pin-aanraking-risico bij middenbouw uiltjes-niveau).
- **Blokken-tool screening**: triviaal — digital write blok werkt. Lage drempel voor B-001.
- **Praktisch in de klas**: tissue-techniek vereist papieren bekertjes + tissues per kit; **bekertje knoeien** is een reële mogelijkheid in een groep van 8-jarigen. Combineren met "alles binnen een dienblad/bak" als plat oppervlak in B-009.
- **Geen library + simpele aansturing** is een voordeel didactisch (geen abstracte concepten te onderwijzen), maar het 65 V-risico maakt dit een **module-die-altijd-juf-supervisie-nodig-heeft**.

## Open vragen

- Heeft Vince een **afsluitbare waterbak / dienblad-opstelling**, of moeten we per kit een papieren bekertje + tissue improviseren? — voor B-008 (hardware-per-groep) en B-009.
- Wat is een veilige **max-aan-tijd** voor één continue cyclus zonder L2 of transducer-oververhitting? Wiki noemt 10 s in voorbeeldcode; geen expliciete max. **Open vraag voor langere blootstelling** — als techneut (C) onzekerheid heeft kan ik die door-onderzoeken naar app-note of forum.
- **B's voorlopige indeling (#31) versus mijn voorstel**: B zegt niet expliciet uiltjes of uilen voor deze module; ik stel **uilen** voor met juf-supervisie. B kan dit beslissen in B-006.
