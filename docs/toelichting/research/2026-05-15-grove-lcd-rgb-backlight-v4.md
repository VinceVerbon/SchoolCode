# Grove LCD RGB Backlight v4.0 — interface en aansturing

**Aangevraagd door:** Chat C (techneut) — input voor `docs/toelichting/componenten-lijst.md` (B-002) en blokken-tool screening (B-001)
**Datum:** 2026-05-15
**Diepte:** medium

## Vraag

Wat is de interface, voltage, library en eventuele quirks van de Grove LCD RGB Backlight v4.0 — relevant voor blokken-tool keuze en didactische inzet?

## Korte conclusie

16×2 character-LCD met RGB-aanstuurbare achtergrond, **I²C** met **twee aparte adressen** (LCD: **0x3E**, RGB-driver PCA9633: **0x62**). **5 V** in v4.0 (v5.0 voegt 3,3 V toe — Vince heeft v4.0, dus 5 V only). Library: `Grove_LCD_RGB_Backlight` (Seeed). Voor blokken-tools is een dedicated LCD RGB-blok nodig; Mind+ heeft dit. Didactisch sterk: tekst + kleur biedt veel expressie.

## Bevindingen

| Eigenschap | Waarde |
|---|---|
| **Interface** | I²C |
| **I²C-adressen** | 0x3E (LCD-controller JHD1313) · 0x62 (RGB-driver PCA9633 in v4.0; v5.0 wisselt naar 0x30 + SGM31323) |
| **Voltage** | 5 V (v4.0) — v5.0 voegt 3,3 V compat toe |
| **Display** | 16×2 karakters |
| **CGROM** | 10 880 bit (ingebouwd lettertype) |
| **CGRAM** | 64 × 8 bit (custom characters mogelijk) |
| **Stroomafname** | < 60 mA |
| **Controller-IC's** | JHD1313 (LCD) · PCA9633 (RGB) |
| **Library** | `Grove_LCD_RGB_Backlight` — <https://github.com/Seeed-Studio/Grove_LCD_RGB_Backlight> |
| **Voorbeeld-sketches** | HelloWorld.ino + 11 anderen (Autoscroll, Blink, Cursor, etc.) |
| **Bijzonderheid** | User-defined characters via CGRAM |

Verbatim uit de Wiki:

> "Operating Current: <60mA"
>
> "RGB I2C Address changed from 0x62 to 0x30" (verandering in v5.0; v4.0 gebruikt 0x62)
>
> "RGB driver chip is updated from PCA9632 to SGM31323" (eveneens v5.0; v4.0 = PCA9633)

Wat is anders in v4.0 (vs eerdere v3): "Optimize PCB layout" (release september 2016).

## Bronnen

- **Primair:** Seeed Studio Wiki — *Grove LCD RGB Backlight*. <https://wiki.seeedstudio.com/Grove-LCD_RGB_Backlight/>
- **Primair (library):** Seeed-Studio GitHub — `Grove_LCD_RGB_Backlight`. <https://github.com/Seeed-Studio/Grove_LCD_RGB_Backlight>

## Aandachtspunten / interpretatie

- **Twee I²C-adressen**: maakt deze module zwaarder voor de bus dan een gewone module. Geen conflict met OLED 1.12" (0x3C) — beide kunnen tegelijk op één I²C-bus. C kan dit in `componenten-lijst.md` als noot opnemen voor wie meerdere I²C modules in één opdracht combineert.
- **v4.0 = 5 V only**: Nano draait op 5 V dus dit is geen issue. Wel in `componenten-lijst.md` markeren — als iemand later naar 3,3 V wil schakelen is v5.0 nodig.
- **Blokken-tool dependency**: dedicated "Grove LCD RGB"-blok nodig (PCA9633 + JHD1313 directe aansturing is niet middenbouw-haalbaar). Mind+ heeft dit zeker; mBlock 5 onzeker; ArduinoBlocks onbekend.
- **Didactisch heel sterk**: tekst-output + kleur is expressief en sociaal — "schrijf je naam met kleur erbij" is een instap-opdracht voor uiltjes-niveau, "toon Live-data van Ultrasonic Ranger met kleur-afhankelijke achtergrond" voor uilen. B's #31 voorlopige indeling zet LCD RGB richting uilen (abstracter); didactisch zou ik dit eventueel naar **uiltjes** kunnen trekken voor de basis-tekst-opdracht — laat ik aan B over in B-006.
- **Geen veiligheids-issues** specifiek genoemd. Wel: I²C-pull-ups op Base Shield zijn standaard; combinatie van veel I²C modules kan bus-laden.

## Open vragen

- Hebben Mind+ / mBlock 5 / ArduinoBlocks een dedicated blok voor Grove LCD RGB v4.0 (PCA9633 versie), niet alleen v5.0? — voor B-001 te toetsen.
- Wil B deze module (didactisch breder dan ik dacht) bij uiltjes of bij uilen plaatsen? — vraag voor B in B-006.
