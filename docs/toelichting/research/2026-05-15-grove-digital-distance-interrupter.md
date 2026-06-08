# Grove Digital Distance Interrupter (GP2Y0D805Z0F) — interface en aansturing

**Aangevraagd door:** Chat C (techneut) — input voor `docs/toelichting/componenten-lijst.md` (B-002) en blokken-tool screening (B-001)
**Datum:** 2026-05-15
**Diepte:** medium

## Vraag

Wat is de interface, voltage, IC, library en eventuele quirks van de Grove Digital Distance Interrupter (Vince's "Digital Distance Meter (IR)") — relevant voor blokken-tool keuze en didactische inzet?

## Korte conclusie

Eenvoudige binaire IR-nabijheidssensor (object aanwezig binnen 0,5–5 cm = LOW, anders HIGH). Eén digitale pin, 3,3 / 5 V, gebaseerd op de Sharp GP2Y0D805Z0F. **Geen library nodig — `digitalRead()` volstaat.** Voor blokken-tools is dit het makkelijkste type module: ieder blokken-omgeving die "digital read" als blok heeft kan dit aansturen. Didactisch sterk voor de eerste praktijkopdracht (basis-set thema, hoewel hier de LED Button al de basis-set is).

## Bevindingen

| Eigenschap | Waarde |
|---|---|
| **Interface** | 1× digital (SIG-pin), binaire output |
| **Voltage** | 3,3 V of 5 V |
| **Detection range** | 0,5–5 cm |
| **Sensor / IC** | Sharp GP2Y0D805Z0F (PD + IRED + signal processing geïntegreerd) |
| **Output gedrag** | HIGH (1) = niets binnen bereik · LOW (0) = object binnen 0,5–5 cm + onboard-LED gaat aan |
| **Meetmethode** | Triangulatie (Sharp's eigen IR-triangulatie-techniek) |
| **Library** | Geen dedicated library nodig — `digitalRead()` op de SIG-pin volstaat |
| **Pin-keuze (Base Shield voorbeeld)** | D2 |
| **Beïnvloeding door reflectie/temperatuur** | Wiki noemt dit als sterk punt: minimaal beïnvloed door materiaal-reflectiviteit, omgevingstemperatuur, en operating duration. |

Verbatim uit de Wiki:

> "Normally the output of this sensor is 1(High), when the object enters the measurement range of the sensor, it will be triggered and output a 0(LOW)."
>
> Sensor "combines an integrated combination of PD (photo diode), IRED (infrared emitting diode) and signal processing circuit."

## Bronnen

- **Primair:** Seeed Studio Wiki — *Grove - Digital Distance Interrupter 0.5 to 5cm (GP2Y0D805Z0F)*. <https://wiki.seeedstudio.com/Grove-Digital_Distance_Interrupter_0.5_to_5cm-GP2Y0D805Z0F/>

## Aandachtspunten / interpretatie

- **Voor blokken-tool screening:** dit is een no-op — elke tool met een "digital read"-blok kan dit. Verlaagt de "kan blokken-tool dit"-eisen voor B-001 *niet* (al snel ingevuld).
- **Didactisch:** binaire output is conceptueel zeer toegankelijk voor middenbouw. Past goed bij conditie-leerdoel ("als afstand klein, dan iets doen"). LED gaat ook nog onboard aan — visuele feedback zonder code.
- **Range zeer kort (max 5 cm)**: bij gedifferentieerde projecten goed te combineren met bv. LED Bar als "afstand-indicator". Niet geschikt voor "iemand komt de kamer binnen"-scenario (daar is Ultrasonic Ranger voor; zie volgend R-bestand).
- **Geen dead-zone of response-time spec in Wiki**: voor de les niet kritisch (continu polling + binaire output is robuust); voor latere uitbreiding misschien wel.

## Open vragen

- Versie-markering op fysieke module bij Vince? Niet kritisch.
- Welke groep (uiltjes vs uilen) krijgt deze module? — voor lesbouwer (B) in B-006. Voorstel B in #31: "simpel-binair (LED Button, Water Sensor) voor uiltjes; abstracter (Digital/Ultrasonic Distance, OLED, LCD) voor uilen" — Digital Distance staat dus richting **uilen** in B's voorlopige indeling, maar feitelijk is binaire output simpeler dan veel uiltjes-modules; B kan dit heroverwegen.
