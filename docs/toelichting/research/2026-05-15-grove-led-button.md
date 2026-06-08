# Grove LED Button — interface en aansturing

**Aangevraagd door:** Chat C (techneut) — input voor `docs/toelichting/componenten-lijst.md` (B-002) en blokken-tool screening (B-001)
**Datum:** 2026-05-15
**Diepte:** medium

## Vraag

Wat is de interface, voltage, library en eventuele quirks van de Grove LED Button — relevant voor blokken-tool keuze en didactische inzet (basis-set, 3x identieke kits voor eerste praktijkopdracht per B's #31).

## Korte conclusie

Eenvoudige drukknop met geïntegreerde LED in één behuizing. **Twee digitale pinnen** in de Grove-kabel — SIG1 voor LED-aansturing, SIG2 voor knop-lezing. 3,3 / 5 V. **Geen library nodig — `digitalRead()` voor knop, `digitalWrite()` of `analogWrite()` (PWM) voor LED.** Beschikbaar in geel, blauw, rood (Vince heeft drie stuks → één per groep, basis-set per design-directive #31). Perfect didactisch starter-component: leerlingen zien direct verband tussen input (drukken) en output (LED).

## Bevindingen

| Eigenschap | Waarde |
|---|---|
| **Interface** | Grove digital — **2× digital pin** in de kabel |
| **Pin-rol** | SIG1 (geel) = LED-output · SIG2 (wit) = knop-input |
| **Voltage** | 3,3 V / 5 V (beide ondersteund) |
| **Library** | Geen dedicated library — directe `digitalRead()` / `digitalWrite()` / `analogWrite()` |
| **Knop-leesgedrag** | `digitalRead(SIG2)` → LOW bij ingedrukt, HIGH in rust (interne pull-up actief) |
| **LED-aansturing** | `digitalWrite()` voor aan/uit · `analogWrite()` voor PWM (fade/breathing) |
| **Kleurvarianten** | Geel, blauw, rood |
| **Debounce** | Niet in hardware; voorbeeld-code gebruikt **50 ms software-debounce** |
| **Voorbeeld-modi** | Toggle (drukken wisselt LED-status) en Follow (LED brandt tijdens drukken) |

Verbatim uit de Wiki:

> "Working voltage 3.3V/5V"
>
> "With a pull-up resistance, the default value of SIG2 is high"
>
> Voorbeeldcode-modi: "Toggle mode" en "Follow mode"; LED ondersteunt "fade on/fade off effect" via `analogWrite()`.

## Bronnen

- **Primair:** Seeed Studio Wiki — *Grove LED Button*. <https://wiki.seeedstudio.com/Grove-LED_Button/>

## Aandachtspunten / interpretatie

- **Blokken-tool screening:** triviaal — elke tool met digital read + digital write (+ optioneel PWM voor fade-effect) werkt. Geen dedicated blok nodig. Lage drempel voor B-001.
- **Didactisch ideale eerste opdracht:** input + output in één component, direct visueel terugzicht. Past perfect bij Vince's design-directive (#31) om met **3× LED Button** te starten als basis-set voor de eerste praktijkopdracht. Voorstel-richting: "druk om LED te wisselen" (toggle) introduceert variabel-staat-concept; "druk + houd om LED te dimmen" (PWM-fade) introduceert continu-waarde-concept.
- **Twee Grove pinnen per module**: bij gelijktijdig gebruik van LED Button + andere digital-pin module per Nano: pin-budget van Base Shield niet overschrijden. 3 kits × 1 LED Button = 6 digital pin-slots in totaal verdeeld over de Nano's; geen issue.
- **Drie kleurvarianten** (geel/blauw/rood) zijn een didactisch geschenk: groepen kunnen met **gekleurde** knoppen werken zonder dat het functioneel verschil maakt — sympathieke identiteit zonder differentiatie-risico.
- **Software-debounce vereist**: bij blokken-tool zonder ingebouwde debounce-handling moet de lerares / juf weten dat snelle dubbel-klik-trigger normaal is. Voor B-009 toelichting niet kritisch.

## Open vragen

- Hebben Mind+ / mBlock 5 / ArduinoBlocks een directe `delay()` of debounce-helper-blok voor middenbouw-gebruik? — door techneut (C) tijdens B-001 te toetsen.
- Bij Vince welke drie kleuren? Voor de les niet kritisch (volgens Wiki alle drie kleuren = zelfde functionaliteit).
