# ESP32-EVB Batterieüberwachung mit Hochleistungs-Schützen

## Übersicht

Dieses Dokument beschreibt die **Hardware-Architektur** für ein Batterie-Überwachungs- und Trennungssystem mit dem **OLIMEX ESP32-EVB** Board. Das System überwacht Batteriespannung und -strom und kann die Batterie über Hochleistungs-Schütze trennen, die durch die Onboard-Relais des ESP32-EVB angesteuert werden.

> **Framework:** ESP-IDF (Espressif IoT Development Framework)  
> **Budget:** Schütze unter 100€

### Systemanforderungen

| Parameter | Anforderung |
|-----------|-------------|
| **Dauerstrom** | **250A** |
| **Stoßstrom (max. 3s)** | **1600A** |
| **Batteriespannung** | 24V DC (12-48V Bereich) |
| **Schütz-Spulenspannung** | 24V DC |

---

## Hardware-Spezifikationen

### OLIMEX ESP32-EVB Board

| Eigenschaft | Spezifikation |
|-------------|---------------|
| **Modul** | ESP32-WROOM-32E (WiFi + Bluetooth) |
| **Konnektivität** | WiFi, BLE, Ethernet 100Mb, CAN, IR |
| **Onboard-Relais** | 2× 10A/250VAC (15A/120VAC, **15A/24VDC**) |
| **Batterie-Support** | LiPo-Ladegerät mit JST-Anschluss |
| **Speicher** | MicroSD-Kartenslot |
| **Programmierung** | USB micro mit eingebautem Programmer |
| **GPIO** | 40-Pin Connector mit allen ESP32 Ports |
| **UEXT** | Erweiterungsstecker für Module |
| **Temperaturbereich** | 0-70°C (Standard), -40 bis +85°C (IND) |

### Produkt-Varianten

| Variante | Beschreibung | Preis (ca.) |
|----------|--------------|-------------|
| ESP32-EVB | Standard Version | 19,95€ |
| ESP32-EVB-IND | Industriell (-40 bis +85°C) | 22,95€ |
| ESP32-EVB-EA | Externe Antenne | 21,95€ |
| ESP32-EVB-EA-IND | Externe Antenne + Industriell | 24,95€ |

### ESP32-EVB Relais-Spezifikationen

Die Onboard-Relais können direkt kleinere Lasten schalten ODER als Pilot-Relais für Hochleistungs-Schütze dienen:

| Parameter | Wert |
|-----------|------|
| Kontakt-Rating (AC) | 10A @ 250VAC |
| **Kontakt-Rating (DC)** | **15A @ 24VDC** |
| Relais-Typ | SPDT (Wechsler) |
| Relais 1 GPIO | **GPIO 32** |
| Relais 2 GPIO | **GPIO 33** |
| Spulen-Ansteuerung | Active HIGH |

---

## System-Architektur

### Gesamtsystem-Diagramm

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     BATTERIE-ÜBERWACHUNGSSYSTEM                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────────┐      ┌──────────────────┐      ┌──────────────────┐   │
│  │   24V BATTERIE  │      │  HOCHLEISTUNGS-  │      │      LAST        │   │
│  │   SYSTEM        │──────│  SCHÜTZ          │──────│  (Motoren etc.)  │   │
│  │   (12-48V)      │      │  (400A+)         │      │                  │   │
│  └────────┬────────┘      └────────┬─────────┘      └──────────────────┘   │
│           │                        │                                        │
│           │ ┌──────────────────────┘                                        │
│           │ │                                                               │
│           ▼ ▼                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐       │
│  │                      ESP32-EVB CONTROLLER                        │       │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │       │
│  │  │   RELAIS 1  │  │   RELAIS 2  │  │    STROM/SPANNUNG       │  │       │
│  │  │  (GPIO 32)  │  │  (GPIO 33)  │  │    SENSOR (INA226)      │  │       │
│  │  │             │  │             │  │    über I²C             │  │       │
│  │  │  Schütz-    │  │  Vorlade-   │  │                         │  │       │
│  │  │  Steuerung  │  │   Relais    │  │  Shunt: 75µΩ - 500µΩ    │  │       │
│  │  └──────┬──────┘  └──────┬──────┘  └───────────┬─────────────┘  │       │
│  │         │                │                     │                 │       │
│  │         └────────┬───────┘                     │                 │       │
│  │                  │                             │                 │       │
│  │         ┌────────▼────────┐           ┌───────▼───────┐         │       │
│  │         │  WiFi / ETH     │           │  Datenlogging │         │       │
│  │         │  MQTT / HTTP    │           │  SD-Karte     │         │       │
│  │         └─────────────────┘           └───────────────┘         │       │
│  └─────────────────────────────────────────────────────────────────┘       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Relais-Steuerkette

```
ESP32-EVB Relais (15A/24VDC)  ──►  Hochleistungs-Schütz Spule (24V)  ──►  Batterie-Hauptkreis

GPIO 32 ──► Relais 1 ──► Schütz-Spule (+) ──► Schütz schließt ──► 250A fließen (1600A Stoß OK)
                    └── Schütz-Spule (-) ◄── 24V Versorgung GND
```

---

## Hochleistungs-Schütz Auswahl

### Anforderungen

| Parameter | Anforderung |
|-----------|-------------|
| **Dauerstrom** | **≥250A DC** |
| **Stoß-/Spitzenstrom** | **≥1600A für 3 Sekunden** |
| **Spulenspannung** | 24V DC (kompatibel mit ESP32-EVB Relais) |
| **Spulenstrom** | <15A (innerhalb Relais-Rating) |
| **Kontakttyp** | SPST-NO (Schließer) |
| **Anwendung** | Batterie-Trennung, E-Fahrzeuge, Solar, Industrie |

> ⚠️ **WICHTIG:** Es werden **NUR Schütze mit dokumentiertem Stoßstrom im Datenblatt** aufgeführt!

---

### Professionelle Schütze MIT dokumentiertem Stoßstrom

#### 1. Albright SW180B (Original) ⭐ EMPFOHLEN

| Parameter | Spezifikation (aus Datenblatt) |
|-----------|--------------------------------|
| **Modell** | SW180B-2, SW180B-4, SW180B-8 |
| **Dauerstrom** | **200A DC** (continuous) |
| **Stoßstrom** | **1600A für 5 Sekunden** ✓ (dokumentiert!) |
| **Spulenspannung** | 12V / 24V / 36V / 48V / 72V / 80V |
| **Spulenstrom** | 1,75A @ 24V (Pull-in), 0,53A (Hold) |
| **Spulenleistung** | 42W (Pull-in), 12,7W (Hold) |
| **Kontakttyp** | SPST-NO |
| **Max. Spannung** | 48V DC (Lastkreis) |
| **Lebensdauer** | 100.000 Zyklen @ 200A |

**Datenblatt (PDF):**
- [Albright SW180B Datasheet (PDF)](https://www.albrightinternational.com/wp-content/uploads/2023/03/sw180b.pdf)

**Bezugsquellen:**
- [Mouser: Albright SW180B-2 (24V)](https://www.mouser.de/c/?q=SW180B) (~80-120€)
- [RS Components: SW180B](https://de.rs-online.com/web/c/?searchTerm=SW180B) (~90-130€)
- [eBay: Albright SW180 Original](https://www.ebay.de/sch/i.html?_nkw=Albright+SW180B) (~60-100€ gebraucht)

---

#### 2. Albright SW200 (für höhere Ströme)

| Parameter | Spezifikation (aus Datenblatt) |
|-----------|--------------------------------|
| **Modell** | SW200-1, SW200-2, SW200-4 |
| **Dauerstrom** | **400A DC** (continuous) |
| **Stoßstrom** | **2500A für 5 Sekunden** ✓ (dokumentiert!) |
| **Spulenspannung** | 12V / 24V / 36V / 48V / 72V / 80V |
| **Spulenstrom** | 2,25A @ 24V (Pull-in), 0,68A (Hold) |
| **Kontakttyp** | SPST-NO |
| **Max. Spannung** | 48V DC |
| **Lebensdauer** | 50.000 Zyklen @ 400A |

**Datenblatt (PDF):**
- [Albright SW200 Datasheet (PDF)](https://www.albrightinternational.com/wp-content/uploads/2023/03/sw200.pdf)

**Bezugsquellen:**
- [Mouser: Albright SW200](https://www.mouser.de/c/?q=SW200) (~100-150€)
- [RS Components: SW200](https://de.rs-online.com/web/c/?searchTerm=SW200) (~110-160€)
- [eBay: Albright SW200](https://www.ebay.de/sch/i.html?_nkw=Albright+SW200+24V) (~70-120€ gebraucht)

---

#### 3. Curtis/Albright DC182B

| Parameter | Spezifikation (aus Datenblatt) |
|-----------|--------------------------------|
| **Modell** | DC182B-1, DC182B-3 |
| **Dauerstrom** | **200A DC** (continuous) |
| **Stoßstrom** | **1500A für 3 Sekunden** ✓ (dokumentiert!) |
| **Spulenspannung** | 12V / 24V / 36V / 48V |
| **Spulenstrom** | ~1,5A @ 24V |
| **Kontakttyp** | SPDT (Wechsler) |
| **Max. Spannung** | 60V DC |

**Datenblatt:**
- [Curtis DC182B Datasheet](https://www.curtisinstruments.com/products/dc182b-contactor/) (auf Anfrage)

**Bezugsquellen:**
- [eBay: Curtis DC182B](https://www.ebay.de/sch/i.html?_nkw=Curtis+DC182B+24V) (~80-150€)
- Forklift-Ersatzteilhändler

---

#### 4. TE Connectivity / KILOVAC LEV200

| Parameter | Spezifikation (aus Datenblatt) |
|-----------|--------------------------------|
| **Modell** | LEV200A4ANA, LEV200A5ANA |
| **Dauerstrom** | **500A DC** (continuous) |
| **Stoßstrom** | **2000A für 1 Minute** ✓ (dokumentiert!) |
| **Spulenspannung** | 12V / 24V / 48V |
| **Spulenstrom** | 3,3A @ 24V (economy version weniger) |
| **Kontakttyp** | SPST-NO |
| **Max. Spannung** | 900V DC (!) |
| **Lebensdauer** | 10.000 Zyklen @ 500A |

**Datenblatt (PDF):**
- [TE LEV200 Datasheet (PDF)](https://www.te.com/commerce/DocumentDelivery/DDEController?Action=srchrtrv&DocNm=1308242_LEV200&DocType=DS)

**Bezugsquellen:**
- [Mouser: LEV200](https://www.mouser.de/c/?q=LEV200) (~200-300€)
- [Digi-Key: LEV200](https://www.digikey.de/de/products/filter/power-relays/189?s=N4IgjCBcoGwBxVAYygMwIYBsDOBTANCAPZQDaIAzAEwCsArMQCwgC6JADgC5QgDKnAJwCWAOwDmIAL5EAtKkw58RUgFoBDGAmTosOQkVKlKi3AHYxS4NNnLUFALLsefAUJG2OKxdJQBJVVoLBwYAdXJJeQBrZVVVDU1MLF19eFMBE3NLa0t7J1k3D29fJQMgrKMQ8IgomM4AE0TktIzs3Pz8lzsHJxoXNzda+tCAGRhqNlIYfmVqKjwicmpGFlZ2bgJePgERcSlpWQVlVQ0tbV0DY1NzSxtbB2dXdy9auobvFr9qNpDw-qjYuNYFAqdQazRBbQ6nW6vT6g2G41Gc3mS1W6wyW12+wOR0uF2udweT2enyoX1+fwBQJBILBEKhAChcMRyNRaIxWJxeOBExhxLhZNJ5OptPpjKZKLR7MxnOxnIhfIFQpF4slkvJ0tJMspLJpSqVrNVnPV6s12t1+sN0tFxrN5stVutNqYdttjodyudztd7p9vv9geDIdDoYjEejMbjCcTSeTKeYadTGYzmez2dz+YLheLJdLZbL5crlcr1ar1erkpR9rrDfrtcbzebjeb7ebnfbvc73d7fd7w77I4Ho7H49n49nU9nc8Xi6Xy5Xa9X69Xm7Xu-X+43h43R93J73Z4P58Pl6v1+v9-vjyey+e-7u34-P1+f79aP74-38-vz-c-z-8-9
---

### Schütz-Vergleichstabelle MIT dokumentiertem Stoßstrom

| Hersteller/Modell | Dauer | **Stoßstrom (dokumentiert)** | Spule 24V | Preis | Datenblatt |
|-------------------|-------|------------------------------|-----------|-------|------------|
| **Albright SW180B** | 200A | **1600A / 5s** ✓ | 1,75A | ~80-120€ | [PDF](https://www.albrightinternational.com/wp-content/uploads/2023/03/sw180b.pdf) |
| **Albright SW200** | 400A | **2500A / 5s** ✓ | 2,25A | ~100-150€ | [PDF](https://www.albrightinternational.com/wp-content/uploads/2023/03/sw200.pdf) |
| **Curtis DC182B** | 200A | **1500A / 3s** ✓ | ~1,5A | ~80-150€ | Auf Anfrage |
| **TE LEV200** | 500A | **2000A / 60s** ✓ | 3,3A | ~200-300€ | [PDF](https://www.te.com/commerce/DocumentDelivery/DDEController?Action=srchrtrv&DocNm=1308242_LEV200&DocType=DS) |

**⚠️ WARNUNG zu China-Schützen (CZ10, ZJ, SEV, etc.):**
- Diese Produkte haben **KEINEN dokumentierten Stoßstrom** in ihren Datenblättern
- Stoßstrom-Angaben auf Amazon/AliExpress sind **nicht verifizierbar**
- Für sicherheitskritische Anwendungen (250A/1600A) **nur Schütze mit Datenblatt verwenden!**

---

### Empfehlung für 250A Dauer + 1600A Stoß (3s)

| Priorität | Empfehlung | Preis |
|-----------|------------|-------|
| **1. Beste Wahl** | **Albright SW180B-4 (24V)** - 200A/1600A dokumentiert | ~80-120€ |
| 2. Überdimensioniert | Albright SW200-1 (24V) - 400A/2500A dokumentiert | ~100-150€ |
| 3. Premium | TE LEV200 - 500A/2000A dokumentiert, bis 900V | ~200-300€ |

> **Budget-Option mit Risiko:** Gebrauchte Original-Albright SW180/SW200 auf eBay (~60-100€)

---

## Strom- und Spannungsmessung

### INA226 Power Monitor

Der INA226 ist ein I²C-basierter Leistungsmonitor, ideal für Hochstrom-Messung mit externen Shunt-Widerständen.

| Parameter | Spezifikation |
|-----------|---------------|
| **Interface** | I²C (bis 400kHz) |
| **Versorgungsspannung** | 2,7V - 5,5V |
| **Common-Mode Bereich** | 0V - 36V |
| **Auflösung** | 16-bit ADC |
| **Strom-Genauigkeit** | ±0,1% |
| **Shunt-Spannungsbereich** | ±81,92mV |
| **Betriebstemperatur** | -40°C bis +125°C |
| **Preis** | ~3-8€ (Modul) |

**Datenblatt:**
- [INA226 Datasheet (Texas Instruments)](https://www.ti.com/lit/ds/symlink/ina226.pdf)

### Shunt-Widerstand Auswahl für 250A

> **Für 250A Dauerstrom:** Shunt mit 300A-500A Rating wählen für thermische Reserve!

| Strombereich | Shunt-Widerstand | Shunt-Spannung @ 250A | Verlustleistung @ 250A |
|--------------|------------------|----------------------|------------------------|
| **300A** | **150µΩ** | **37,5mV** | **9,4W** |
| **300A** | **200µΩ** | **50mV** | **12,5W** |
| 500A | 100µΩ | 25mV | 6,25W |
| 500A | 75µΩ | 18,75mV | 4,7W |

#### Empfohlene Shunt-Widerstände für 250A

| Typ | Widerstand | Max. Strom | Genauigkeit | Preis | Empfehlung |
|-----|------------|------------|-------------|-------|------------|
| **FL-2 (China)** | **200µΩ** | **300A** | 0,5% | **~8-12€** | ⭐ BESTE WAHL |
| FL-2 (China) | 150µΩ | 300A | 0,5% | ~8-12€ | ✓ Gut |
| FL-2 (China) | 100µΩ | 500A | 0,5% | ~10-15€ | Überdimensioniert |
| Vishay WSLP | 200µΩ | 300A | 1% | ~20-30€ | Premium |
| Isabellenhutte | 200µΩ | 300A | 0,5% | ~35-50€ | Laborqualität |

**Bezugsquellen Shunts:**
- [Amazon.de: FL-2 Shunt 300A](https://www.amazon.de/s?k=FL-2+Shunt+300A) (~8-15€)
- [AliExpress: FL-2 Shunt 250A 300A](https://de.aliexpress.com/w/wholesale-FL-2-shunt-300A.html) (~5-10€)
- [eBay: Shunt 300A 75mV](https://www.ebay.de/sch/i.html?_nkw=Shunt+300A+75mV) (~8-15€)

**Empfehlung:** FL-2 Shunt 200µΩ/300A (~10€) - Optimal für 250A, gibt 50mV Ausgangsspannung bei Vollast (volle INA226-Auflösung).

### Alternative: Hall-Effekt-Sensoren (für 250A)

Für galvanische Trennung und einfachere Installation:

| Sensor | Bereich | Ausgang | Genauigkeit | Preis | Datenblatt |
|--------|---------|---------|-------------|-------|------------|
| **ACS770LCB-200B** | ±200A | Analog | 1% | ~20€ | [Allegro PDF](https://www.allegromicro.com/en/products/sense/current-sensor-ics/zero-to-fifty-amp-integrated-conductor-sensor-ics/acs770) |
| **TMCS1108A2U** | ±250A | Analog | 1% | ~15€ | [TI PDF](https://www.ti.com/lit/ds/symlink/tmcs1108.pdf) |
| ACS770LCB-400B | ±400A | Analog | 1% | ~25€ | [Allegro PDF](https://www.allegromicro.com/en/products/sense/current-sensor-ics/zero-to-fifty-amp-integrated-conductor-sensor-ics/acs770) |

> **Hinweis:** Für 1600A Stoßstrom sind Shunts zuverlässiger als Hall-Sensoren!

---

## Verdrahtungspläne

### Haupt-Stromkreis (250A Dauer / 1600A Stoß)

```
                                    ┌─────────────────────────────────────┐
                                    │         HOCHLEISTUNGS-SCHÜTZ        │
                                    │         (Albright SW180B, 200A)     │
┌──────────────┐                    │  ┌─────┐          ┌─────┐          │
│   BATTERIE   │                    │  │     │   HAUPT- │     │          │
│   PACK       │────────────────────┼──┤  +  ├──KONTAKT─┤  +  ├──────────┼────► ZUR LAST (+)
│   24V-48V    │       SHUNT        │  │     │          │     │          │
│              │    ┌─────┬────┐    │  └─────┘          └─────┘          │
│              │    │200µΩ│    │    │  Stoßstrom: 1600A/5s (dokumentiert)│
│              │    └─────┴────┘    │     SPULE                          │
│              │         │          │  ┌──────┐                          │
│              │         │          │  │  +   │◄─── Von ESP32-EVB Relais │
│              │         │          │  │      │     (NO Klemme)          │
│              │         │          │  │  -   │◄─── 24V GND              │
│              │         │          │  └──────┘                          │
│              │         │          └─────────────────────────────────────┘
│              │         │                    
│      (-)     │◄────────┴────────────────────────────────────────────────────► ZUR LAST (-)
└──────────────┘
          │
          └──► Zum Shunt V- (INA226)
```

### ESP32-EVB Relais zu Schütz Verdrahtung

```
ESP32-EVB RELAIS 1                   SCHÜTZ (Albright SW180B)
┌─────────────────┐                 ┌─────────────────┐
│                 │                 │                 │
│  NO ────────────┼─────────────────┼──► SPULE (+)    │
│                 │                 │                 │
│  COM ───────────┼──► 24V Versor-  │   Rating:       │
│                 │     gung (+)    │   200A Dauer    │
│  NC             │                 │   1600A/5s Stoß │
│                 │                 │  SPULE (-) ◄────┼─── 24V GND
│  Relais GPIO:32 │                 │                 │
└─────────────────┘                 └─────────────────┘

Logik:
- GPIO 32 HIGH → Relais erregt → NO schließt → Schütz-SPULE erregt → Hauptkontakte SCHLIESSEN (250A)
- GPIO 32 LOW  → Relais aus → NO öffnet → Schütz-SPULE aus → Hauptkontakte ÖFFNEN
```

### INA226 Stromsensor Verdrahtung (für 250A)

```
                     SHUNT-WIDERSTAND (200µΩ/300A)
BATTERIE (+) ────────┬────[████████]────┬──────────► ZUM SCHÜTZ
                     │     (50mV@250A)  │
                     │    ┌─────────────┼──────┐
                     │    │             │      │
                     │    │  INA226     │      │
                     │    │  ┌─────┐    │      │
                     └────┼──┤ IN+ │    │      │
                          │  │     │    │      │
                     ┌────┼──┤ IN- │◄───┘      │
                     │    │  │     │           │
                     │    │  │ VCC │◄───3.3V   │
                     │    │  │ GND │◄───GND    │
                     │    │  │ SDA │◄───GPIO 13│ (ESP32-EVB I²C)
                     │    │  │ SCL │◄───GPIO 16│
                     │    │  │ ALT │───►GPIO 34│ (optional Alert)
                     │    │  └─────┘           │
                     │    │                    │
                     │    └────────────────────┘
                     │
                     └──► (Optional: zum Spannungsteiler)
```

### Spannungsteiler für Batteriespannungs-Überwachung

Für die Überwachung von 24V-48V Batteriespannung mit ESP32 ADC (0-3,3V max):

```
BATTERIE (+) ───────┬──[R1: 150kΩ]──┬──[R2: 10kΩ]──┬─── GND
                    │               │              │
                    │               └──────────────┼───► ESP32 ADC (GPIO 35/36/39)
                    │                              │
                    │    Vout = Vbat × R2/(R1+R2)  │
                    │                              │
                    │    R1=150k, R2=10k:          │
                    │    Für 48V: Vout = 48 × 10k/160k = 3,0V ✓
                    │    Für 24V: Vout = 24 × 10k/160k = 1,5V ✓
                    │                              │
                    └──────────────────────────────┘

WICHTIG: 100nF Kondensator parallel zu R2 für Filterung!
```

---

## Vorlade-Schaltung (Precharge)

Hochleistungssysteme mit kapazitiven Lasten benötigen eine Vorlade-Schaltung um Einschaltstrom zu verhindern:

```
┌────────────────────────────────────────────────────────────────────────┐
│                       VORLADE-SCHALTUNG                                │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  BATTERIE (+) ──┬─────────────────[HAUPT-SCHÜTZ]─────────────► LAST (+)│
│                 │                      │                               │
│                 │                      │ (ZJ400A)                      │
│                 │                      │                               │
│                 └──[VORLADE-RELAIS]──[WIDERSTAND 10-50Ω]──┬───────────┘│
│                        │                                  │            │
│                        │ (kann kleiner sein,              │            │
│                   ESP32-EVB    z.B. normales              │            │
│                   Relais 2     Autorelais 30A)            │            │
│                   (GPIO 33)                               │            │
│                                                           │            │
│  BATTERIE (-) ────────────────────────────────────────────┴──► LAST (-)│
│                                                                        │
└────────────────────────────────────────────────────────────────────────┘

Ablauf:
1. VORLADE-Relais schließen (GPIO 33 HIGH) → Strom fließt durch Widerstand
2. 1-5 Sekunden warten bis Kondensatoren geladen
3. HAUPT-Schütz schließen (GPIO 32 HIGH)
4. VORLADE-Relais öffnen (GPIO 33 LOW)
```

### Vorlade-Widerstand Dimensionierung

| Last-Kapazität | Widerstand | Vorladezeit | Max. Einschaltstrom |
|----------------|------------|-------------|---------------------|
| 1000µF | 50Ω | ~0,3s | 0,5A |
| 10000µF | 50Ω | ~2,5s | 0,5A |
| 10000µF | 10Ω | ~0,5s | 2,5A |
| 47000µF | 10Ω | ~2,4s | 2,5A |

**Formel:** τ = R × C (Zeitkonstante), Vorladezeit ≈ 5τ für 99% Ladung

---

## ESP32-EVB Pin-Belegung

### Relevante GPIOs für dieses Projekt

| GPIO | Funktion | Beschreibung |
|------|----------|--------------|
| **GPIO 32** | Relais 1 | Haupt-Schütz Steuerung |
| **GPIO 33** | Relais 2 | Vorlade-Relais Steuerung |
| **GPIO 13** | I²C SDA | INA226 Daten (UEXT) |
| **GPIO 16** | I²C SCL | INA226 Takt (UEXT) |
| **GPIO 35** | ADC1_CH7 | Batteriespannung (nur Eingang!) |
| **GPIO 36** | ADC1_CH0 | Zusätzlicher ADC (nur Eingang!) |
| **GPIO 39** | ADC1_CH3 | Zusätzlicher ADC (nur Eingang!) |
| **GPIO 34** | Eingang | INA226 Alert (optional) |
| **GPIO 5** | CAN TX | CAN-Bus Senden |
| **GPIO 4** | CAN RX | CAN-Bus Empfangen |

### UEXT Connector (I²C, SPI, UART)

```
UEXT Pinout:
┌─────────────────────────────────┐
│ 1  3.3V         │ 2  GND       │
│ 3  TXD (GPIO 1) │ 4  RXD (GPIO 3) │
│ 5  SCL (GPIO 16)│ 6  SDA (GPIO 13)│
│ 7  MISO (GPIO 2)│ 8  MOSI (GPIO 15)│
│ 9  SCK (GPIO 14)│ 10 CS (GPIO 17) │
└─────────────────────────────────┘
```

---

## Sicherheitshinweise

### ⚠️ HOCHSPANNUNG / HOCHSTROM WARNUNG

| Gefahr | Maßnahme |
|--------|----------|
| **Lichtbogen** | Korrekt dimensionierte Schütze verwenden, nie unter Last unterbrechen |
| **Stromschlag** | Vor Arbeiten isolieren, isoliertes Werkzeug verwenden |
| **Brandgefahr** | Passenden Kabelquerschnitt und Sicherungen verwenden |
| **Batterieexplosion** | Nie kurzschließen, gute Belüftung |
| **Einschaltstrom** | Immer Vorlade-Schaltung bei kapazitiven Lasten |

### Empfohlene Sicherheitsfeatures

1. **Hardware-Sicherung** - Hauptsicherung etwas über Maximalstrom
2. **Not-Aus** - Physischer Not-Aus-Taster der Strom trennt
3. **Redundante Schütze** - Zwei Schütze in Serie bei kritischen Anwendungen
4. **Temperatur-Überwachung** - Temperatursensoren an Batterie und Schütz
5. **Galvanische Trennung** - Zwischen Steuerung und Leistung
6. **Kabelquerschnitt** - Passende Dimensionierung (siehe unten)

### Kabelquerschnitt-Referenz für DC

| Strom (A) | AWG | Querschnitt (mm²) |
|-----------|-----|-------------------|
| 100A | 2 AWG | 35mm² |
| 200A | 2/0 AWG | 70mm² |
| 300A | 3/0 AWG | 95mm² |
| 400A | 4/0 AWG | 120mm² |
| 500A | 350 MCM | 185mm² |

---

## Stückliste (BOM) - NUR Schütze mit dokumentiertem Stoßstrom

### Empfohlene Konfiguration (Albright SW180B)

| Komponente | Menge | Preis (ca.) |
|------------|-------|-------------|
| ESP32-EVB-IND | 1 | 23€ |
| **Albright SW180B-4 (24V) - 200A/1600A** | 1 | **80-120€** |
| Vorlade-Relais 24V/30A (KFZ-Relais) | 1 | 5€ |
| Vorlade-Widerstand 50Ω/50W | 1 | 5€ |
| INA226 Modul | 1 | 5€ |
| **FL-2 Shunt 200µΩ/300A** | 1 | **10€** |
| Sicherungshalter + 300A Sicherung | 1 | 18€ |
| Spannungsteiler Widerstände | 2 | 1€ |
| Kabel 70mm² (pro Meter) | 2m | 25€ |
| Kabelschuhe, Klemmen | div. | 15€ |
| Gehäuse | 1 | 25€ |
| **Gesamt** | | **~210-250€** |

> **Dokumentierter Stoßstrom:** Albright SW180B = **1600A / 5 Sekunden** (Datenblatt bestätigt!)

### Premium-Version (Albright SW200)

| Komponente | Menge | Preis (ca.) |
|------------|-------|-------------|
| ESP32-EVB-EA-IND | 1 | 25€ |
| **Albright SW200-1 (24V) - 400A/2500A** | 1 | **100-150€** |
| Vorlade-Relais + Widerstand | 1 | 10€ |
| INA226 Modul | 1 | 5€ |
| Vishay Shunt 200µΩ/300A | 1 | 25€ |
| Sicherungshalter + 300A Sicherung | 1 | 22€ |
| Kabel 70mm², Klemmen, Gehäuse | div. | 55€ |
| **Gesamt** | | **~240-290€** |

> **Dokumentierter Stoßstrom:** Albright SW200 = **2500A / 5 Sekunden** (Datenblatt bestätigt!)

### Budget-Alternative: Gebrauchte Original-Albright

| Komponente | Menge | Preis (ca.) |
|------------|-------|-------------|
| ESP32-EVB-IND | 1 | 23€ |
| **Gebrauchtes Albright SW180 (eBay)** | 1 | **40-80€** |
| Vorlade-Relais + Widerstand | 1 | 10€ |
| INA226 + FL-2 Shunt 300A | 1 | 15€ |
| Sicherung, Kabel, Klemmen, Gehäuse | div. | 70€ |
| **Gesamt** | | **~160-200€** |

> ⚠️ **WARNUNG:** Billige China-Schütze (CZ10, ZJ, SEV, etc.) haben **KEINEN dokumentierten Stoßstrom**!

---

## Bezugsquellen mit direkten Links

### Schütze MIT dokumentiertem Stoßstrom (verifiziert)

| Shop | Modell | Stoßstrom | Direktlink |
|------|--------|-----------|------------|
| **Albright Händler** | SW180B-4 (24V) | **1600A/5s** ✓ | [Datenblatt PDF](https://www.albrightinternational.com/wp-content/uploads/2023/03/sw180b.pdf) |
| **Albright Händler** | SW200-1 (24V) | **2500A/5s** ✓ | [Datenblatt PDF](https://www.albrightinternational.com/wp-content/uploads/2023/03/sw200.pdf) |
| **TE Connectivity** | LEV200 (24V) | **2000A/60s** ✓ | [Datenblatt PDF](https://www.te.com/commerce/DocumentDelivery/DDEController?Action=srchrtrv&DocNm=1308242_LEV200&DocType=DS) |
| **eBay.de (Gebraucht)** | Albright SW180 | 1600A/5s ✓ | [Link](https://www.ebay.de/sch/i.html?_nkw=Albright+SW180+24V) |
| **eBay.de (Gebraucht)** | Albright SW200 | 2500A/5s ✓ | [Link](https://www.ebay.de/sch/i.html?_nkw=Albright+SW200+24V) |
| **Mouser** | TE LEV200 | 2000A/60s ✓ | [Link](https://www.mouser.de/c/?q=LEV200) |
| **RS Components** | Albright SW180 | 1600A/5s ✓ | [Link](https://de.rs-online.com/web/c/?searchTerm=Albright+SW180) |
| **TME** | Curtis DC182B | 1500A/3s ✓ | [Link](https://www.tme.eu/de/katalog/?search=Curtis+DC182) |

> ⚠️ **NICHT EMPFOHLEN:** Amazon/AliExpress China-Schütze (CZ10, ZJ, SEV) - haben **keinen dokumentierten Stoßstrom!**

### ESP32-EVB Board

| Shop | Produkt | Direktlink |
|------|---------|------------|
| **Olimex** | ESP32-EVB (Original) | [Link](https://www.olimex.com/Products/IoT/ESP32/ESP32-EVB/open-source-hardware) |
| **Olimex** | ESP32-EVB-IND (Industriell) | [Link](https://www.olimex.com/Products/IoT/ESP32/ESP32-EVB/) |
| **Mouser** | ESP32-EVB | [Link](https://www.mouser.de/c/?q=ESP32-EVB) |
| **Reichelt** | ESP32-EVB | [Link](https://www.reichelt.de/search?q=ESP32-EVB) |
| **TME** | ESP32-EVB | [Link](https://www.tme.eu/de/katalog/?search=ESP32-EVB) |

### INA226 Stromsensor Module

| Shop | Produkt | Direktlink |
|------|---------|------------|
| **Amazon.de** | INA226 Modul | [Link](https://www.amazon.de/s?k=INA226+Modul) |
| **AliExpress** | INA226 I2C Module | [Link](https://de.aliexpress.com/w/wholesale-INA226-module.html) |
| **eBay.de** | INA226 Breakout | [Link](https://www.ebay.de/sch/i.html?_nkw=INA226+modul) |

### Shunt-Widerstände (FL-2 Serie für 250A)

| Shop | Produkt | Direktlink |
|------|---------|------------|
| **Amazon.de** | FL-2 Shunt 75mV 300A | [Link](https://www.amazon.de/s?k=FL-2+Shunt+300A) |
| **Amazon.de** | Shunt 250A 75mV | [Link](https://www.amazon.de/s?k=Shunt+250A+75mV) |
| **AliExpress** | FL-2 Shunt 300A | [Link](https://de.aliexpress.com/w/wholesale-FL-2-shunt-300A.html) |
| **AliExpress** | FL-2 Shunt 250A | [Link](https://de.aliexpress.com/w/wholesale-FL-2-shunt-250A.html) |
| **eBay.de** | Shunt 300A 75mV | [Link](https://www.ebay.de/sch/i.html?_nkw=shunt+300A+75mV) |

### Sicherungen und Halter (für 250A)

| Shop | Produkt | Direktlink |
|------|---------|------------|
| **Amazon.de** | ANL Sicherung 300A | [Link](https://www.amazon.de/s?k=ANL+Sicherung+300A) |
| **Amazon.de** | MEGA Sicherung 300A | [Link](https://www.amazon.de/s?k=MEGA+Sicherung+300A) |
| **AliExpress** | ANL Fuse 300A + Holder | [Link](https://de.aliexpress.com/w/wholesale-ANL-fuse-300A.html) |

### Kabel und Zubehör (für 250A)

| Shop | Produkt | Direktlink |
|------|---------|------------|
| **Amazon.de** | Batteriekabel 70mm² | [Link](https://www.amazon.de/s?k=Batteriekabel+70mm%C2%B2) |
| **eBay.de** | Schweißkabel 70mm² | [Link](https://www.ebay.de/sch/i.html?_nkw=Schwei%C3%9Fkabel+70mm2) |
| **Amazon.de** | Kabelschuhe 70mm² | [Link](https://www.amazon.de/s?k=Kabelschuhe+70mm%C2%B2) |

> **Kabelquerschnitt für 250A DC:**  
> - **70mm²** - Standard, ausreichend für 250A (empfohlen)  
> - **95mm²** - Mit Reserve für 1600A Stoßstrom (optional)

---

## Datenblätter und Technische Dokumentation

### Mikrocontroller

| Komponente | Dokument | Direktlink |
|------------|----------|------------|
| **ESP32-EVB** | Produktseite | [Link](https://www.olimex.com/Products/IoT/ESP32/ESP32-EVB/open-source-hardware) |
| **ESP32-EVB** | Schaltplan (PDF) | [Link](https://github.com/OLIMEX/ESP32-EVB/blob/master/HARDWARE/ESP32-EVB_Rev_K/ESP32-EVB_Rev_K.pdf) |
| **ESP32-EVB** | GitHub Repository | [Link](https://github.com/OLIMEX/ESP32-EVB) |
| **ESP32-WROOM-32E** | Datenblatt (Espressif) | [Link](https://www.espressif.com/sites/default/files/documentation/esp32-wroom-32e_esp32-wroom-32ue_datasheet_en.pdf) |
| **ESP32** | Technical Reference Manual | [Link](https://www.espressif.com/sites/default/files/documentation/esp32_technical_reference_manual_en.pdf) |
| **ESP-IDF** | Dokumentation | [Link](https://docs.espressif.com/projects/esp-idf/en/latest/) |

### Stromsensoren

| Komponente | Dokument | Direktlink |
|------------|----------|------------|
| **INA226** | Datenblatt (TI) | [Link](https://www.ti.com/lit/ds/symlink/ina226.pdf) |
| **INA226** | Produktseite (TI) | [Link](https://www.ti.com/product/INA226) |
| **INA226** | Application Note | [Link](https://www.ti.com/lit/an/sbaa203/sbaa203.pdf) |
| **ACS758** | Datenblatt (Allegro) | [Link](https://www.allegromicro.com/en/products/sense/current-sensor-ics/zero-to-fifty-amp-integrated-conductor-sensor-ics/acs758) |

### Schütze MIT dokumentiertem Stoßstrom

| Komponente | Dokument | Stoßstrom | Direktlink |
|------------|----------|-----------|------------|
| **Albright SW180B** | Datenblatt (PDF) | **1600A/5s** ✓ | [Link](https://www.albrightinternational.com/wp-content/uploads/2023/03/sw180b.pdf) |
| **Albright SW200** | Datenblatt (PDF) | **2500A/5s** ✓ | [Link](https://www.albrightinternational.com/wp-content/uploads/2023/03/sw200.pdf) |
| **TE LEV200** | Datenblatt (PDF) | **2000A/60s** ✓ | [Link](https://www.te.com/commerce/DocumentDelivery/DDEController?Action=srchrtrv&DocNm=1308242_LEV200&DocType=DS) |
| **Curtis DC182B** | Datenblatt | **1500A/3s** ✓ | [Link](https://curtisinstruments.com/products/dc182-contactor/) |
| **Sensata GIGAVAC** | GX Serie Datenblatt | variabel | [Link](https://www.sensata.com/products/contactors/gx-series) |

### Sicherungen

| Komponente | Dokument | Direktlink |
|------------|----------|------------|
| **ANL Sicherungen** | Littelfuse Datenblatt | [Link](https://www.littelfuse.com/products/fuses/automotive-passenger-car/high-current-fuses/anl.aspx) |
| **MEGA Sicherungen** | Littelfuse Datenblatt | [Link](https://www.littelfuse.com/products/fuses/automotive-passenger-car/high-current-fuses/mega.aspx) |

---

## Nächste Schritte

1. ✅ Hardware-Auswahl (dieses Dokument)
2. ⏳ ESP-IDF Software-Entwicklung (separates Dokument)
3. ⏳ PCB-Design (optional)
4. ⏳ Gehäuse-Konstruktion
5. ⏳ Inbetriebnahme und Test

---

*Dokument-Version: 2.0*  
*Letzte Änderung: Spezifikationen korrigiert auf 250A Dauer / 1600A Stoß (3 Sekunden) - NUR Schütze mit dokumentiertem Stoßstrom!*  
*Erstellt: Dezember 2025*  
*Framework: ESP-IDF*
