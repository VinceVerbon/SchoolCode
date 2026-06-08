# Grove Ultrasonic Ranger — interface en aansturing

**Aangevraagd door:** Chat C (techneut) — input voor `docs/toelichting/componenten-lijst.md` (B-002) en blokken-tool screening (B-001)
**Datum:** 2026-05-15
**Diepte:** medium

## Vraag

Wat is de interface, voltage, library en eventuele quirks van de Grove Ultrasonic Ranger — relevant voor blokken-tool keuze en didactische inzet?

## Korte conclusie

Echte afstandsensor 2–350 cm, 40 kHz keramische transducer, één digitale pin (SIG fungeert als zowel trigger als echo). 3,2–5,2 V, eigen library `Seeed_Arduino_UltrasonicRanger`. Tool-eisen: blokken-omgeving moet ofwel een **Ultrasonic-blok** hebben, ofwel laag-niveau pulse-timing (microseconde-pulse + `pulseIn()`) ondersteunen — laatste is voor middenbouw geen optie. Dedicated blok dus vereist.

## Bevindingen

| Eigenschap | Waarde |
|---|---|
| **Interface** | 1× digital (SIG-pin — trigger én echo gedeeld) |
| **Voltage** | 3,2–5,2 V (v2.0 expliciet 3,3 V-systeem-compatibel) |
| **Bereik** | 2–350 cm, resolutie 1 cm |
| **Sensor** | Keramische ultrasoon-transducer NU40C16T/R-1, 40 kHz |
| **Meetmethode** | Trigger-pulse (>10 µs) HIGH, dan SIG-pin op INPUT zetten, echo-pulse-breedte meten met `pulseIn()`. Formule: `Distance = echo_high_time × geluidssnelheid (340 m/s) / 2`. |
| **Library (Arduino)** | `Seeed_Arduino_UltrasonicRanger` — ZIP via Seeed GitHub |
| **Voorbeeldcode** | `Example_Measure_distance_and_led_display.zip` en `Example_Measure_and_display_the_distance.zip` (Seeed Resources sectie) |
| **Bundelhoek** | 15° |
| **Minimaal meetoppervlak** | "≥ 0,5 m²" en glad — anders onbetrouwbaar |
| **Niet hot-pluggen** | Wiki waarschuwt expliciet — sensor kan beschadigen |

Verbatim uit de Wiki:

> "Grove_Ultrasonic_Ranger's trig and echo signal share 1 SIG pin"
>
> "The pulse width of the echo signal is proportional to the measured distance. Here is the formula: Distance = echo signal high time * Sound speed (340M/S)/2."
>
> "Do not hot plug Grove-Ultrasonic-Ranger, otherwise it will damage the sensor"
>
> "measured area must be no less than 0.5 square meters and smooth"

## Bronnen

- **Primair:** Seeed Studio Wiki — *Grove Ultrasonic Ranger*. <https://wiki.seeedstudio.com/Grove-Ultrasonic_Ranger/>
- **Primair (library):** Seeed-Studio GitHub — `Seeed_Arduino_UltrasonicRanger`. <https://github.com/Seeed-Studio/Seeed_Arduino_UltrasonicRanger>

## Aandachtspunten / interpretatie

- **Blokken-tool dependency:** identiek aan 4-Digit Display / LED Bar — dedicated blok is praktisch vereist. `pulseIn()` met microseconde-timing is niet geschikt voor middenbouw losse blokken. Voor B-001 dus een **harde compatibility-test** (Mind+ heeft dit zeker, mBlock 5 waarschijnlijk; ArduinoBlocks moet getoetst).
- **Didactisch heel sterk:** continue afstand-meting opent talloze project-mogelijkheden ("hoe ver is mijn hand?", "is iemand in de buurt?", combinatie met LED Bar als afstand-meter). Past goed bij gedifferentieerde uilen-opdracht.
- **Hot-plug-waarschuwing:** belangrijke veiligheids-note voor B-009 (veiligheid en omgang materiaal) — leerlingen niet aan/afkoppelen onder stroom. Vince's "Grove-only voor plug-veiligheid" geldt; maar deze specifieke module is gevoeliger dan andere Grove modules.
- **Oppervlakte-eis** (0,5 m², glad): handpalm of klein voorwerp werkt niet betrouwbaar dichtbij; muur/deur/bord wel. Bij lesopdracht expliciet meegeven dat ze meten op een vlak.
- **Bundelhoek 15°**: rondom-detectie is niet mogelijk — leerlingen moeten richten.

## Open vragen

- Versie-markering op fysieke module bij Vince (v1.0 / v2.0)? v2.0 heeft 3,3 V-compatibility expliciet; voor de les niet kritisch want Nano draait op 5 V.
- Hebben Mind+ / mBlock 5 / ArduinoBlocks een dedicated Ultrasonic-blok dat ook werkt met **gedeelde SIG-pin** (sommige libraries verwachten aparte trig+echo pinnen)? — voor B-001 te toetsen.
