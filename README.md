![SmartCold Guard — completed ESP32-S3 prototype and live monitoring dashboard](assets/smartcold-guard-prototype.jpg)

# SmartCold Guard

**IoT-Based Cold-Storage Monitoring and Security System**  
An ESP32-S3 university prototype for environmental monitoring, access auditing, local alarms, offline record buffering, and cloud-based visualization.

**[Live web dashboard](https://smartcold-guard.onrender.com/dashboard)** · **Platform:** ESP32-S3 / Node.js / Render / Supabase / Blynk · **Status:** Working demonstration prototype

> **Project scope:** SmartCold Guard is an educational prototype, not a certified refrigerator-monitoring, pharmaceutical cold-chain, or physical access-control product. The enclosure has **no motorized movement or automated lock**.

## Overview

SmartCold Guard monitors the conditions and security of a storage enclosure using temperature, humidity, distance, light, RFID, and GPS data. The **ESP32-S3** evaluates alarm conditions locally, displays RFID authorization results on an OLED, and operates a passive buzzer through a transistor driver.

Records are buffered on-device using **LittleFS** and sent over certificate-verified HTTPS to a **Node.js/Express** backend hosted on **Render**. The backend saves events to **Supabase PostgreSQL**, pushes new records to the browser using **Server-Sent Events (SSE)**, and updates **Blynk IoT** datastreams and notification events.

The browser dashboard displays current readings, temperature/humidity history, RFID activity, alarms, and GPS location when available. Local alarms can operate independently of the cloud connection.

### What the prototype does

| Capability | Behavior |
|---|---|
| Temperature and humidity | Logs DHT22 measurements; provides history charts |
| High-temperature alarm | When temperature is **above 23.5°C**, activates the buzzer and records a `high_temp` event |
| Unauthorized opening | When **distance > 30 cm OR LDR > 350**, without a valid authorized RFID session, activates a security alarm |
| RFID authorization | Displays **AUTHORIZED** / **UNAUTHORIZED** on the OLED and records every scanned UID |
| Access audit | Records RFID result, event time, and current GPS coordinates when a valid fix exists |
| Mobile monitoring | Sends Blynk datastream values and alert events via the backend |
| Live web updates | Uses SSE to show newly accepted cloud records without a fixed browser refresh delay |
| Network interruption | Keeps pending records in a finite LittleFS queue and retries uploads |

The **23.5°C**, **30 cm**, and **350** thresholds are configured for the classroom demonstration; they are **not clinical storage limits**. Blynk push delivery remains subject to its service and phone notification settings.

## System Architecture

```mermaid
flowchart LR
  Sensors["DHT22 / HC-SR04 / LDR / RC522 / SIM28"] --> ESP["ESP32-S3"]
  ESP --> Local["OLED + buzzer"]
  ESP --> Store["LittleFS offline queue"]
  Store -->|"HTTPS + device token"| API["Node.js / Express on Render"]
  API --> DB[("Supabase · device_records")]
  API -->|"SSE"| Web["Web dashboard"]
  API -->|"Datastreams + events"| Blynk["Blynk Cloud"]
  Blynk --> Phone["Blynk mobile app"]
```

### Software components

| Layer | Implementation | Responsibility |
|---|---|---|
| Embedded controller | ESP32-S3 / Arduino C++ | Sampling, RFID decisions, alarm rules, OLED, buzzer |
| Local persistence | LittleFS + NVS/Preferences | Pending event queue and persistent sequence IDs |
| Transport | Wi-Fi / verified HTTPS | Authenticated uploads and acknowledgements |
| Backend | Node.js / Express on Render | Validate records, persist them, publish live updates, relay notifications |
| Database | Supabase PostgreSQL | Auditable sensor/RFID/door/alarm history |
| Web interface | HTML / JavaScript / SSE | Live status, trend charts, access records, and GPS visualization |
| Mobile interface | Blynk IoT | Monitoring widgets and push-event notifications |

## Hardware and Wiring

| Component | ESP32-S3 connection | Notes |
|---|---|---|
| DHT22 | GPIO4 | Temperature and humidity |
| HC-SR04 | TRIG → GPIO5, ECHO → GPIO6 | **1 kΩ / 2 kΩ divider** on the 5 V ECHO signal |
| LDR | GPIO1 | 3.3 V voltage divider with 10 kΩ resistor to GND |
| RC522 RFID | SS GPIO10, MOSI GPIO11, SCK GPIO12, MISO GPIO13, RST GPIO14 | SPI; 3.3 V supply |
| Grove SIM28 GPS | GPS TX → GPIO17, GPS RX ← GPIO16 | UART at configured baud rate; external antenna |
| SSD1306 OLED | SDA GPIO8, SCL GPIO9 | I²C configuration; 3.3 V |
| Passive buzzer | GPIO2 → resistor / PN2222A driver | **Do not power directly from GPIO**; verify driver and buzzer ratings |

**Hardware caution:** Disconnect power before rewiring. The HC-SR04 ECHO output must not be connected directly to an ESP32-S3 input. Check your transistor's manufacturer-specific pinout and the buzzer supply/current rating before reproducing the alarm circuit.

## Alarm and Authorization Logic

The **door** and **light** measurements are independent. A door can open in darkness, or unexpected light can reach the sensor while the distance still indicates a closed door.

```bash
# Demonstration thresholds and rules (conceptual pseudocode)
temperature_alarm = temperature_c > 23.5
door_open         = valid_distance && distance_cm > 30
light_detected    = ldr_raw > 350
security_alarm    = (door_open || light_detected) && !access_granted
buzzer_active     = temperature_alarm || security_alarm || storage_fault
```

A recognized RFID card grants a **60-second window to begin opening**. When an authorized opening begins, its authorization remains active until the door is detected closed. An unauthorized RFID scan is still recorded but does not grant access. Temperature alarms remain active regardless of RFID status.

| Scenario | Security alarm |
|---|---|
| Closed door, low light, no authorization | OFF |
| Open door, low light, no authorization | ON |
| Closed door, unexpected light, no authorization | ON |
| Open door, high light, no authorization | ON |
| Authorized opening with valid access session | OFF |

> **Firmware version warning:** An earlier integrated firmware archive required **distance AND light**. The final demonstrated security logic requires **distance OR light**, independently of temperature. Confirm the current firmware implements the rule above before deploying.

## Data Flow and Offline Synchronization

```mermaid
sequenceDiagram
  participant E as ESP32-S3
  participant L as LittleFS
  participant R as Render API
  participant S as Supabase
  participant U as Web dashboard / Blynk
  E->>L: Create record + unique event ID
  loop Until acknowledged
    E->>R: POST /api/record (HTTPS)
    R->>S: Validate and insert (or match duplicate)
    S-->>R: Database result
    R-->>E: ACK with matching event ID
  end
  E->>L: Remove acknowledged pending record
  R-->>U: Live update / notification event
```

The cloud database uses **`public.device_records`** as the main history table. It includes `device_id`, `event_id`, `sequence`, `record_type`, `occurred_at`, `received_at`, a JSONB `payload`, and notification-tracking fields. Record types include `sensor`, `rfid`, `door`, and `alarm`.

- The JSONB `payload` contains detailed measurements and event-specific fields.
- A unique event ID supports idempotent retries so accepted records are not duplicated by reconnection.
- **UTC** timestamps are stored for auditing; the dashboard displays **Europe/Helsinki** local time.
- GPS latitude/longitude are `null` when there is no valid current satellite fix.
- Local LittleFS storage is **finite**, not a guarantee of unlimited or perfectly lossless recording. Flash faults, full storage, or power interruption may affect data preservation.

## Team Contributions

| Team member | Contribution |
|---|---|
| **Md Anwar Hossen** | Backend development and database design |
| **Md Parvez Alam** | Frontend development and dashboard interface |
| **Talal Khan** | Hardware integration and sensor wiring |
| **Md Tariqul Islam** | Report writing and project management |

## Project Structure

The following is the expected layout for the integrated source. Actual paths may differ if the project has been reorganized:

```bash
IoT_project_2/
├── README.md
├── assets/
│   └── smartcold-guard-prototype.jpg
├── server.js
├── dashboard.html
├── rules.js
├── package.json
├── schema_upgrade.sql
├── tests/
│   └── rules.test.js
├── .gitignore
└── SmartColdGuard_Final/
    └── SmartColdGuard_Final.ino
```

**Do not commit live credentials** in the `.ino`, `.env`, `.env.example`, logs, or password files. Keep the GitHub version of the firmware free of real Wi-Fi passwords and device tokens.

## Getting Started

### 1. Prerequisites

- ESP32-S3, wired sensors, OLED, and a suitable transistor-driven buzzer circuit.
- **Arduino IDE 2.x**, Espressif ESP32 board package compatible with `useBuiltinCACertBundle()`, and required Arduino libraries.
- **Node.js 20+**, npm, and Git.
- Supabase project, Render web service, Blynk account/device, and Wi-Fi access.

**Arduino libraries:** Adafruit DHT sensor library, Adafruit Unified Sensor, MFRC522, TinyGPSPlus, U8g2, and ArduinoJson 7. The firmware uses the ESP32 core's **built-in certificate bundle**, not the earlier external certificate-bundle approach.

### 2. Create the Supabase schema

Run the repository's `schema_upgrade.sql` using **Supabase → SQL Editor**. Then confirm the table exists:

```bash
SELECT to_regclass('public.device_records') AS table_name;
```

Retain earlier `sensor_readings` and `rfid_events` tables if you need their historical records or legacy endpoint compatibility.

### 3. Configure the backend locally

Create a private `.env` in the repository root and populate it with **your own values**:

```bash
NODE_ENV=development
PORT=3000
SUPABASE_URL=https://YOUR_PROJECT.supabase.co
SUPABASE_SECRET_KEY=YOUR_ROTATED_SERVER_SIDE_SECRET
DEVICE_TOKEN=YOUR_PRIVATE_RANDOM_DEVICE_TOKEN
DEVICE_ID=esp32-s3-01
DASHBOARD_USERNAME=demo
DASHBOARD_PASSWORD=YOUR_STRONG_PASSWORD
BLYNK_AUTH_TOKEN=YOUR_PRIVATE_BLYNK_DEVICE_TOKEN
BLYNK_HOST=blynk.cloud
BLYNK_UPDATE_INTERVAL_MS=15000
```

Install dependencies, run the existing test suite, and start the backend:

```bash
npm install
npm test
npm start
```

Open `http://localhost:3000/api/status` for status and `http://localhost:3000/dashboard` for the password-protected interface. A `blynkConfigured: true` flag means a token exists in the environment, **not** that push notifications have been delivered.

### 4. Deploy Node.js to Render

1. Push the **secret-free** project to your GitHub repository.
2. Connect a Render **Web Service** to the repository. Use `npm install` as the build command and `npm start` as the start command.
3. Set the Supabase, device, dashboard and Blynk credentials under **Render → Environment**. Do not store them in GitHub.
4. Deploy and verify the status and dashboard routes:

```bash
https://smartcold-guard.onrender.com/api/status
https://smartcold-guard.onrender.com/dashboard
```

### 5. Configure Blynk IoT

Create a **SmartCold Guard** Blynk template and device. Assign its virtual datastreams as follows:

| Pin | Value | Type |
|---|---|---|
| V0 | Temperature (°C) | Double |
| V1 | Humidity (%) | Double |
| V2 | Distance (cm) | Double |
| V3 | LDR raw | Integer |
| V4 | Access grant state | String |
| V5 | Temperature alarm | Integer (0/1) |
| V6 | Security alarm | Integer (0/1) |
| V7 | GPS latitude | Double |
| V8 | GPS longitude | Double |
| V9 | Buzzer active | Integer (0/1) |
| V10 | GPS fix | Integer (0/1) |

Create critical event codes **`high_temp`** and **`unauthorized_open`**, enable push notifications to the device owner, and configure limits as appropriate. Create widgets separately in the Blynk **mobile template dashboard**; datastreams alone do not create a phone layout. Store the *Device Auth Token* only on the Render server.

### 6. Build and upload the firmware

1. Open the **latest patched** ESP32 firmware locally in Arduino IDE.
2. Set Wi-Fi credentials, the Render `DEVICE_TOKEN`, and the authorized RFID UID list privately.
3. Choose **ESP32S3 Dev Module**, **USB CDC On Boot: Enabled**, the correct COM port, and a suitable **app + SPIFFS/LittleFS partition**.
4. **Verify** compilation, then upload. Keep **Erase All Flash Before Sketch Upload: Disabled** when offline records may exist.
5. Open Serial Monitor at **115200 baud**. Confirm LittleFS mounts and that records receive an ID-matched cloud acknowledgement.

If LittleFS fails to mount, **do not blindly format**. Formatting can destroy pending offline records. Only initialize an empty filesystem after establishing that no saved records must be recovered.

### 7. Verify the end-to-end system

- Confirm temperature/humidity, ultrasonic distance and LDR values in Serial Monitor and the web dashboard.
- Scan an authorized and unauthorized RFID card; verify OLED messages and audit records.
- Test both unauthorized-security cases: **open door in darkness** and **unexpected light while closed**.
- Exceed the **23.5°C demonstration threshold** and verify the local buzzer and recorded alarm.
- Confirm Blynk's event timeline and mobile push notifications separately from backend API acceptance.
- Disconnect Wi-Fi, generate records, reconnect, and compare queued versus received record IDs to check replay.
- Verify an authenticated `/api/live` SSE connection and the temperature/humidity history graphs.

## Testing and Evidence

The following results were reported during development; they are **not a substitute for a fresh test of the latest deployed revision**.

| Test / observation | Evidence | Status |
|---|---|---|
| Backend validation tests | Eight unit tests reported passed | Previously passed |
| ESP32-S3 firmware compile | 1,215,816 / 1,310,720 bytes program; 50,424 / 327,680 bytes RAM | Previously compiled |
| LDR | 1,802 bright versus 392 dark | Previously measured |
| Ultrasonic sensing | Approximately 28.1–28.5 cm with door closed; fixed target stable | Previously measured |
| SIM28 GPS | Valid fix with four satellites; coordinates observed in Supabase | Previously verified |
| HTTPS to Render | HTTP 200 and `Cloud saved and ACKed` messages | Previously verified |
| Supabase | `device_records` table present and receiving records | Previously verified |
| LittleFS | First-boot mount failure recovered after initialization | Recovery reported |
| Blynk | Device/datastreams/events configured; notifications sometimes limited | Configuration confirmed; reliability not established |
| SSE | Live endpoint and updated dashboard implemented | End-to-end latency not measured |

**Outstanding validation:** quantified dashboard/Blynk latency, forced offline/replay count reconciliation, bad-token rejection, unauthorized browser access, and repeated end-to-end alarm regression tests. Collect and redact actual screenshots/logs before reporting these tests as passed.

## Security and Known Limitations

- All device uploads use HTTPS verification and a private device token. The dashboard and read/live API are protected by HTTP Basic Authentication.
- Supabase and Blynk secrets belong in **Render environment variables**, not client-side source or version control. **Rotate any previously exposed credentials.**
- RFID UID allowlisting is appropriate for this classroom demonstration, **not** a production-grade authentication system. Some UIDs can be cloned.
- A security alarm does **not** physically lock the enclosure; the prototype has no motor or actuator.
- Indoor GPS fixes are not guaranteed; missing coordinates should remain `null`.
- Offline retention is constrained by flash capacity and power integrity. A filesystem failure can activate the local storage-fault alarm.
- Blynk may apply notification frequency limits, and Render/cloud/network availability can delay remote updates.
- Live SSE updates occur after records are accepted in Supabase; the sensor sampling interval is approximately five seconds, not continuously streaming subsecond readings.

## Conclusions and Future Improvements

SmartCold Guard brings together local environmental sensing, independent access/security alerts, cloud event history, browser live updates, and mobile notifications. The prototype demonstrates how an ESP32-S3 can continue making local decisions during a connectivity interruption while buffering cloud records for later retry.

Possible improvements include a higher-capacity storage medium, a battery-backed real-time clock for timestamps after an offline cold start, stronger RFID authentication, systematic alert reliability testing, and measured end-to-end latency.

## References

- [Render: Deploy a Node/Express application](https://render.com/docs/deploy-node-express-app)
- [Render: Environment variables](https://render.com/docs/configure-environment-variables)
- [Supabase: Securing API access](https://supabase.com/docs/guides/api/securing-your-api)
- [Blynk: Datastreams](https://docs.blynk.io/en/blynk.console/devices/device-profile/developer-tools/datastreams)
- [Blynk: Event notification settings](https://docs.blynk.io/en/blynk.console/templates/events/events-notification-settings)
- [MDN: Server-Sent Events / EventSource](https://developer.mozilla.org/en-US/docs/Web/API/EventSource)
