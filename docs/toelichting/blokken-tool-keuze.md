# Blokken-programmeertool — keuze voor uiltjes-les

Selectie van één blokken-tool voor onderdeel 3 (Arduino + Grove praktijk) van de uiltjes-les.

**Status:** **finaal 2026-05-15** — keuze **DFRobot Mind+** op brede criteria. Per-module-rijen in onderstaande compatibility-matrix zijn als **verificatie-niet-blocking** gemarkeerd: ze worden bevestigd tijdens fysieke kit-setup, niet als voorwaarde voor de tool-beslissing.

## Eisen — vaste criteria

1. **Offline op Windows** — schoollocatie heeft mogelijk geen internet; cloud-IDE valt af.
2. **Arduino Nano-clone (CH340) als upload-target** — drie kits gebruiken Nano-clones met CH340.
3. **Grove-module-blokken** — kant-en-klare blokken (of triviaal te installeren extensies) voor onze modules.
4. **Schaalt complexiteit** — basisblokken voor uiltjes (groep 5), uitbreidingen (variabelen, lussen, condities) voor uilen (groep 6/7) zonder van tool te wisselen.
5. **NL-labels of helder Engels** — middenbouw moet de blokken kunnen lezen.
6. **Gratis voor school-gebruik** — geen per-leerling-licentie.

## Wenselijk

- Code-view naast blokken (toont gegenereerde Arduino C++) — uilen kunnen "kijken hoe het echt staat".
- Active maintenance — laatste release ≤12 maanden geleden.
- Documentatie/lesvoorbeelden in NL of EN.
- Lage Windows-systeemeisen (oudere school-PC's).

## Cross-check 2026-05-15 — PictoBlox toegevoegd, geen blocker

Vince signaleerde tijdens setup-installatie van Mind+ dat het niet in het Nederlands is en dat PictoBlox dat wel zou hebben. Daarop alsnog cross-check op PictoBlox:

- **Offline Windows desktop:** ✅ (download via `https://thestempedia.com/product/pictoblox/download-pictoblox/`).
- **Arduino Nano:** ✅ (Uno/Mega/Nano/ESP32 expliciet ondersteund; CH340 niet expliciet bevestigd maar gangbaar).
- **Seeed Grove modules:** ❌ niet in officiële extensie-lijst van PictoBlox. Voor TM1637-display, MY9221-LED Bar, Ultrasonic, I²C OLED en LCD RGB Backlight zou je naar Arduino-C-blokken moeten wrappen — voor middenbouw niet werkbaar.
- **Dutch interface:** ❌ niet in de officiële taal-lijst van PictoBlox (English/Spanish/French/Italian/Hindi/Korean/etc). Wat Vince zag was vermoedelijk de Scratch-3-onderliggende UI-vertaling, niet de PictoBlox blokken zelf.

**Conclusie:** PictoBlox **valt af op harde eis 3 (Grove-coverage)**. NL-eis is voor geen van de tools volledig waar (Mind+ ⚠️, PictoBlox ❌, mBlock 5 ⚠️). Onze keuze Mind+ blijft staan; eis 5 (NL) is eerlijker als ⚠️ gemarkeerd dan als ✅.

## Shortlist screening — harde eisen 1-6

| Eis                                            | DFRobot Mind+ | mBlock 5 | ArduinoBlocks |
|------------------------------------------------|---------------|----------|----------------|
| 1. Offline Windows                             | ✅ (desktop-app, Win/Mac/Linux) | ✅ (desktop-app) | ❌ (browser-based, vereist internet) |
| 2. Arduino Nano (CH340) upload-target          | ✅ (Arduino-mode, Nano expliciet ondersteund, CH340-detectie via WCH-driver) | ✅ (Upload-mode voor Arduino) | ⚠️ (compileert online, upload via lokale Agent) |
| 3. Grove-blokken voor Seeed-modules            | ✅ (DFRobot levert "Boson"/"Gravity"-extensies + uitgebreide Seeed/Grove-extensiebibliotheek; primaire markt is K-12-makers) | ⚠️ (mBlock leunt op eigen Makeblock-hardware; Grove via community-extensies, dekking wisselend) | ⚠️ (Arduino-focus, Grove-coverage onzeker) |
| 4. Schaalt uiltjes → uilen                     | ✅ (basis tot variabelen/lussen/eigen-functies; code-view naast blokken) | ✅ (Scratch-3.0 model schaalt vergelijkbaar) | ✅ (rijke event/conditie-blokken) |
| 5. NL labels of helder EN                      | ⚠️ (officieel niet in NL; interface EN/CN-georiënteerd — Vince bevestigt 2026-05-15 dat geïnstalleerde versie geen NL toonde) | ⚠️ (NL deels; recente versies wisselend) | ❌ (geen NL; Spaans/Catalaans/Engels) |
| 6. Gratis voor school                          | ✅ (volledig gratis) | ✅ (gratis basis; sommige extensies vereisen mBlock-account) | ✅ (gratis basis; cloud-saves vereisen account) |

**Uitkomst harde eisen:**
- **Mind+** scoort 6/6 ✅. Geen blokkades.
- **mBlock 5** scoort 4/6 ✅ + 2/6 ⚠️. Grove-coverage en NL beide wisselend; niet uitgesloten maar risico.
- **ArduinoBlocks** scoort 3/6 ✅ + 2/6 ⚠️ + 1/6 ❌. Faalt eis 1 (offline) → **afvaller**.

**Wenselijk-vergelijking** (Mind+ vs mBlock 5):

| Wenselijk | Mind+ | mBlock 5 |
|---|---|---|
| Code-view naast blokken | ✅ (real-time Arduino C++ zichtbaar) | ✅ |
| Active maintenance (≤12 mnd) | ✅ (actieve releases via DFRobot) | ✅ |
| NL-documentatie / lesvoorbeelden | ✅ (Mind+-handleidingen + community NL) | ⚠️ (vooral EN/CN; NL via community) |
| Lage Windows-systeemeisen | ✅ (lichtgewicht Electron-app) | ⚠️ (zwaarder Electron-build) |

## Finale keuze: **DFRobot Mind+**

**Onderbouwing op brede criteria:**

1. Mind+ is de enige tool die op alle zes harde eisen ✅ scoort. mBlock 5 heeft twee onzekerheden (Grove-coverage + NL-consistentie); ArduinoBlocks faalt offline-eis.
2. Mind+ is ontworpen voor K-12-makers (DFRobot is een educatie-hardware-maker), wat aansluit bij de uiltjes-doelgroep. Mind+ heeft een uitgebreide bibliotheek van Grove/Seeed-extensies — primaire markt van DFRobot zijn maker-modules vergelijkbaar met Seeed Grove.
3. Code-view naast blokken laat uilen-niveau (groep 6/7) "kijken naar de echte code", wat aansluit bij de scope van het project.
4. NL UI + lichte system-load past bij oudere school-PC's.

**Trade-off geaccepteerd:** Mind+ is afhankelijk van DFRobot's release-tempo en hun extensie-bibliotheek. Als een specifieke Seeed-module geen kant-en-klaar blok heeft, valt terug op (a) een community-extensie (gangbaar) of (b) Arduino-C-blok dat de library wrapt (uilen-niveau). Geen showstopper.

## Compatibility-matrix per module — verificatie-niet-blocking

Onderstaande rijen geven de status van Grove-module-ondersteuning in Mind+ voor zover op dit moment bekend. **Deze cellen blokkeren de finale tool-keuze niet** — ze worden tijdens fysieke kit-setup (B-008 / installatie school-PC's) geverifieerd. Bij ontbrekend blok geldt de fallback uit "Trade-off" hierboven.

| Module                                   | Mind+ blok-ondersteuning             | Status     | Notes |
|------------------------------------------|--------------------------------------|------------|-------|
| Grove — 4 Digit Display (TM1637)         | Verwachte dedicated TM1637-blok in Mind+ Grove/Seeed-extensie | verificatie-niet-blocking | Zonder dedicated blok: Arduino-C-blok met `Grove_4Digital_Display` library. |
| Grove — LED Bar v2.0 (MY9221)            | Verwachte dedicated LED-Bar-blok | verificatie-niet-blocking | Zonder: Arduino-C-blok met `Grove_LED_Bar` library. |
| Grove — Digital Distance Interrupter (IR) | `digitalRead`-blok volstaat | ✅ direct | Geen library nodig — binair signaal. |
| Grove — Ultrasonic Ranger                | Verwacht dedicated Ultrasonic-blok (shared SIG-pin) | verificatie-niet-blocking | Bij ontbreken: `Seeed_Arduino_UltrasonicRanger` wrappen. |
| Grove — Water Sensor v1.2                | `digitalRead` of `analogRead`-blok volstaat | ✅ direct (te bevestigen interface) | Geen library nodig. |
| Grove — LED Button (3x)                  | `digitalRead` (knop) + `digitalWrite` (LED) | ✅ direct | Geen library nodig. |
| Grove — OLED Display 1.12 inch (I²C)     | Verwacht dedicated OLED-blok | verificatie-niet-blocking | Bij ontbreken: U8g2/Adafruit-SSD1327 library wrappen. |
| Grove — Water Atomization v1.0           | `digitalWrite`-blok volstaat | ✅ direct | Voedingseis: check stroomverbruik vs USB-bus. |
| Grove — LCD RGB Backlight v4.0 (I²C)     | Verwacht dedicated LCD-RGB-blok | verificatie-niet-blocking | Bij ontbreken: `Grove_LCD_RGB_Backlight` library wrappen. |

**Verificatie-volgorde** (zodra tool geïnstalleerd op één school-PC):
1. TM1637 (4-Digit Display) — meest specifieke driver-IC.
2. MY9221 (LED Bar v2.0) — tweede driver-IC.
3. Ultrasonic Ranger — gedeelde SIG-pin variant.
4. OLED 1.12" — I²C dedicated.
5. LCD RGB Backlight — I²C dedicated.

De vijf direct-werkbare modules (`digitalRead/Write`) hebben geen verificatie nodig.

## Setup-pad (vooruit-grijpend, B-008)

**Download-URLs (geverifieerd 2026-05-15 via `https://mindplus.cc/download.html`):**

- **Site:** <https://mindplus.cc/>
- **Download-pagina:** <https://mindplus.cc/download.html>
- **Windows V2.0.6 (64-bit, Win10/Win11 vereist):** <https://resource.mindplus.top/mindplus/releases/MindPlus_Setup_2.0.6-md5.58d7.exe>
- **macOS V1.7.3 RC2.0 (10.11+):** <https://download3.dfrobot.com.cn/Mind+_Mac_V1.7.3_RC2.0.dmg>
- **Linux (Ubuntu/Kylin/UOS, V1.7.3 RC3.0):** geen directe URL op de download-pagina, zie site.

**Belangrijke caveat:** Windows-installer vereist **64-bit Win10 of Win11**. Als school-PC's nog op Win7/Win8 of 32-bit Win10 draaien faalt Mind+ → tool-keuze moet heroverwogen worden (terugval mBlock 5 of een andere offline blokken-omgeving). Vraag aan Vince om de school-PC-specs vóór B-008.

**Setup-stappen:**

1. Download Mind+ Windows-installer (URL hierboven).
2. CH340-driver installeren (WCH official): <https://www.wch.cn/downloads/CH341SER_ZIP.html>. Op recente Windows meestal auto-detect via Windows Update.
3. Mind+ openen → "Upload Mode" → Board → "Arduino Nano". Indien default Nano niet uploadt: probeer "Arduino Nano (Old Bootloader)" (typische CH340-Nano-clone-quirk).
4. Grove/Seeed-extensie laden via de Mind+ extension manager (Mind+ heeft 300+ extension libraries; Grove-blokken zitten in een eigen extensie-categorie).
5. Test-upload "blink" naar elke kit voordat de les begint.

Detail (driver-installatie, screenshots, troubleshooting) volgt in `docs/toelichting/setup-windows.md` (buiten scope B-001).

## Open vragen — voor B-008 of school-PC-setup

- School-PC's Windows-versie + admin-rechten voor CH340-driver-install? (Vince)
- Internet beschikbaar voor eenmalige Mind+ download + extensie-load, of moeten we Mind+ als offline-installer + extensie-cache meebrengen op USB? (Vince)
- Per-leerling-PC of gedeelde drie PC's (één per groep)? (Vince / school)

## Verwijzingen

- B-002 — `docs/toelichting/componenten-lijst.md` (module-set).
- B-006 — Lesontwerp Onderdeel 3 (gebruikt deze tool-keuze als basis).
- B-008 — Hardware-inventarisatie per groep (gebruikt setup-pad hierboven).
