# ESP32-POE-ISO-IND Alarm System

## Overview

This document describes how to build a low-power alarm system using the **OLIMEX ESP32-POE-ISO-IND** board for industrial machine monitoring. The system can detect unauthorized movement or startup of machinery.

---

## Hardware Specifications

### ESP32-POE-ISO-IND Board

| Feature | Specification |
|---------|---------------|
| **Module** | ESP32-WROOM-32 (WiFi + Bluetooth) |
| **Temperature Range** | -40°C to +85°C (Industrial) |
| **Ethernet** | 100Mb with IEEE 802.3af PoE |
| **Galvanic Isolation** | 3000VDC between PoE and board |
| **Deep Sleep Consumption** | ~200µA (board level) |
| **Battery Connector** | JST for LiPo battery |
| **Battery Charger** | Built-in LiPo charger |
| **USB** | Micro USB for programming |
| **Storage** | MicroSD card slot |

### Product Variants

| Variant | Description |
|---------|-------------|
| ESP32-POE-ISO | Standard (0-70°C) |
| ESP32-POE-ISO-IND | Industrial (-40 to +85°C) |
| ESP32-POE-ISO-EA | External antenna |
| ESP32-POE-ISO-EA-IND | External antenna + Industrial |
| ESP32-POE-ISO-16MB | 16MB Flash |

---

## Deep Sleep Power Analysis

### Battery Life Calculation

#### With 1000mAh Battery

| Sleep Mode | Current | Battery Life |
|------------|---------|--------------|
| Deep Sleep (board) | 200µA | ~208 days (~7 months) |
| Deep Sleep (optimized) | ~10µA | ~11.4 years (theoretical) |
| Deep Sleep + ULP | ~150µA | ~278 days (~9 months) |

**Calculation:**
```
Battery Life = Capacity / Current Consumption
             = 1000mAh / 0.2mA
             = 5000 hours
             = ~208 days
```

#### Recommended Battery Sizes

| Battery | Deep Sleep Duration | With Daily Wake (1min) |
|---------|--------------------|-----------------------|
| 1000mAh | ~7 months | ~6 months |
| 1400mAh (Olimex) | ~10 months | ~8 months |
| 2500mAh | ~14 months | ~12 months |
| 5000mAh | ~28 months | ~24 months |

---

## Wake-Up Sources

The ESP32 supports multiple wake-up sources from deep sleep:

### Available Wake-Up Methods

| Source | Description | Use Case |
|--------|-------------|----------|
| **Timer** | RTC timer (microsecond precision) | Periodic heartbeat/check-in |
| **EXT0** | Single RTC GPIO pin (High/Low) | Single sensor trigger |
| **EXT1** | Multiple RTC GPIOs (ANY_HIGH/ALL_LOW) | Multiple sensors |
| **Touchpad** | Capacitive touch pins | Touch-based alarm |
| **ULP Coprocessor** | Low-power processor monitors ADC/GPIO | Continuous monitoring |

### RTC GPIOs Available for Deep Sleep Wake-Up

```
ESP32 RTC GPIOs: 0, 2, 4, 12-15, 25-27, 32-39
```

**Note:** Only RTC GPIOs can wake the ESP32 from deep sleep using EXT0/EXT1.

---

## Alarm System Architecture

### System Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                    ESP32-POE-ISO-IND                            │
│                                                                 │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐         │
│  │   GPIO 33   │◄───│ Vibration   │    │  1000mAh    │         │
│  │  (RTC GPIO) │    │  Sensor     │    │   LiPo      │         │
│  └─────────────┘    │  (SW-420)   │    │  Battery    │         │
│                     └─────────────┘    └──────┬──────┘         │
│  ┌─────────────┐    ┌─────────────┐           │                │
│  │   GPIO 32   │◄───│ Optocoupler │           │                │
│  │  (RTC GPIO) │    │ (Power Det) │    ┌──────▼──────┐         │
│  └─────────────┘    └─────────────┘    │   Charger   │         │
│                                        └──────┬──────┘         │
│  ┌─────────────┐    ┌─────────────┐           │                │
│  │   GPIO 34   │◄───│ Door/Window │    ┌──────▼──────┐         │
│  │  (RTC GPIO) │    │   Contact   │    │  PoE/USB    │         │
│  └─────────────┘    └─────────────┘    │   Power     │         │
│                                        └─────────────┘         │
│         │                                                       │
│         ▼                                                       │
│  ┌─────────────────────────────────────┐                       │
│  │         ALARM TRIGGERED             │                       │
│  │  ┌─────────┐  ┌─────────┐  ┌─────┐ │                       │
│  │  │  WiFi   │  │ Ethernet│  │MQTT │ │                       │
│  │  │ Notify  │  │  Notify │  │ Pub │ │                       │
│  │  └─────────┘  └─────────┘  └─────┘ │                       │
│  └─────────────────────────────────────┘                       │
└─────────────────────────────────────────────────────────────────┘
```

### Detection Capabilities

| Detection Type | Sensor | Connection |
|----------------|--------|------------|
| **Vibration/Movement** | SW-420 or ADXL345 | GPIO 33 (RTC) |
| **Machine Power-On** | Optocoupler (AC detect) | GPIO 32 (RTC) |
| **Door/Window Open** | Reed switch / Magnetic | GPIO 34 (RTC) |
| **Tilt Detection** | Mercury switch or MPU6050 | GPIO 35 (RTC) |

---

## Recommended Sensors

### Vibration Sensors

| Sensor | Type | Power | Interface | Price |
|--------|------|-------|-----------|-------|
| **SW-420** | Simple vibration | ~1-5µA | Digital | ~$1 |
| **ADXL345** | 3-axis accelerometer | 0.1µA (standby) | I²C/SPI | ~$3 |
| **MPU6050** | 6-axis (gyro+accel) | ~5µA (wake-on-motion) | I²C | ~$2 |
| **LIS3DH** | 3-axis, ultra-low power | 0.5µA | I²C/SPI | ~$2 |

### Power Detection

| Method | Description | Components |
|--------|-------------|------------|
| **Optocoupler** | Isolates AC from ESP32 | PC817 + resistor |
| **Current Transformer** | Non-invasive | SCT-013 |
| **Voltage Divider** | For DC detection | Resistors |

---

## Software Implementation

### Main Alarm Code (Arduino/ESP-IDF)

```cpp
/**
 * ESP32-POE-ISO-IND Alarm System
 * 
 * Features:
 * - Deep sleep with multiple wake-up sources
 * - Vibration detection (movement alarm)
 * - Power detection (unauthorized start)
 * - MQTT notification
 * - WiFi/Ethernet connectivity
 */

#include <WiFi.h>
#include <PubSubClient.h>
#include "esp_sleep.h"
#include "driver/rtc_io.h"

// ============== CONFIGURATION ==============

// WiFi Settings
const char* WIFI_SSID = "YOUR_WIFI_SSID";
const char* WIFI_PASSWORD = "YOUR_WIFI_PASSWORD";

// MQTT Settings
const char* MQTT_SERVER = "192.168.1.100";
const int MQTT_PORT = 1883;
const char* MQTT_USER = "alarm";
const char* MQTT_PASSWORD = "secret";
const char* MQTT_TOPIC_ALARM = "alarm/machine1/alert";
const char* MQTT_TOPIC_STATUS = "alarm/machine1/status";
const char* MQTT_CLIENT_ID = "esp32-alarm-machine1";

// Pin Definitions (RTC GPIOs only!)
#define PIN_VIBRATION     GPIO_NUM_33  // Vibration sensor
#define PIN_POWER_DETECT  GPIO_NUM_32  // Machine power detection
#define PIN_DOOR_CONTACT  GPIO_NUM_34  // Door/window contact
#define PIN_STATUS_LED    GPIO_NUM_2   // Status LED

// Timing
#define HEARTBEAT_INTERVAL_US  (6ULL * 60 * 60 * 1000000)  // 6 hours
#define WIFI_TIMEOUT_MS        10000
#define MQTT_TIMEOUT_MS        5000

// ============== GLOBALS ==============

WiFiClient wifiClient;
PubSubClient mqtt(wifiClient);

RTC_DATA_ATTR int bootCount = 0;
RTC_DATA_ATTR int alarmCount = 0;

// ============== FUNCTIONS ==============

/**
 * Get human-readable wake-up reason
 */
const char* getWakeupReason() {
    esp_sleep_wakeup_cause_t reason = esp_sleep_get_wakeup_cause();
    
    switch (reason) {
        case ESP_SLEEP_WAKEUP_EXT0:     return "EXT0_SINGLE_GPIO";
        case ESP_SLEEP_WAKEUP_EXT1:     return "EXT1_MULTI_GPIO";
        case ESP_SLEEP_WAKEUP_TIMER:    return "TIMER";
        case ESP_SLEEP_WAKEUP_TOUCHPAD: return "TOUCHPAD";
        case ESP_SLEEP_WAKEUP_ULP:      return "ULP_COPROCESSOR";
        default:                        return "POWER_ON_RESET";
    }
}

/**
 * Identify which GPIO triggered EXT1 wake-up
 */
String getTriggeredPins() {
    String result = "";
    uint64_t wakeupBits = esp_sleep_get_ext1_wakeup_status();
    
    if (wakeupBits & (1ULL << PIN_VIBRATION)) {
        result += "VIBRATION ";
    }
    if (wakeupBits & (1ULL << PIN_POWER_DETECT)) {
        result += "POWER_DETECT ";
    }
    if (wakeupBits & (1ULL << PIN_DOOR_CONTACT)) {
        result += "DOOR_CONTACT ";
    }
    
    return result.length() > 0 ? result : "UNKNOWN";
}

/**
 * Connect to WiFi
 */
bool connectWiFi() {
    Serial.print("Connecting to WiFi");
    WiFi.mode(WIFI_STA);
    WiFi.begin(WIFI_SSID, WIFI_PASSWORD);
    
    unsigned long startTime = millis();
    while (WiFi.status() != WL_CONNECTED) {
        if (millis() - startTime > WIFI_TIMEOUT_MS) {
            Serial.println(" FAILED!");
            return false;
        }
        delay(100);
        Serial.print(".");
    }
    
    Serial.printf(" OK! IP: %s\n", WiFi.localIP().toString().c_str());
    return true;
}

/**
 * Connect to MQTT broker
 */
bool connectMQTT() {
    Serial.print("Connecting to MQTT");
    mqtt.setServer(MQTT_SERVER, MQTT_PORT);
    
    unsigned long startTime = millis();
    while (!mqtt.connected()) {
        if (millis() - startTime > MQTT_TIMEOUT_MS) {
            Serial.println(" FAILED!");
            return false;
        }
        
        if (mqtt.connect(MQTT_CLIENT_ID, MQTT_USER, MQTT_PASSWORD)) {
            Serial.println(" OK!");
            return true;
        }
        delay(100);
        Serial.print(".");
    }
    return true;
}

/**
 * Send alarm notification via MQTT
 */
void sendAlarm(const char* alarmType, const char* details) {
    if (!connectWiFi()) return;
    if (!connectMQTT()) return;
    
    // Create JSON payload
    char payload[256];
    snprintf(payload, sizeof(payload),
        "{\"type\":\"%s\",\"details\":\"%s\",\"boot\":%d,\"alarms\":%d,\"ip\":\"%s\"}",
        alarmType, details, bootCount, alarmCount, WiFi.localIP().toString().c_str()
    );
    
    // Publish alarm
    if (mqtt.publish(MQTT_TOPIC_ALARM, payload, true)) {
        Serial.printf("Alarm sent: %s\n", payload);
    } else {
        Serial.println("Failed to send alarm!");
    }
    
    mqtt.disconnect();
    WiFi.disconnect(true);
}

/**
 * Send periodic heartbeat/status
 */
void sendHeartbeat() {
    if (!connectWiFi()) return;
    if (!connectMQTT()) return;
    
    char payload[128];
    snprintf(payload, sizeof(payload),
        "{\"status\":\"online\",\"boot\":%d,\"alarms\":%d,\"battery\":%d}",
        bootCount, alarmCount, analogRead(35)  // Battery level on ADC
    );
    
    mqtt.publish(MQTT_TOPIC_STATUS, payload, true);
    Serial.printf("Heartbeat sent: %s\n", payload);
    
    mqtt.disconnect();
    WiFi.disconnect(true);
}

/**
 * Configure deep sleep wake-up sources
 */
void configureDeepSleep() {
    // Configure EXT1 wake-up: wake on ANY pin going HIGH
    uint64_t ext1Mask = 0;
    ext1Mask |= (1ULL << PIN_VIBRATION);
    ext1Mask |= (1ULL << PIN_POWER_DETECT);
    ext1Mask |= (1ULL << PIN_DOOR_CONTACT);
    
    esp_sleep_enable_ext1_wakeup(ext1Mask, ESP_EXT1_WAKEUP_ANY_HIGH);
    
    // Configure internal pull-downs (sensors should pull HIGH on trigger)
    rtc_gpio_pulldown_en(PIN_VIBRATION);
    rtc_gpio_pulldown_en(PIN_POWER_DETECT);
    rtc_gpio_pulldown_en(PIN_DOOR_CONTACT);
    rtc_gpio_pullup_dis(PIN_VIBRATION);
    rtc_gpio_pullup_dis(PIN_POWER_DETECT);
    rtc_gpio_pullup_dis(PIN_DOOR_CONTACT);
    
    // Configure timer wake-up for periodic heartbeat
    esp_sleep_enable_timer_wakeup(HEARTBEAT_INTERVAL_US);
    
    Serial.println("Deep sleep configured:");
    Serial.println("  - EXT1: Vibration, Power, Door sensors");
    Serial.println("  - Timer: 6 hour heartbeat");
}

/**
 * Enter deep sleep mode
 */
void enterDeepSleep() {
    Serial.println("Entering deep sleep...\n");
    Serial.flush();
    
    // Turn off LED
    digitalWrite(PIN_STATUS_LED, LOW);
    
    // Enter deep sleep
    esp_deep_sleep_start();
}

// ============== MAIN ==============

void setup() {
    Serial.begin(115200);
    delay(100);
    
    bootCount++;
    
    // Status LED
    pinMode(PIN_STATUS_LED, OUTPUT);
    digitalWrite(PIN_STATUS_LED, HIGH);
    
    Serial.println("\n========================================");
    Serial.println("  ESP32-POE-ISO-IND ALARM SYSTEM");
    Serial.println("========================================");
    Serial.printf("Boot count: %d\n", bootCount);
    Serial.printf("Alarm count: %d\n", alarmCount);
    Serial.printf("Wake-up reason: %s\n", getWakeupReason());
    
    // Check wake-up cause
    esp_sleep_wakeup_cause_t wakeupCause = esp_sleep_get_wakeup_cause();
    
    switch (wakeupCause) {
        case ESP_SLEEP_WAKEUP_EXT1: {
            // Sensor triggered - ALARM!
            alarmCount++;
            String triggeredPins = getTriggeredPins();
            Serial.printf("!!! ALARM TRIGGERED by: %s\n", triggeredPins.c_str());
            
            // Determine alarm type
            uint64_t bits = esp_sleep_get_ext1_wakeup_status();
            if (bits & (1ULL << PIN_VIBRATION)) {
                sendAlarm("MOVEMENT", "Machine was moved or vibration detected");
            }
            if (bits & (1ULL << PIN_POWER_DETECT)) {
                sendAlarm("UNAUTHORIZED_START", "Machine power was turned on");
            }
            if (bits & (1ULL << PIN_DOOR_CONTACT)) {
                sendAlarm("DOOR_OPEN", "Door or access panel was opened");
            }
            break;
        }
        
        case ESP_SLEEP_WAKEUP_TIMER:
            // Periodic heartbeat
            Serial.println("Timer wake-up - sending heartbeat");
            sendHeartbeat();
            break;
        
        default:
            // First boot or reset
            Serial.println("Initial boot - system starting");
            sendAlarm("SYSTEM_START", "Alarm system initialized");
            break;
    }
    
    // Configure and enter deep sleep
    configureDeepSleep();
    enterDeepSleep();
}

void loop() {
    // Never reached - deep sleep restarts from setup()
}
```

### PlatformIO Configuration

```ini
; platformio.ini

[env:esp32-poe-iso]
platform = espressif32
board = esp32-poe-iso
framework = arduino
monitor_speed = 115200

lib_deps =
    knolleary/PubSubClient@^2.8
    
build_flags =
    -DCORE_DEBUG_LEVEL=3
    -DBOARD_HAS_PSRAM=0

; Upload via USB
upload_protocol = esptool
upload_port = /dev/ttyUSB0

; Or upload via OTA (after initial flash)
; upload_protocol = espota
; upload_port = 192.168.1.100
```

---

## MQTT Broker Options

### Option 1: External Broker (Recommended for Battery)

```
┌─────────────────┐         ┌─────────────────┐
│  ESP32-POE-ISO  │ ──────► │  MQTT Broker    │
│  (Deep Sleep)   │  WiFi/  │  (Mosquitto on  │
│                 │  Ethernet│  Raspberry Pi)  │
└─────────────────┘         └─────────────────┘
```

**Advantages:**
- ESP32 can deep sleep
- Broker always available
- Better reliability

### Option 2: ESP32 as Broker (PoE Powered Only)

```cpp
#include <WiFi.h>
#include <PicoMQTT.h>

PicoMQTT::Server mqttBroker;

void setup() {
    Serial.begin(115200);
    
    // Connect WiFi or use Ethernet
    WiFi.begin("SSID", "PASSWORD");
    while (WiFi.status() != WL_CONNECTED) delay(100);
    
    // Start MQTT broker on port 1883
    mqttBroker.begin();
    
    Serial.printf("MQTT Broker running at %s:1883\n", 
                  WiFi.localIP().toString().c_str());
}

void loop() {
    mqttBroker.loop();
}
```

**Limitations when ESP32 is broker:**
- Cannot use deep sleep (broker must be always on)
- Max ~5-10 simultaneous clients
- Limited to QoS 0/1
- No message persistence

---

## Wiring Diagrams

### Vibration Sensor (SW-420)

```
SW-420 Sensor          ESP32-POE-ISO
┌──────────────┐       ┌─────────────┐
│     VCC      │───────│    3.3V     │
│     GND      │───────│    GND      │
│     DO       │───────│   GPIO 33   │ (RTC GPIO)
└──────────────┘       └─────────────┘
```

### AC Power Detection (Optocoupler)

```
AC Mains (230V)      PC817 Optocoupler       ESP32-POE-ISO
                     ┌─────────────────┐
    L ───[100kΩ]─────│ 1 (Anode)       │
                     │                 │
    N ───────────────│ 2 (Cathode)     │
                     │                 │
         3.3V ──[10kΩ]─│ 4 (Collector) │────── GPIO 32
                     │                 │
         GND ────────│ 3 (Emitter)    │
                     └─────────────────┘

⚠️ WARNING: Working with AC mains is dangerous!
Use proper isolation and safety measures.
```

### Door/Window Contact (Reed Switch)

```
Reed Switch            ESP32-POE-ISO
┌──────────────┐       ┌─────────────┐
│     COM      │───────│   GPIO 34   │ (RTC GPIO)
│     NO       │───────│    3.3V     │
└──────────────┘       └─────────────┘

(Internal pull-down enabled in software)
```

---

## Advanced: ULP Coprocessor Monitoring

For continuous monitoring without waking the main CPU:

```cpp
#include "esp32/ulp.h"
#include "driver/rtc_io.h"
#include "soc/rtc_cntl_reg.h"

// ULP program to monitor ADC and wake on threshold
const ulp_insn_t ulp_program[] = {
    // Measure ADC
    I_ADC(R0, 0, 6),          // Read ADC1_CH6 (GPIO34)
    
    // Compare with threshold
    I_MOVI(R1, 2000),         // Threshold value
    I_SUBR(R2, R0, R1),       // R2 = R0 - R1
    M_BXF(1),                 // Branch if negative (below threshold)
    
    // Above threshold - wake up!
    I_WAKE(),
    I_HALT(),
    
    // Below threshold - sleep and repeat
    M_LABEL(1),
    I_HALT(),
};

void setupULP() {
    // Load ULP program
    size_t size = sizeof(ulp_program) / sizeof(ulp_insn_t);
    ulp_process_macros_and_load(0, ulp_program, &size);
    
    // Configure ADC for ULP
    adc1_config_channel_atten(ADC1_CHANNEL_6, ADC_ATTEN_DB_11);
    adc1_ulp_enable();
    
    // Set ULP wake-up period (100ms)
    ulp_set_wakeup_period(0, 100000);
    
    // Enable ULP wake-up
    esp_sleep_enable_ulp_wakeup();
    
    // Start ULP program
    ulp_run(0);
}
```

---

## Troubleshooting

### Common Issues

| Problem | Solution |
|---------|----------|
| Won't wake from deep sleep | Ensure using RTC GPIOs (0,2,4,12-15,25-27,32-39) |
| High deep sleep current | Check for floating pins, add pull-up/down resistors |
| WiFi won't connect after wake | Add small delay after wake, reinitialize WiFi |
| MQTT publish fails | Ensure broker is reachable, check credentials |
| Battery drains fast | Optimize wake time, reduce WiFi usage |

### Debug Deep Sleep

```cpp
void printWakeupStatus() {
    Serial.printf("Wake cause: %d\n", esp_sleep_get_wakeup_cause());
    Serial.printf("EXT1 status: 0x%llX\n", esp_sleep_get_ext1_wakeup_status());
    Serial.printf("Reset reason: %d\n", esp_reset_reason());
}
```

---

## Bill of Materials

| Component | Quantity | Price (approx.) |
|-----------|----------|-----------------|
| ESP32-POE-ISO-IND | 1 | €25 |
| LiPo Battery 1400mAh | 1 | €6 |
| SW-420 Vibration Sensor | 1 | €1 |
| PC817 Optocoupler | 1 | €0.20 |
| Reed Switch | 1 | €1 |
| Resistors (assorted) | 5 | €0.50 |
| Enclosure (BOX-ESP32-POE-ISO) | 1 | €8.50 |
| **Total** | | **~€42** |

---

## Datasheets and Technical Documentation

### Microcontroller

| Component | Document | Direct Link |
|-----------|----------|-------------|
| **ESP32-POE-ISO** | Product Page | [Link](https://www.olimex.com/Products/IoT/ESP32/ESP32-POE-ISO/open-source-hardware) |
| **ESP32-POE-ISO** | Schematic (PDF) | [Link](https://github.com/OLIMEX/ESP32-POE-ISO/raw/master/HARDWARE/REV-J/ESP32-POE-ISO-Rev-J-schematic.pdf) |
| **ESP32-POE-ISO** | GitHub Repository | [Link](https://github.com/OLIMEX/ESP32-POE-ISO) |
| **ESP32-WROOM-32** | Datasheet (Espressif) | [Link](https://www.espressif.com/sites/default/files/documentation/esp32-wroom-32_datasheet_en.pdf) |
| **ESP32** | Technical Reference Manual | [Link](https://www.espressif.com/sites/default/files/documentation/esp32_technical_reference_manual_en.pdf) |
| **ESP-IDF** | Sleep Modes Documentation | [Link](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/system/sleep_modes.html) |
| **ESP-IDF** | Deep Sleep Example | [Link](https://github.com/espressif/esp-idf/tree/master/examples/system/deep_sleep) |

### Sensors

| Component | Document | Direct Link |
|-----------|----------|-------------|
| **SW-420** | Vibration Sensor Info | [Link](https://components101.com/sensors/sw-420-vibration-sensor-module) |
| **ADXL345** | Datasheet (Analog Devices) | [Link](https://www.analog.com/media/en/technical-documentation/data-sheets/ADXL345.pdf) |
| **MPU6050** | Datasheet (TDK InvenSense) | [Link](https://invensense.tdk.com/products/motion-tracking/6-axis/mpu-6050/) |

---

## Purchase Sources with Direct Links

### ESP32-POE-ISO Board

| Shop | Product | Direct Link |
|------|---------|-------------|
| **Olimex** | ESP32-POE-ISO (Original) | [Link](https://www.olimex.com/Products/IoT/ESP32/ESP32-POE-ISO/open-source-hardware) |
| **Olimex** | ESP32-POE-ISO-IND (Industrial) | [Link](https://www.olimex.com/Products/IoT/ESP32/ESP32-POE-ISO/) |
| **Mouser** | ESP32-POE-ISO | [Link](https://www.mouser.de/c/?q=ESP32-POE-ISO) |
| **TME** | ESP32-POE-ISO | [Link](https://www.tme.eu/de/katalog/?search=ESP32-POE-ISO) |

### Batteries

| Shop | Product | Direct Link |
|------|---------|-------------|
| **Olimex** | LiPo 1400mAh (for ESP32-POE) | [Link](https://www.olimex.com/Products/Power/BATTERY-LIPO1400mAh/) |
| **Amazon.de** | LiPo 3.7V 1000-2000mAh | [Link](https://www.amazon.de/s?k=LiPo+3.7V+1400mAh+JST) |
| **AliExpress** | LiPo JST Connector | [Link](https://de.aliexpress.com/w/wholesale-lipo-3.7v-1400mah-jst.html) |

### Vibration/Motion Sensors

| Shop | Product | Direct Link |
|------|---------|-------------|
| **Amazon.de** | SW-420 Vibration Sensor | [Link](https://www.amazon.de/s?k=SW-420+Vibration+Sensor) |
| **AliExpress** | SW-420 Module | [Link](https://de.aliexpress.com/w/wholesale-SW-420-vibration.html) |
| **Amazon.de** | ADXL345 Accelerometer | [Link](https://www.amazon.de/s?k=ADXL345+Modul) |
| **AliExpress** | ADXL345 Module | [Link](https://de.aliexpress.com/w/wholesale-ADXL345-module.html) |
| **Amazon.de** | MPU6050 Module | [Link](https://www.amazon.de/s?k=MPU6050+Modul) |

### Enclosures

| Shop | Product | Direct Link |
|------|---------|-------------|
| **Olimex** | BOX-ESP32-POE-ISO | [Link](https://www.olimex.com/Products/IoT/ESP32/BOX-ESP32-POE-ISO/) |
| **Amazon.de** | Waterproof Junction Box | [Link](https://www.amazon.de/s?k=IP65+Abzweigdose+100x100) |

---

## License

This documentation is provided under MIT License. Hardware designs reference OLIMEX open-source hardware (CERN OSH License v1.2).
