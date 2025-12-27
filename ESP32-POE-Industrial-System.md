# Industrielles ESP32-PoE System: Board + Switch Kombination

## Anwendungsfall

Kombination aus einem PoE-fähigen ESP32-Board (Olimex) mit einem industriellen PoE-Switch für den Einsatz unter gleichen Umgebungsbedingungen:

| Anforderung | Spezifikation |
|-------------|---------------|
| **Betriebstemperatur** | –40°C bis +85°C (industriell) |
| **Stromversorgung** | Power over Ethernet (PoE) IEEE 802.3af/at |
| **Montage** | DIN-Rail / Schaltschrank |
| **Schutz** | IP40+, Blitzschutz, ESD-Schutz |

---

## 📋 ESP32-Board mit PoE: Olimex ESP32-POE-ISO

### Produktdaten

| Parameter | Spezifikation |
|-----------|---------------|
| **Modell** | ESP32-POE-ISO |
| **Hersteller** | Olimex (Bulgarien) |
| **MCU** | ESP32-WROOM-32 (Dual-Core 240MHz) |
| **Ethernet** | LAN8710A PHY, 10/100 Mbps, RJ45 |
| **PoE-Standard** | IEEE 802.3af (Class 0) |
| **PoE-Leistung** | Max. 12.95W (36-57V DC) |
| **Betriebstemperatur** | **–40°C bis +85°C** ✅ |
| **GPIO** | 19× GPIO, I²C, SPI, UART |
| **Flash** | 4MB |
| **Isolation** | PoE-Isolation vorhanden |
| **Preis** | ~28€ |

**Produktseite:** [Olimex ESP32-POE-ISO](https://www.olimex.com/Products/IoT/ESP32/ESP32-POE-ISO/open-source-hardware)  
**Datenblatt:** [ESP32-POE-ISO Schematic (PDF)](https://github.com/OLIMEX/ESP32-POE-ISO)

### Vorteile Olimex ESP32-POE-ISO:
- ✅ Echte PoE-Unterstützung (keine externe Splitter nötig)
- ✅ Industrielle Betriebstemperatur (–40°C bis +85°C)
- ✅ Galvanische Isolation der PoE-Seite
- ✅ Open-Source Hardware Design
- ✅ ESP-IDF und Arduino kompatibel
- ✅ microSD-Kartenslot für Datenlogging

---

## 📋 Industrielle PoE-Switches (5 Produkte)

### 1. MokerLink 5-Port Gigabit PoE Industrial Switch ⭐ EMPFEHLUNG

| Parameter | Spezifikation |
|-----------|---------------|
| **Modell** | IND-G041GP |
| **Ports** | 4× PoE + 1× Uplink (Gigabit) |
| **PoE-Standard** | IEEE 802.3af/at |
| **PoE-Budget** | 60W (max. 30W/Port) |
| **Betriebstemperatur** | **–40°C bis +85°C** ✅ |
| **Eingangsspannung** | DC 12-52V (redundant) |
| **Schutz** | IP40, 4kV Surge, ESD |
| **Montage** | DIN-Rail (35mm) |
| **Preis** | ~80€ |
| **Bewertung** | ⭐ 4.4/5 (110 Reviews) |

**Amazon:** [MokerLink 5-Port PoE Industrial](https://www.amazon.de/dp/B097MWWMN1)

**Vorteile:**
- ✅ Breite Temperatur (–40°C bis +85°C) dokumentiert
- ✅ Redundante Stromversorgung
- ✅ DIN-Rail Montage inklusive
- ✅ Netzteil im Lieferumfang
- ✅ Gute Bewertungen auf Amazon.de

---

### 2. MokerLink 8-Port Gigabit PoE Industrial Switch

| Parameter | Spezifikation |
|-----------|---------------|
| **Modell** | IND-G080GP |
| **Ports** | 8× PoE (Gigabit) |
| **PoE-Standard** | IEEE 802.3af/at |
| **PoE-Budget** | 96W |
| **Betriebstemperatur** | **–40°C bis +75°C** ✅ |
| **Eingangsspannung** | DC 48-52V (redundant) |
| **Schutz** | IP40, 4kV Surge, ESD |
| **Montage** | DIN-Rail (35mm) |
| **Preis** | ~107€ |

**Amazon:** [MokerLink 8-Port PoE Industrial](https://www.amazon.de/dp/B09JRWG7QZ)

---

### 3. D-Link DIS-100G-5PSW Industrial PoE Switch

| Parameter | Spezifikation |
|-----------|---------------|
| **Modell** | DIS-100G-5PSW |
| **Ports** | 4× PoE + 1× Uplink (Gigabit) |
| **PoE-Standard** | IEEE 802.3af/at |
| **PoE-Budget** | 120W |
| **Betriebstemperatur** | **–40°C bis +75°C** ✅ |
| **Schutz** | IP30, Vibration/Shock zertifiziert |
| **Montage** | DIN-Rail |
| **Garantie** | 5 Jahre |
| **Preis** | ~200-250€ |

**Produktseite:** [D-Link Industrial Switches](https://www.dlink.com/en/for-industry/industrial-switches)

**Vorteile:**
- ✅ Markenqualität mit 5 Jahren Garantie
- ✅ NEMA-TS2 und EN50155 zertifiziert
- ✅ Umfangreiche Schutzfunktionen

---

### 4. PUSR USR-ISF1005P Industrial PoE Switch

| Parameter | Spezifikation |
|-----------|---------------|
| **Modell** | USR-ISF1005P |
| **Ports** | 5× Ethernet (4× PoE) |
| **PoE-Standard** | IEEE 802.3af/at |
| **Geschwindigkeit** | 100/1000 Mbps |
| **Betriebstemperatur** | **–40°C bis +85°C** ✅ |
| **Eingangsspannung** | DC 48-57V |
| **Schutz** | IP40, 6kV Blitzschutz |
| **Montage** | DIN-Rail |
| **Preis** | ~45-50€ |

**AliExpress:** [PUSR USR-ISF1005P](https://de.aliexpress.com/item/1005010179055169.html)

**Vorteile:**
- ✅ Sehr günstig (~45€)
- ✅ 6kV Blitzschutz
- ✅ Breiteste Temperatur (–40°C bis +85°C)

---

### 5. Binardat 5-Port Gigabit Solar PoE Switch

| Parameter | Spezifikation |
|-----------|---------------|
| **Modell** | Binardat Mini 5-Port |
| **Ports** | 4× PoE + 1× Uplink |
| **PoE-Standard** | IEEE 802.3af/at/bt |
| **Besonderheit** | DC 9-54V → 48V Booster (Solar-kompatibel) |
| **Betriebstemperatur** | –40°C bis +75°C ✅ |
| **Schutz** | IP40, fanless |
| **Montage** | DIN-Rail / Wall Mount |
| **Preis** | ~65€ |

**Amazon:** [Binardat Solar PoE Switch](https://www.amazon.de/dp/B0DG2JVC6X)

**Vorteile:**
- ✅ Voltage Booster integriert (9-54V → 48V)
- ✅ Ideal für Solaranlagen
- ✅ PoE++ (IEEE 802.3bt) Support

---

## 📊 Vergleichstabelle PoE-Switches

| Modell | Ports | Temperatur | PoE-Budget | Preis | Empfehlung |
|--------|-------|------------|------------|-------|------------|
| **MokerLink 5-Port** | 4+1 | –40°C bis +85°C | 60W | ~80€ | ⭐⭐⭐ BESTE WAHL |
| MokerLink 8-Port | 8 | –40°C bis +75°C | 96W | ~107€ | Mehr Ports |
| D-Link DIS-100G-5PSW | 4+1 | –40°C bis +75°C | 120W | ~250€ | Markenqualität |
| PUSR USR-ISF1005P | 4+1 | –40°C bis +85°C | 120W | ~45€ | Budget |
| Binardat Solar | 4+1 | –40°C bis +75°C | 120W | ~65€ | Solar |

---

## ✅ EMPFOHLENE KOMBINATION

### Gesamtsystem für industriellen Einsatz

| Komponente | Produkt | Preis |
|------------|---------|-------|
| **ESP32-PoE Board** | Olimex ESP32-POE-ISO | ~28€ |
| **PoE-Switch** | MokerLink 5-Port Industrial | ~80€ |
| **Gesamt** | | **~108€** |

### Systemspezifikationen

| Parameter | Wert |
|-----------|------|
| **Betriebstemperatur System** | **–40°C bis +85°C** |
| **Stromversorgung Switch** | DC 12-52V (redundant) |
| **PoE zu ESP32** | IEEE 802.3af, max. 12.95W |
| **Ethernet** | 100 Mbps Full Duplex |
| **Montage** | DIN-Rail (beide Komponenten) |
| **Schutz** | IP40, Blitzschutz, ESD |

---

## 🔧 Verkabelung und Installation

```
                    ┌─────────────────────────────────────┐
                    │   MokerLink Industrial PoE Switch   │
                    │   (–40°C bis +85°C, DIN-Rail)      │
                    │                                     │
   DC 12-52V ────►  │  [PWR1]  [PWR2]                    │
   (redundant)      │                                     │
                    │  [PoE1] [PoE2] [PoE3] [PoE4] [UP]  │
                    └────┬──────┬──────┬──────┬─────┬────┘
                         │      │      │      │     │
                   Cat5e │      │      │      │     │ Cat5e
                   PoE   │      │      │      │     │ (Uplink)
                         │      │      │      │     │
                         ▼      ▼      ▼      ▼     ▼
                    ┌─────────┐                    Router/
                    │ Olimex  │                    Netzwerk
                    │ESP32-POE│
                    │  -ISO   │
                    │(–40°C~  │
                    │ +85°C)  │
                    └─────────┘
```

### Installationshinweise

1. **DIN-Rail Montage:**
   - Switch: 35mm DIN-Rail Clip integriert
   - ESP32: Optional mit [DIN-Rail Gehäuse](https://www.olimex.com/Products/IoT/ESP32/ESP32-POE-BOX/)

2. **Stromversorgung Switch:**
   - Mean Well HDR-60-48 (DIN-Rail 48V/1.25A) empfohlen
   - Oder direkt 24V DC mit internem Converter

3. **PoE-Kabel:**
   - Cat5e oder besser
   - Max. 100m Kabellänge
   - Outdoor: Geschirmte Kabel (STP/FTP)

4. **Erdung:**
   - Switch-Gehäuse erden
   - Blitzschutz am Uplink-Port empfohlen

---

## 💡 Alternative: Günstigste Lösung

Falls Budget kritisch ist:

| Komponente | Produkt | Preis |
|------------|---------|-------|
| **ESP32-PoE Board** | Olimex ESP32-POE | ~22€ |
| **PoE-Switch** | PUSR USR-ISF1005P | ~45€ |
| **Gesamt** | | **~67€** |

> ⚠️ Olimex ESP32-POE (ohne ISO) hat keine galvanische Isolation, ist aber günstiger.

---

## 📋 Wichtige Hinweise

### PoE-Kompatibilität

Das Olimex ESP32-POE-ISO benötigt nur ~3W, daher reicht **IEEE 802.3af** (Class 0) völlig aus:

| PoE-Klasse | Max. Leistung | ESP32-POE-ISO |
|------------|---------------|---------------|
| Class 0 (af) | 12.95W | ✅ Ausreichend |
| Class 3 (at) | 25.5W | ✅ Kompatibel |
| Class 4+ (bt) | 51W+ | ✅ Kompatibel |

### Temperatur-Matching

| Komponente | Minimum | Maximum |
|------------|---------|---------|
| Olimex ESP32-POE-ISO | –40°C | +85°C |
| MokerLink 5-Port PoE | –40°C | +85°C |
| **System** | **–40°C** | **+85°C** |

✅ **Perfektes Match!** Beide Komponenten haben identische Temperaturbereiche.

---

*Dokument-Version: 1.0*  
*Erstellt: Dezember 2024*  
*Thema: Industrielle PoE-Lösung für ESP32-Anwendungen*  
*Anforderung: –40°C bis +85°C Betriebstemperatur*
