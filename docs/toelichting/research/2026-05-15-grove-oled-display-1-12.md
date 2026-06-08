# Grove OLED Display 1.12 inch — interface en aansturing

**Aangevraagd door:** Chat C (techneut) — input voor `docs/toelichting/componenten-lijst.md` (B-002) en blokken-tool screening (B-001)
**Datum:** 2026-05-15
**Diepte:** medium

## Vraag

Wat is de interface, voltage, controller, library en eventuele quirks van de Grove OLED Display 1.12 inch — relevant voor blokken-tool keuze en didactische inzet?

## Korte conclusie

I²C-display met 16 grijstinten, default adres **0x3C**. 3,3 / 5 V. Twee hardware-versies in omloop: v1.0 (96×96, SSD1327Z) en v2.1 (128×128, SH1107G) — versie-afhankelijke library-aanroep. Aanbevolen library: **U8g2** (algemeen, populair, ondersteunt beide IC's). Voor blokken-tools is een dedicated OLED-blok nodig dat U8g2 wrapt — Mind+ heeft dit typisch, mBlock 5 wisselend, ArduinoBlocks onzeker. Belangrijke vraag voor C: welke versie heeft Vince fysiek?

## Bevindingen

| Eigenschap | Waarde |
|---|---|
| **Interface** | I²C (4-wire: SCL, SDA, VCC, GND) |
| **I²C-adres** | 0x3C (default) |
| **Voltage** | 3,3 V / 5 V |
| **Versie v1.0** | 96×96 pixels, driver **SSD1327Z** |
| **Versie v2.1** | 128×128 pixels, driver **SH1107G** |
| **Grijstinten** | 16 niveaus |
| **Display-module** | LY120-96096 |
| **Library (aanbevolen)** | U8g2 — algemene OLED-library, ondersteunt beide drivers |
| **Library-bron** | <https://github.com/olikraus/u8g2> |
| **Installatie** | Arduino IDE Library Manager, zoek "u8g2" |
| **Constructor-voorbeeld (v2.1)** | `U8G2_SH1107_SEEED_128X128_1_SW_I2C u8g2(U8G2_R0, SCL, SDA, U8X8_PIN_NONE)` |
| **Extra features** | Normal/Inverse display, continue horizontale scrolling |
| **Werkingstemperatuur** | −40 → +70 °C |
| **Backlight** | Geen — OLED genereert eigen licht |

Verbatim uit de Wiki:

> "16 Gray shades"
>
> "Supports both Normal and Inverse Color Display"
>
> "Supports Continuous Horizontal Scrolling"

## Bronnen

- **Primair:** Seeed Studio Wiki — *Grove OLED Display 1.12 inch*. <https://wiki.seeedstudio.com/Grove-OLED_Display_1.12inch/>
- **Primair (library):** olikraus / U8g2 GitHub repo. <https://github.com/olikraus/u8g2>

## Aandachtspunten / interpretatie

- **Versie-afhankelijkheid**: v1.0 en v2.1 hebben **verschillende driver-IC's** (SSD1327 vs SH1107). Library-aanroep verschilt. Voor B-002 / `componenten-lijst.md` is dit kritisch — C moet weten welke versie Vince heeft. Open vraag voor Vince: zit er v1.0 of v2.1 sticker / silkscreen op?
- **Blokken-tool dependency**: dedicated OLED-blok vereist (U8g2 directe aanroep is niet middenbouw-haalbaar). Mind+ heeft hoogstwaarschijnlijk een Grove OLED blok; mBlock 5 wisselend (afhankelijk van extension); ArduinoBlocks onzeker.
- **I²C-bus delen** met LCD RGB v4.0: LCD gebruikt 0x3E en 0x62, OLED gebruikt 0x3C — **geen adres-conflict**, kunnen tegelijk op één I²C-bus. Wel pin-budget Base Shield in de gaten houden (één I²C-poort wordt meestal gedeeld door alle I²C modules).
- **Didactisch goed voor uilen**: visuele output met grijstinten + scrolling = ruimer expressief dan LED Bar. Geschikt voor "toon de afstand" of "toon de temperatuur" projecten. B's voorlopige indeling (#31) zet OLED bij uilen, terecht.
- **Geen veiligheids-issues** specifiek genoemd in Wiki.

## Open vragen

- **Welke versie (v1.0 of v2.1) heeft Vince?** — open vraag voor Vince, kritisch voor matrix-rij in B-001 en module-spec in `componenten-lijst.md`.
- Hebben Mind+ / mBlock 5 / ArduinoBlocks een blok dat **beide drivers** (SSD1327 + SH1107) ondersteunt of moet er per versie gewisseld worden? — voor B-001 te toetsen.
