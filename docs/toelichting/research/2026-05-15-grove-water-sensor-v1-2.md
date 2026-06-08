# Grove Water Sensor v1.2 — interface en aansturing

**Aangevraagd door:** Chat C (techneut) — input voor `docs/toelichting/componenten-lijst.md` (B-002) en blokken-tool screening (B-001)
**Datum:** 2026-05-15
**Diepte:** medium

## Vraag

Wat is de interface, voltage, meet-principe, library en eventuele quirks van de Grove Water Sensor v1.2 — relevant voor blokken-tool keuze en didactische inzet?

## Korte conclusie

Eenvoudige resistieve water-detector — twee blootliggende geleidersporen die kortgesloten worden zodra een waterdruppel ze overbrugt. Werkt zowel **digitaal** (HIGH droog / LOW nat) als **analoog** (waarde stijgt met "natheid"). 5 V, 1 MΩ pull-up. **Geen library nodig — `digitalRead()` of `analogRead()` volstaat.** Drempel voor blokken-tool dus laag (elke tool met digital/analog read werkt). Aandachtspunt: traces corroderen over tijd bij langdurig contact met water.

## Bevindingen

| Eigenschap | Waarde |
|---|---|
| **Interface** | 1× digital **of** 1× analog (zelfde SIG-pin, keuze afhankelijk van Grove-poort) |
| **Voltage** | 4,75–5,25 V (typisch 5,0 V) |
| **Meet-principe** | Resistief — interne 1 MΩ pull-up; sensor-spoor wordt door water naar GND-spoor kortgesloten |
| **Output (digitaal)** | HIGH = droog, LOW = water gedetecteerd |
| **Output (analoog)** | Schaalwaarde — voorbeeld Python-code gebruikt drempel ">800" voor "water aanwezig" |
| **Pin (Base Shield voorbeeld)** | D2 (digital) of A0 (analog op Raspberry Pi-voorbeeld) |
| **Library** | Geen dedicated library — directe `digitalRead()` / `analogRead()` |
| **GitHub voorbeeld-repo** | <https://github.com/Seeed-Studio/Grove_Water_Sensor> |

Verbatim uit de Wiki:

> "a weak pull-up resistor of 1 MΩ. The resistor will pull the sensor trace value high until a drop of water shorts the sensor trace to the grounded trace."
>
> "When there is water on the bare conducting wires, the value is LOW. Otherwise, it will be HIGH."

## Bronnen

- **Primair:** Seeed Studio Wiki — *Grove Water Sensor*. <https://wiki.seeedstudio.com/Grove-Water_Sensor/>
- **Primair (voorbeeld-code):** Seeed-Studio GitHub repo `Grove_Water_Sensor`. <https://github.com/Seeed-Studio/Grove_Water_Sensor>

## Aandachtspunten / interpretatie

- **Blokken-tool screening:** triviaal — elke tool met digital read of analog read werkt. Geen dedicated blok nodig. Lage drempel voor B-001.
- **Didactisch sterk voor uiltjes:** binaire output past bij conditie-leerdoel ("als water → alarm"). Combinatie met Water Atomization v1.0 (= verstuiver) maakt een natuurlijke uiltjes-opdracht ("regen-machine die stopt zodra het pannetje vol is"). B's voorlopige indeling (#31) zet Water Sensor terecht bij uiltjes.
- **Corrosie van traces**: bij gebruik in klas kort en droog houden na demo — voor B-009 (veiligheid en omgang) goed om te noemen. Niet dramatisch maar verkort levensduur als modules langdurig in water blijven liggen.
- **Niet-water vloeistoffen**: resistief principe vereist geleidende vloeistof. Pure (gedestilleerd) water is slecht geleidend; kraanwater werkt prima. Voor de les is dit niet beperkend.
- **Geen veiligheids-waarschuwing in Wiki**, maar combinatie water + 5 V elektronica vereist altijd droge connectoren — vermeld in lesinstructie.

## Open vragen

- Versie-markering v1.2 op het fysieke moduletje bij Vince — Wiki maakt geen onderscheid tussen versies; specs zelfde.
- Welke groep krijgt deze module? B's voorlopige indeling (#31): uiltjes — ik onderschrijf dat (binaire output, intuïtief concept).
