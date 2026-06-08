# Grove 4-Digit Display — interface en aansturing

**Aangevraagd door:** Chat C (techneut) — input voor `docs/toelichting/componenten-lijst.md` (B-002) en blokken-tool screening (B-001)
**Datum:** 2026-05-15
**Diepte:** medium

## Vraag

Wat is de interface, voltage, driver-chip, library en eventuele quirks van de Grove 4-Digit Display, met focus op wat relevant is voor blokken-tool keuze (B-001) en lesgebruik?

## Korte conclusie

Twee-pins digitale module (geen I²C), 3,3–5,5 V, aangedreven door **TM1637**. Vereist twee Arduino-libraries (`Grove_4Digital_Display` + `TimerOne`). Voor blokken-tools betekent dit: tool moet ofwel een 4-Digit-display-blok hebben dat de TM1637 aanstuurt, ofwel custom-blokken/Arduino-C-blokken toestaan om de library te wrappen. Standaard plug-and-play valt op de meeste blokken-tools niet te verwachten zonder extension.

## Bevindingen

| Eigenschap | Waarde |
|---|---|
| **Interface** | 2× digital (DIO + CLK). **Niet I²C.** |
| **Pin-bedrading (voorbeeld Seeeduino)** | 5 V (rood), GND (zwart), D3 = DIO (wit), D2 = CLK (geel). DIO en CLK mogen op elke digitale pin. |
| **Voltage** | 3,3–5,5 V DC (typisch 5,0 V) |
| **Driver IC** | TM1637 (reduceert aansturing naar 2 pinnen) |
| **Stroomafname** | 0,2–80 mA, afhankelijk van helderheid |
| **Helderheid** | 8 instelbare niveaus |
| **Library (Arduino)** | `Grove_4Digital_Display` — <https://github.com/Seeed-Studio/Grove_4Digital_Display/archive/master.zip> |
| **Extra dependency** | TimerOne library (vereist) |
| **Voorbeeldcode (blokken / Codecraft)** | <https://files.seeedstudio.com/wiki/Grove_4_Digit_Display/resource/4-Digit%20Display.zip> |
| **Platforms** | Arduino, Raspberry Pi (met bijbehorende libraries) |

Verbatim uit de Wiki:

> "DIO and CLK to any digital pin. It is not I2C protocol."
>
> "TM1637 to scale down the number of controlling pins to 2"

## Bronnen

- **Primair:** Seeed Studio Wiki — *Grove 4-Digit Display*. <https://wiki.seeedstudio.com/Grove-4-Digit_Display/>
- **Primair (library):** Seeed-Studio GitHub repo `Grove_4Digital_Display`. <https://github.com/Seeed-Studio/Grove_4Digital_Display>
- **Primair (Codecraft / blokken):** Seeed bestandsserver, 4-Digit Display blocks ZIP. <https://files.seeedstudio.com/wiki/Grove_4_Digit_Display/resource/4-Digit%20Display.zip>

## Aandachtspunten / interpretatie

- **Blokken-tool dependency**: zonder een specifiek 4-Digit Display-blok in de tool wordt dit een struikelblok voor leerlingen — TM1637-protocol is niet triviaal in losse digital-write blokken te schrijven. Voor B-001 dus een **harde compatibility-test**.
- **TimerOne-dependency** beperkt parallel gebruik van timers op Arduino Nano: andere bibliotheken die Timer1 claimen (sommige servo- of PWM-bibliotheken) kunnen botsen. Niet acuut bij deze les, wel iets om in `componenten-lijst.md` als note te zetten.
- **Pin-keuze vrij** binnen digitale pinnen → past op elke Grove digitale poort van de Base Shield. Geen pin-conflict met andere digital-pin Grove modules zolang DIO/CLK niet dubbel gebruikt worden.
- **Codecraft** is Seeed's eigen blokken-omgeving — als die nog op de shortlist komt, is de drempel laag (eigen blok bestaat). Niet expliciet in de huidige Vince-shortlist (Mind+, mBlock 5, ArduinoBlocks).
- 80 mA piek bij maximale helderheid is in lijn met USB-bus; geen apart voedingsadvies nodig voor één module, maar bij meerdere displays + LED Bar gelijk op één Nano de totale 5 V-load goed in de gaten houden.

## Open vragen

- Geeft DFRobot Mind+ / mBlock 5 / ArduinoBlocks een ingebouwd 4-Digit Display-blok (TM1637) of niet? — door techneut (C) tijdens B-001 te toetsen; eventueel research-vervolg-vraag aan mij.
- Is een specifieke versie-marker (v1/v2) leesbaar op het fysieke moduletje bij Vince? De Wiki vermeldt geen actieve versionering voor deze module; niet kritisch.
