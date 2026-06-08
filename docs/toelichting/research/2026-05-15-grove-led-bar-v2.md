# Grove LED Bar v2.0 — interface en aansturing

**Aangevraagd door:** Chat C (techneut) — input voor `docs/toelichting/componenten-lijst.md` (B-002) en blokken-tool screening (B-001)
**Datum:** 2026-05-15
**Diepte:** medium

## Vraag

Wat is de interface, voltage, driver-chip, library en eventuele quirks van de Grove LED Bar v2.0, met focus op wat relevant is voor blokken-tool keuze (B-001) en lesgebruik?

## Korte conclusie

Twee-pins digitale module (geen I²C), 3,3–5,5 V, aangedreven door **MY9221** controller-IC die tien LED-segmenten individueel aanstuurt via twee data-pinnen (DCKI + DI, vergelijkbaar met SPI-achtige bit-bang). Vereist de officiële `Grove_LED_Bar`-library. Voor blokken-tools is dit (zoals bij de 4-Digit Display) afhankelijk van of er een specifiek LED Bar-blok bestaat — MY9221 is niet via losse digitale schrijfblokken praktisch aan te sturen door middenbouwers.

## Bevindingen

| Eigenschap | Waarde |
|---|---|
| **Interface** | 2× digital (DCKI/clock + DI/data). **Niet I²C.** |
| **Pin-bedrading (voorbeeld Base Shield poort D8)** | D8 = DI (geel), D9 = DCKI (wit), 5 V, GND |
| **Voltage** | 3,3 / 5 V (Wiki: "Flexible power option, supports 3–5.5 DC") |
| **Driver IC** | MY9221 (10-kanaals constant-current LED driver) |
| **LED-aantal en kleuren** | 10 segmenten: 1× rood, 1× geel, 1× lichtgroen, 7× groen |
| **Helderheidsniveaus** | 0–10 per segment, individueel aanstuurbaar |
| **Oriëntatie** | Configureerbaar (rood-naar-groen of groen-naar-rood) |
| **Library (Arduino)** | `Grove_LED_Bar` — <https://github.com/Seeed-Studio/Grove_LED_Bar> |
| **Library (Suli-variant)** | `LED_Bar_Suli` — <https://github.com/Seeed-Studio/LED_Bar_Suli> |
| **Voorbeeldcode** | Arduino IDE → File → Examples → Grove LED Bar → **Level** |

Verbatim uit de Wiki:

> "Grove – LED Bar is comprised of a 10 segment LED gauge bar and an MY9221 LED controlling chip."
>
> "Input Voltage: 3.3V/5V"
>
> "Connect Grove-LED Bar to port **D8** of Grove-Base Shield."

## Wat is anders in v2.0?

> "Grove – LED Bar V2: Improved the power supply" (release oktober 2015; v1 was juni 2014).

Geen verandering in interface of library — v2 is API-compatibel met v1.

## Bronnen

- **Primair:** Seeed Studio Wiki — *Grove LED Bar*. <https://wiki.seeedstudio.com/Grove-LED_Bar/>
- **Primair (library):** Seeed-Studio GitHub repo `Grove_LED_Bar`. <https://github.com/Seeed-Studio/Grove_LED_Bar>
- **Primair (alternatief):** Seeed-Studio GitHub repo `LED_Bar_Suli`. <https://github.com/Seeed-Studio/LED_Bar_Suli>

## Aandachtspunten / interpretatie

- **Blokken-tool dependency**: net als de 4-Digit Display is dit een module met een dedicated IC (MY9221) waarvoor de tool een eigen blok moet aanbieden. Zonder dedicated LED Bar-blok wordt het aansturen via losse digital-writes feitelijk onmogelijk voor middenbouw — protocol is bit-bang met timing-eisen.
- **Visueel didactisch sterk**: 10-kleurige bar geeft direct intuïtieve feedback ("hoe vol is m'n emmer" / "afstand-meter") en past goed bij de wateranalogie van onderdeel 1 of bij een ultrasonic-distance-koppeling in onderdeel 3. Lesbouwer (B) waarschijnlijk geïnteresseerd in deze didactische haak.
- **Pin-gebruik**: claimt twee opeenvolgende digitale pinnen (D8+D9 op Base Shield default). Bij groepswerk met drie identieke kits is dat geen issue; wel mee-rekenen als er ook een 4-Digit Display in dezelfde kit zit (totaal: 4 digitale pinnen plus eventuele andere digitale Grove modules).
- **Stroomafname**: niet expliciet in de Wiki vermeld voor v2.0. MY9221 is constant-current, dus de totale draw schaalt met aantal actieve LEDs × ingestelde helderheid; veilig binnen USB-bus voor één module.

## Open vragen

- Hebben DFRobot Mind+, mBlock 5 en ArduinoBlocks een specifiek "Grove LED Bar"-blok? — door techneut (C) tijdens B-001 te toetsen.
- Bij Vince fysiek aanwezig: v1 of v2? Voor de les niet kritisch (zelfde API), wel relevant voor de `componenten-lijst.md`-versie-veld.
