# ESP32 Industrielle Entwicklungsboards mit Ethernet (RJ45)

## Strikte Anforderungen

| Kriterium | Anforderung |
|-----------|-------------|
| **Betriebstemperatur** | ≤ -20°C (laut Datenblatt) |
| **Spannungsversorgung** | 24V DC (nominal) |
| **Schnittstelle** | RJ45 Ethernet (100Mbit) |
| **Datenblatt** | Temperatur explizit dokumentiert |

### Ausgeschlossene Hersteller (per Anforderung)

- ❌ Olimex (IND-Serie)
- ❌ Norvi
- ❌ Kincony
- ❌ Sequent Microsystems
- ❌ Shelly Pro (LAN-Serie)
- ❌ Waveshare

---

## ✅ EMPFEHLUNG: DFRobot Edge101 (DFR0886)

Nach umfassender Recherche wurde **ein Board gefunden**, das alle Anforderungen erfüllt:

### DFRobot Edge101 Industrial ESP32 IoT Controller ✅

| Parameter | Spezifikation | Status |
|-----------|---------------|--------|
| **Modell** | Edge101 (SKU: DFR0886) | |
| **MCU** | ESP32 Dual-Core, 240 MHz, 16MB Flash, 520KB SRAM | ✅ |
| **Ethernet** | 10/100 Mbps Ethernet (RJ45) | ✅ |
| **Eingangsspannung** | **9-26V DC** (Terminal) oder 5V USB-C | ✅ 24V |
| **Betriebstemperatur** | **–20°C bis +75°C** | ✅ -20°C |
| **Industrielle Busse** | Isolierter RS485 (Modbus), Isolierter CAN-Bus | ✅ |
| **Wireless** | WiFi 802.11 b/g/n, Bluetooth 4.2/BLE | ✅ |
| **Erweiterung** | PCIe-Slot für 4G LTE, 11 GPIOs, 3× I2C, TF-Card | ✅ |
| **Gehäuse** | Metallgehäuse, DIN-Rail montierbar | ✅ |
| **Schutz** | Isolation, ESD, Blitzschutz, Überspannung, Verpolschutz | ✅ |
| **Abmessungen** | 128 × 76 × 31 mm, 335g | |
| **Preis** | **~40 USD** (~38€) | ✅ |

**Produktseite:** [DFRobot Edge101](https://www.dfrobot.com/product-2934.html)  
**Wiki:** [DFRobot Wiki DFR0886](https://wiki.dfrobot.com/SKU_DFR0886_ESP32_IoT_Programmable_Controller)

### Warum Edge101?

1. **Erfüllt alle Kriterien:**
   - ✅ Betriebstemperatur: –20°C bis +75°C (dokumentiert!)
   - ✅ Spannungsversorgung: 9-26V DC (24V ist abgedeckt)
   - ✅ Ethernet: 10/100 Mbps RJ45
   - ✅ ESP32 mit ESP-IDF kompatibel

2. **Zusätzliche Vorteile:**
   - Isolierte RS485 und CAN-Bus Schnittstellen
   - Robustes Metallgehäuse für industrielle Umgebungen
   - DIN-Rail Montage möglich
   - Optional 4G LTE über PCIe-Modul
   - Umfangreicher Schutz (ESD, Blitz, Überspannung, Verpolung)

3. **Preis-Leistung:**
   - ~40 USD ist sehr günstig für industrielle Spezifikationen
   - Deutlich günstiger als Industrial Shields PLCs (220-380€)

---

## 🔶 Alternative Produkte (mit Einschränkungen)

### 1. Industrial Shields ESP32 PLC Serie ⚠️

| Parameter | Spezifikation |
|-----------|---------------|
| **Modell** | ESP32 PLC 21, 38R, 42, 57R, 58 |
| **MCU** | ESP32 |
| **Ethernet** | ✓ Ethernet (W5500/LAN8720) |
| **Eingangsspannung** | **12-24V DC** ✓ |
| **Betriebstemperatur** | **0°C bis 60°C** ❌ (nicht -20°C!) |
| **Kommunikation** | Ethernet, WiFi, BLE, RS485, RS232, I2C, SPI |
| **DIN-Rail** | ✓ |
| **Preis** | 220-380€ |

**Produktseite:** [Industrial Shields ESP32 PLC 21](https://www.industrialshields.com/shop/esp32-plc-21-2801)

> **Problem:** Betriebstemperatur nur 0°C bis 60°C - erfüllt -20°C Kriterium NICHT!  
> **Quelle:** [Industrial Shields Comparison](https://www.industrialshields.com/industrial-shields-products-comparison)

---

### 2. Elecrow ESP32-Stick-Eth ⚠️

| Parameter | Spezifikation |
|-----------|---------------|
| **Modell** | Esp32-Stick-Eth (16MB) |
| **MCU** | ESP32-WROOM |
| **Ethernet** | LAN8720A (RJ45, 100 Mbps) |
| **Eingangsspannung** | **3.3V-5V DC** ❌ (nicht 24V!) |
| **Betriebstemperatur** | **NICHT DOKUMENTIERT** ❌ |
| **GPIOs** | 17 verfügbar |
| **Preis** | ~19 USD |

**Produktseite:** [Elecrow ESP32-Stick-Eth](https://www.elecrow.com/esp32-stick-eth.html)

> **Problem:** Keine Temperaturangabe, nur 3.3-5V Versorgung!

---

### 3. Elecrow ESP32-Stick-PoE-A ⚠️

| Parameter | Spezifikation |
|-----------|---------------|
| **Modell** | Esp32-Stick-PoE-A (16MB) |
| **MCU** | ESP32-WROOM |
| **Ethernet** | LAN8720A + Active PoE (Si3404-A) |
| **Eingangsspannung** | **PoE (48V) oder 3.3-5V** ⚠️ |
| **Betriebstemperatur** | **NICHT DOKUMENTIERT** ❌ |
| **GPIOs** | 17 verfügbar |
| **Preis** | ~27 USD |

**Produktseite:** [Elecrow ESP32-Stick-PoE-A](https://www.elecrow.com/esp32-stick-poe-a.html)

> **Problem:** Keine Temperaturangabe im Datenblatt!

---

### 4. M5Stack PoESP32 ⚠️

| Parameter | Spezifikation |
|-----------|---------------|
| **Modell** | Unit PoESP32 (U138) |
| **MCU** | ESP32-WROOM-32U |
| **Ethernet** | IP101G PHY (RJ45, 10/100 Mbps) |
| **PoE-Standard** | IEEE 802.3af (37-57V DC) |
| **Eingangsspannung** | PoE 37-57V ✓ oder 5V HY2.0 |
| **Betriebstemperatur** | **NICHT DOKUMENTIERT** ❌ |
| **Flash** | 4MB |
| **Preis** | ~25 USD |

**Dokumentation:** [M5Stack PoESP32](https://docs.m5stack.com/en/unit/poesp32)

> **Problem:** Consumer-Produkt ohne industrielle Temperaturspezifikation!

---

## 📊 Zusammenfassung der Prüfungsergebnisse

| Produkt | Temperatur ≤-20°C | 24V DC | Status |
|---------|-------------------|--------|--------|
| **DFRobot Edge101** | ✅ (-20°C bis +75°C) | ✅ (9-26V) | **✅ EMPFOHLEN** |
| **Industrial Shields ESP32 PLC** | ❌ (0°C min) | ✅ (12-24V) | Nur ≥0°C |
| **Elecrow ESP32-Stick-Eth** | ❌ (nicht dokumentiert) | ❌ (3.3-5V) | Nicht geeignet |
| **M5Stack PoESP32** | ❌ (nicht dokumentiert) | ⚠️ (PoE 37-57V) | Nicht geeignet |
| **WT32-ETH01** | ❌ (nicht dokumentiert) | ❌ (nur 5V) | Nur Consumer |

---

## ✅ FAZIT: DFRobot Edge101 erfüllt alle Anforderungen

Das **DFRobot Edge101 (DFR0886)** ist das einzige gefundene ESP32-Board mit Ethernet, das alle Kriterien erfüllt:

| Anforderung | Edge101 Spezifikation | Status |
|-------------|----------------------|--------|
| Betriebstemperatur ≤ -20°C | –20°C bis +75°C | ✅ |
| Spannungsversorgung 24V DC | 9-26V DC | ✅ |
| Ethernet RJ45 | 10/100 Mbps | ✅ |
| Nicht Olimex/Norvi/etc. | DFRobot (China) | ✅ |

### Zusätzliche Vorteile:
- Isolierte RS485 + CAN-Bus für industrielle Kommunikation
- Robustes Metallgehäuse mit Schutzfunktionen
- DIN-Rail Montage möglich
- Optional 4G LTE Erweiterung
- Günstiger Preis (~40 USD)

---

## 💡 Alternative Optionen

### Falls mehr I/Os oder DIN-Rail-PLCs benötigt:

**→ Industrial Shields ESP32 PLC 21 (~220€)**
- ✅ 24V DC Versorgung
- ✅ Ethernet + RS485 + RS232 + viele I/Os
- ⚠️ Nur 0°C bis 60°C (nicht für Kälte geeignet!)

### Falls Olimex akzeptabel wird:

**→ Olimex ESP32-EVB-IND (~22€) + DC-DC Wandler**
- ✅ -40°C bis +85°C (beste Temperaturspezifikation)
- ✅ Sehr kostengünstig
- ⚠️ Benötigt externen DC-DC Wandler für 24V

---

## 📋 Endgültige Empfehlung

| Priorität | Produkt | Preis | Hinweis |
|-----------|---------|-------|---------|
| **1** | **DFRobot Edge101** | ~40€ | **Beste Wahl - erfüllt alle Kriterien** |
| 2 | Industrial Shields PLC | ~220€ | Nur wenn ≥0°C akzeptabel |
| 3 | Olimex ESP32-EVB-IND | ~35€ | Falls Olimex-Ausschluss aufgehoben |

---

*Dokument-Version: 4.0*  
*Erstellt: Dezember 2024*  
*Letzte Aktualisierung: DFRobot Edge101 als Lösung gefunden*  
*Anforderungen: -20°C Betriebstemperatur, 24V DC, Ethernet RJ45*  
*Ergebnis: ✅ DFRobot Edge101 (DFR0886) erfüllt alle Kriterien*
