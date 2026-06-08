# Componentenlijst — Seeed Grove modules uiltjes-les

Single source voor de hardware-set per kit. Drie kits zijn **niet volledig identiek** (directive Vince 2026-05-15): er is een **basis-set** die in alle drie kits zit (gedeeld instap-project) plus een **gedifferentieerd deel** waarbij elke kit één eigen sensor + bijbehorende opdracht krijgt.

Per module:
- **Seeed model** — officiële SKU / model-naam zoals op de Seeed Wiki.
- **Wiki** — link naar Seeed Studio Wiki-pagina (primaire bron).
- **Interface** — Grove-aansluittype: Digital, Analog, I²C, of UART.
- **Driver / library** — driver-IC en bijbehorende Arduino-library (bepalend voor blokken-tool compatibility, zie B-001).
- **Werking kort** — wat doet het, in één regel.
- **Fase** — `basis-set 3x` (in elke kit) of `gedifferentieerd 1x` (toegewezen aan één groep).
- **Inzet** — uiltjes (groep 5), uilen (groep 6/7), beide. Voorlopige indeling door lesbouwer; definitief bij B-006.
- **Notes** — bijzonderheden voor de techneut (driver-conflicten, voedingseisen, library-keuze).

**Bron-discipline:** spec-velden worden ingevuld vanuit Seeed Wiki of Seeed-vendor-docs. Geen reseller-pagina's, geen forum-claims zonder primaire bron. Gat → research-verzoek aan Chat D.

**Status:** 2026-05-15 — 4/9 modules met volledige spec (4-Digit Display, LED Bar v2.0, Digital Distance Interrupter, Ultrasonic Ranger via researcher Chat D). 5/9 modules TBD (Water Sensor, LED Button, OLED 1.12", Water Atomization, LCD RGB) — wacht op volgende research-batch van D.

## Tabel — quick overview

| # | Module | Interface | Driver / library | Fase | Inzet (voorlopig) | Spec |
|---|---|---|---|---|---|---|
| 1 | Grove — 4-Digit Display | 2× Digital (DIO + CLK) | TM1637 / `Grove_4Digital_Display` + `TimerOne` | gedifferentieerd 1x | uilen (numerieke uitlezing) | ✅ |
| 2 | Grove — Digital Distance Interrupter (IR) | 1× Digital (binair) | geen library — `digitalRead` | gedifferentieerd 1x | uiltjes (simpel-binair) | ✅ |
| 3 | Grove — Ultrasonic Ranger | 1× Digital (gedeelde SIG-pin) | `Seeed_Arduino_UltrasonicRanger` | gedifferentieerd 1x | uilen (afstand in cm) | ✅ |
| 4 | Grove — Water Sensor v1.2 | TBD (waarschijnlijk 1× Digital / Analog) | TBD | gedifferentieerd 1x | uiltjes (simpel-binair) | ⏳ |
| 5 | Grove — LED Bar v2.0 | 2× Digital (DI + DCKI) | MY9221 / `Grove_LED_Bar` | gedifferentieerd 1x | uilen (volume/niveau-indicatie) | ✅ |
| 6 | Grove — LED Button (3x: geel / rood / blauw) | 2× Digital (knop + LED) | geen library | **basis-set 3x** | beide (gedeeld instap-project) | ⏳ |
| 7 | Grove — OLED Display 1.12 inch | I²C | TBD | gedifferentieerd 1x | uilen (display) | ⏳ |
| 8 | Grove — Water Atomization v1.0 | 1× Digital | geen library | **TBD — Vince-beslissing** ⚠️ | (zie sectie 8 hieronder) | ⏳ |
| 9 | Grove — LCD RGB Backlight v4.0 | I²C | TBD | gedifferentieerd 1x | uilen (display + kleurfeedback) | ⏳ |

**Legenda fase:** *basis-set 3x* — module zit in alle drie de kits (gedeeld instap-project). *gedifferentieerd 1x* — module zit slechts in één van de drie kits (groep krijgt eigen opdracht). Toewijzing per kit volgt in B-006 (lesbouwer) en B-008 (techneut).

**Aanvullend principe (Vince, 2026-05-15):** er zijn meer Grove-modules in voorraad. Vóór een nieuw project/oefening wordt voorgesteld: check-in met Vince welke specifiek beschikbaar zijn. Custom hardware (motordriver e.d.) alleen na expliciete check-in.

---

## Per module

### 1. Grove — 4-Digit Display

- **Seeed model:** Grove 4-Digit Display (TM1637)
- **Wiki:** <https://wiki.seeedstudio.com/Grove-4-Digit_Display/>
- **Interface:** 2× Digital (DIO + CLK). **Niet I²C.** Pins vrij kiesbaar.
- **Voltage:** 3,3–5,5 V (typisch 5 V).
- **Driver / library:** TM1637 → `Grove_4Digital_Display` + `TimerOne` (beide vereist).
- **Werking kort:** vier 7-segment cijfers, 8 helderheidsniveaus; numerieke uitlezing (tellers, scores, simpele klokken).
- **Stroom:** 0,2–80 mA, afhankelijk van helderheid.
- **Fase:** gedifferentieerd 1x.
- **Inzet (voorlopig):** uilen — abstracter (cijfers + variabelen).
- **Notes:**
  - Blokken-tool moet TM1637-blok hebben (dedicated). Mind+ Grove/Seeed-extensie verwacht ondersteuning te leveren; **verificatie-niet-blocking** voor B-001, te bevestigen bij kit-setup.
  - `TimerOne`-dependency claimt Timer1 op Nano — botst met sommige servo/PWM-libs. Niet acuut bij deze les; mee-nemen als anderen Timer1 gebruiken.
- **Bron (research):** `docs/toelichting/research/2026-05-15-grove-4-digit-display.md`.

### 2. Grove — Digital Distance Interrupter (IR)

- **Seeed model:** GP2Y0D805Z0F (0,5–5 cm) of GP2Y0D810Z0F (2–10 cm) — Vince bevestigt welke versie fysiek aanwezig.
- **Wiki:** <https://wiki.seeedstudio.com/Grove-Digital_Distance_Interrupter_0.5_to_5cm-GP2Y0D805Z0F/>
- **Interface:** 1× Digital (binair: HIGH = niets, LOW = object in bereik).
- **Voltage:** 3,3 / 5 V.
- **Driver / library:** **geen** — `digitalRead()` volstaat.
- **Werking kort:** IR-sensor die "wel/niet object binnen X cm" detecteert; binair signaal.
- **Fase:** gedifferentieerd 1x.
- **Inzet (voorlopig):** uiltjes — simpel-binair (drempel-sensor; lampje aan als hand in buurt).
- **Notes:**
  - Lage drempel voor blokken-tool: elke tool met "digital read"-blok werkt.
  - Discrete output (geen analoge afstand) — voor "echte afstand in cm" gebruik Ultrasonic Ranger.
- **Bron (research):** `docs/toelichting/research/2026-05-15-grove-digital-distance-interrupter.md`.

### 3. Grove — Ultrasonic Ranger

- **Seeed model:** Grove Ultrasonic Ranger
- **Wiki:** <https://wiki.seeedstudio.com/Grove-Ultrasonic_Ranger/>
- **Interface:** 1× Digital met **gedeelde SIG-pin** (trig + echo op dezelfde pin). 40 kHz.
- **Voltage:** 3,3 / 5 V.
- **Driver / library:** `Seeed_Arduino_UltrasonicRanger`.
- **Werking kort:** ultrasoon afstand-meting, 2–350 cm, levert afstand in cm.
- **Fase:** gedifferentieerd 1x.
- **Inzet (voorlopig):** uilen — abstracter (numerieke afstand → variabele → conditie).
- **Notes:**
  - Blokken-tool moet Ultrasonic-blok hebben met gedeelde SIG-pin variant. `pulseIn()` met microseconde-timing is niet middenbouw-haalbaar via losse blokken. **Verificatie-niet-blocking** voor B-001; bij ontbreken Arduino-C-blok met library wrappen.
  - **Niet hot-pluggen** (Wiki-waarschuwing) — input voor B-009 veiligheid.
- **Bron (research):** `docs/toelichting/research/2026-05-15-grove-ultrasonic-ranger.md`.

### 4. Grove — Water Sensor v1.2

- **Seeed model:** TBD
- **Wiki:** TBD
- **Interface:** TBD (waarschijnlijk 1× Digital met geleidingsstrips; mogelijk ook Analog via dezelfde pin).
- **Voltage:** TBD.
- **Driver / library:** waarschijnlijk geen (`digitalRead`/`analogRead`).
- **Werking kort:** detecteert aanwezigheid water op de geleidingsstrips.
- **Fase:** gedifferentieerd 1x.
- **Inzet (voorlopig):** uiltjes — simpel-binair.
- **Notes:** TBD — wacht op researcher D.

### 5. Grove — LED Bar v2.0

- **Seeed model:** Grove LED Bar v2.0
- **Wiki:** <https://wiki.seeedstudio.com/Grove-LED_Bar/>
- **Interface:** 2× Digital (DI + DCKI). **Niet I²C.**
- **Voltage:** 3,3 / 5 V.
- **Driver / library:** MY9221 (10-kanaals constant-current LED driver) → `Grove_LED_Bar`.
- **Werking kort:** 10-segment LED-balk (1× rood, 1× geel, 1× lichtgroen, 7× groen); helderheid 0–10 per segment, oriëntatie configureerbaar.
- **Fase:** gedifferentieerd 1x.
- **Inzet (voorlopig):** uilen — volume/niveau-indicatie (bv. gekoppeld aan ultrasonic afstand).
- **Notes:**
  - Blokken-tool moet LED-Bar-blok hebben (MY9221-protocol is bit-bang met timing-eisen). Mind+ Grove-extensie verwacht ondersteuning. **Verificatie-niet-blocking** voor B-001.
  - Visueel didactisch sterk — gradient van vol → leeg; sluit aan op wateranalogie van onderdeel 1.
  - Default Base Shield-poort D8 (D8 = DI, D9 = DCKI). Twee opeenvolgende digitale pinnen geclaimd.
  - v1 vs v2 API-compatible — geen impact op blokken-tool.
- **Bron (research):** `docs/toelichting/research/2026-05-15-grove-led-bar-v2.md`.

### 6. Grove — LED Button (3 stuks: geel / rood / blauw)

- **Seeed model:** TBD
- **Wiki:** TBD
- **Interface:** 2× Digital (één pin voor druktoets, één voor LED).
- **Voltage:** TBD.
- **Driver / library:** geen — `digitalRead` (knop) + `digitalWrite` (LED).
- **Werking kort:** drukknop met ingebouwde LED. Drie kleuren voor visueel onderscheid bij multi-keuze.
- **Fase:** **basis-set 3x** — in alle drie kits voor gedeeld instap-project.
- **Inzet (voorlopig):** beide groepen — instap-project (knop indrukken → LED aan; uitbreiding: tellen, sequentie).
- **Notes:** lage drempel voor blokken-tool; werkt direct via standaard digital-blokken. Wacht op researcher D voor exacte SKU + Wiki-link.

### 7. Grove — OLED Display 1.12 inch

- **Seeed model:** TBD
- **Wiki:** TBD
- **Interface:** I²C.
- **Voltage:** TBD (typisch 3,3 / 5 V).
- **Driver / library:** TBD (waarschijnlijk SSD1327-gebaseerd; U8g2 of Adafruit-SSD1327).
- **Werking kort:** monochroom OLED, 128×128 of 96×96 — Wiki bevestigt resolutie.
- **Fase:** gedifferentieerd 1x.
- **Inzet (voorlopig):** uilen — display met tekst/grafische output.
- **Notes:**
  - Blokken-tool moet OLED-blok hebben (dedicated). **Verificatie-niet-blocking** voor B-001.
  - I²C → maximaal één per kit zonder adres-conflict tenzij Wiki anders aangeeft.

### 8. Grove — Water Atomization v1.0 ⚠️ DIDACTISCH ZORGPUNT

- **Seeed model:** Grove Water Atomization v1.0
- **Wiki:** Seeed Studio Wiki — Grove Water Atomization (zie research-bestand voor exacte URL).
- **Interface:** 1× Digital (aan/uit).
- **Voltage:** 5 V, 105 kHz ultrasoon-resonantie op transducer.
- **Driver / library:** geen — `digitalWrite`.
- **Werking kort:** ultrasone vernevelaar; verdampt water in fijne mist.
- **Fase:** **TBD — wacht op Vince-beslissing** (signaal van lesbouwer Chat B #46).
- **Inzet:** zie veiligheids-issues hieronder; lesbouwer raadt zelfstandig leerlingen-gebruik af.
- **Veiligheids-issues** (researcher D #43, lesbouwer B #46):
  - **65 V piek op transducer-interface** — niet aanraakbaar voor kinderen.
  - **L2-inductor wordt warm** — brandrisico bij langdurig gebruik.
  - **Niet droog draaien** — vereist actief watermanagement; kinderen vergeten dit.
- **Lesbouwer-voorstel aan Vince (B #46):**
  - **(A)** Weglaten uit kit-set — schoonste; mistmaker is leuk maar didactisch doel wordt al door andere modules gedekt.
  - **(B)** Demo-only door Vince/juf — kinderen zien het werken, bedienen zelf niet.
  - **(C)** Uitsluitend uilen + constant juf-toezicht — afgeraden (meer risico dan winst).
  - Lesbouwer-voorkeur: A of B.
- **Notes:**
  - Beslissing impacteert B-002 (deze tabel), B-006 (geen leerling-project óf demo-script), B-008 (kit-inhoud), B-009 (veiligheid).
  - Lage drempel voor blokken-tool — niet de bottleneck; de bottleneck is leerling-veiligheid.
- **Bron (research):** `docs/toelichting/research/2026-05-15-grove-water-atomization.md`.

### 9. Grove — LCD RGB Backlight v4.0

- **Seeed model:** TBD
- **Wiki:** TBD
- **Interface:** I²C.
- **Voltage:** TBD (typisch 5 V).
- **Driver / library:** TBD (`Grove_LCD_RGB_Backlight`).
- **Werking kort:** 16×2 karakter-LCD met RGB-backlight (programmeerbare kleur).
- **Fase:** gedifferentieerd 1x.
- **Inzet (voorlopig):** uilen — display met tekst en kleur-feedback (kleurcode = status).
- **Notes:**
  - Blokken-tool moet LCD-RGB-blok hebben. **Verificatie-niet-blocking** voor B-001.

---

## Open vragen voor Vince

- Welke versie Grove — Digital Distance Interrupter (0,5–5 cm of 2–10 cm)?
- Welke kleur-toewijzing voor de drie LED Buttons (geel/rood/blauw) qua inzet — visueel onderscheid voor multi-keuze-opdracht?
- Voor Water Atomization: stroomverbruik vs. USB-voeding via breakout. Externe voeding nodig?

## Open vragen voor Chat B (lesbouwer)

- Voorlopige uiltjes/uilen-toewijzing per module (in de tabel) — klopt het? Definitieve verdeling volgt in B-006.
- Verdeling van de zes "gedifferentieerd 1x"-modules over de drie kits (welke groep krijgt wat?) — bepaalt mijn B-008 hardware-per-groep.

## Verwijzingen

- B-001 — blokken-programmeertool keuze (**done**, DFRobot Mind+).
- B-006 — Lesontwerp Onderdeel 3 (depends on deze lijst + B-001).
- B-008 — Hardware-inventarisatie per groep (depends on deze lijst + B-006).
- Research-bestanden: `docs/toelichting/research/2026-05-15-grove-*.md`.
