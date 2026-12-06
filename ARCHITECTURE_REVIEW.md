# HumiView — Independent Architecture Review & Technical Validation

**Author:** Principal Software Architect & Technical Reviewer  
**Role:** Independent Architectural Validator  
**Status:** Validated Technical Baseline — Ready for Development Approval  
**Repository Inspected:** `d:\HumiView-Mobile-App`  
**No Source Code Modified:** Verification and design audit only  

---

## 1. VERIFIED FACTS (EVIDENCE FROM CODEBASE)

Through direct static analysis of the Flutter application source files, the following facts are established:

### 1.1 Frontend Structure and Runtime Dependencies
1. **Entry Point & State Layer:**
   - [main.dart](file:///d:/HumiView-Mobile-App/lib/main.dart) registers a top-level `MultiProvider` injecting:
     - `AuthProvider` (ChangeNotifier)
     - `PatientProvider` (ChangeNotifier)
     - `ThemeProvider` (ChangeNotifier)
     - `AlertProvider` (ProxyProvider dependent on `PatientProvider`)
     - `MonitoringProvider` (ProxyProvider dependent on `PatientProvider`)
2. **Navigation & Routing:**
   - [app_router.dart](file:///d:/HumiView-Mobile-App/lib/navigation/app_router.dart) defines a `GoRouter` with `initialLocation: '/splash'` and redirect guard listening to `AuthProvider.isAuthenticated`.
   - Routes: `/splash`, `/login`, shell routes (`/dashboard`, `/alerts`, `/analytics`, `/profile`), and detail routes (`/monitoring/:id`, `/heater/:id`, `/history/:id`, `/notifications`, `/add-patient`).
3. **HTTP Client Infrastructure:**
   - Base URL is defined in [api_constants.dart](file:///d:/HumiView-Mobile-App/lib/core/constants/api_constants.dart):
     ```dart
     static const String baseUrl = 'http://192.168.1.74:8080';
     static const String patientsEndpoint = '/patients';
     static const String sensorEndpoint = '/sensor';
     static const String alertsEndpoint = '/alerts';
     static const Duration connectionTimeout = Duration(seconds: 10);
     ```
   - All network calls are executed via the standard Dart `http` package with explicit 10-second connection timeouts.

### 1.2 Verification of Existing Backend Code
- **Repository Backend Presence:** **ZERO lines of backend code exist in this repository.**
- The workspace contains only the Flutter client (`android`, `ios`, `linux`, `macos`, `web`, `windows`, `lib`, `assets`).
- There is no running backend, no committed Java/Spring Boot files, no database schema, and no docker compose environment.
- Therefore, **all backend endpoints currently called by Flutter fail with `SocketException`** unless an external server is running.

---

## 2. INCORRECT OR UNSUPPORTED ASSUMPTIONS IN THE INITIAL REPORT

A critical re-evaluation of the initial technical blueprint revealed several premature optimizations and unsupported assumptions that must be rectified:

| Initial Assumption | Critical Review / Flaw Identified | Corrected Architectural Decision |
|---|---|---|
| **Classified endpoints as "Existing"** | Labeled endpoints like `/patients`, `/sensor`, and `/alerts` as "Existing". This gave the false impression that a backend was already partially built. | **Fact:** There is no existing backend. These are **Frontend-Expected Endpoints** that must be constructed from scratch in Spring Boot. |
| **Premature PostgreSQL Table Partitioning** | Proposed monthly declarative partitioning (`sensor_readings_2026_11`, etc.) for the MVP. | **Correction:** Unnecessary operational overhead for an MVP with 5–20 beds. Standard B-tree indexed table easily supports up to 20–50 million rows before partitioning is required. |
| **BRIN Indexing for Real-Time Polling** | Proposed BRIN index on `sensor_readings(recorded_at)`. | **Correction:** BRIN indexes are designed for large sequential table scans (analytics), not high-frequency `LIMIT 1` point lookups every 3 seconds. A composite B-tree `(patient_id, recorded_at DESC)` is vastly superior. |
| **Unverified Heater Command Success** | Assumed heater toggles in Flutter can simply call `PUT /devices/{id}/heater` and return `200 OK`. | **Correction:** Violates IoT safety. A heater command cannot be reported as successful to a clinician until the physical ESP32 device has acknowledged receipt and executed state transition. |
| **Autonomous Clinical Decision Making** | Ambiguity regarding whether the backend should autonomously adjust heater temperatures or thresholds. | **Correction:** The system must **never** perform autonomous clinical intervention. It only executes clinician-approved condensation prevention within strict hardware-enforced limits. |
| **Serverless Deployment Compatibility** | Mentioned serverless container engines without detailing connection trade-offs. | **Correction:** Serverless containers (like GCP Cloud Run) spin to zero, breaking long-lived connections and introducing 5–15s cold starts incompatible with 3-second medical polling. |

---

## 3. VERIFIED API SPECIFICATION (FRONTEND EXPECTATIONS VS BACKEND TO BUILD)

The 3 Flutter service classes make a total of **10 distinct HTTP requests**. These represent the **contract requirements** that the Spring Boot backend must implement.

### 3.1 Strict Classification Matrix

* **Category A:** Implemented in Flutter Client (Source Code Verified).
* **Category B:** Independently Verified Backend Endpoints (Currently **None** exist in the repository).
* **Category C:** Backend Endpoints That Must Be Implemented in Spring Boot.

```
+-----------------------------------------------------------------------------------------------------------------+
|                                          API REQUIREMENTS MATRIX                                                |
+----+----------------------------+--------+--------------------+-----------------------+------------+------------+
| #  | Endpoint                   | Method | Flutter Service    | Request/Response Body | Category A | Category C |
+----+----------------------------+--------+--------------------+-----------------------+------------+------------+
| 1  | `/patients`                | GET    | PatientApiService  | Res: List<Patient>    | Implemented| Must Build |
| 2  | `/patients`                | POST   | PatientApiService  | Req/Res: Patient      | Implemented| Must Build |
| 3  | `/patients/{id}`           | PUT    | PatientApiService  | Req/Res: Patient      | Implemented| Must Build |
| 4  | `/sensor`                  | GET    | SensorApiService   | Res: List<SensorRead> | Implemented| Must Build |
| 5  | `/sensor`                  | POST   | SensorApiService   | Req/Res: SensorRead   | Implemented| Must Build |
| 6  | `/sensor/latest/{patientId}`| GET   | SensorApiService   | Res: SensorRead / null| Implemented| Must Build |
| 7  | `/sensor/history/{patientId}`| GET  | SensorApiService   | Res: List<SensorRead> | Implemented| Must Build |
| 8  | `/alerts`                  | GET    | AlertApiService    | Res: List<Alert>      | Implemented| Must Build |
| 9  | `/alerts/patient/{patientId}`| GET  | AlertApiService    | Res: List<Alert>      | Implemented| Must Build |
| 10 | `/alerts/update`           | PUT    | AlertApiService    | Req/Res: Alert        | Implemented| Must Build |
| 11 | `/alerts/{alertId}`        | DELETE | AlertApiService    | Res: Empty (200/204)  | Implemented| Must Build |
| 12 | `/auth/login`              | POST   | AuthProvider (New) | Req/Res: AuthToken    | UI-Only    | Must Build |
| 13 | `/devices/{id}/heater`     | PUT    | HeaterScreen (New) | Req/Res: HeaterCmdAck | UI-Only    | Must Build |
| 14 | `/analytics/summary`       | GET    | AnalyticsScrn (New)| Res: AnalyticsSummary | Mock-Only  | Must Build |
+----+----------------------------+--------+--------------------+-----------------------+------------+------------+
```

### 3.2 Exact Serialization Analysis from Flutter Code

To prevent deserialization runtime crashes in Flutter, the Spring Boot JSON Jackson serializer must adhere to these verified schemas:

#### 1. Patient Entity Contract
* **Source:** [patient.dart](file:///d:/HumiView-Mobile-App/lib/data/models/patient.dart)
* **Serialization (`toJson`):**
  ```json
  {
    "patientName": "Arjun Sharma",
    "imageUrl": "https://...",
    "age": 45,
    "admissionDate": "2026-11-10",
    "roomNumber": "ICU-101",
    "deviceId": "ESP-A4F2",
    "status": "stable",
    "patientId": 1
  }
  ```
* **Deserialization (`fromJson`):**
  - Looks for `id` or `patientId` interchangeably: `json['id']?.toString() ?? json['patientId']?.toString() ?? ''`.
  - Parses `patientName` (defaults to `'Unknown'`).
  - Expects `admissionDate` as ISO-8601 string or `yyyy-MM-dd`.
  - Maps `status` string to enum: `'critical'`, `'warning'`, `'stable'`, `'offline'`.

#### 2. SensorReading Contract
* **Source:** [sensor_reading.dart](file:///d:/HumiView-Mobile-App/lib/data/models/sensor_reading.dart)
* **Serialization (`toJson`):**
  ```json
  {
    "temperature": 36.5,
    "relativeHumidity": 62.3,
    "absoluteHumidity": 14.2,
    "heaterStatus": 0,
    "timestamp": "2026-11-18T11:25:30.123456",
    "id": 105,
    "patientId": 1
  }
  ```
* **Critical Serialization Nuance:**
  - `timestamp.toIso8601String().replaceAll('Z', '')`: Flutter deliberately removes the `'Z'` suffix because the legacy setup expected a naive `LocalDateTime`.
  - `heaterStatus`: Must be an `Integer` (`0` for OFF, `1` for ON), not a boolean!
  - `signalStrength`: Hardcoded in `fromJson()` as `-50, // Not from DB`. The backend will now deliver real signal strength values.

#### 3. Alert Entity Contract
* **Source:** [alert.dart](file:///d:/HumiView-Mobile-App/lib/data/models/alert.dart)
* **Serialization (`toJson`):**
  ```json
  {
    "id": 101,
    "patientId": 3,
    "type": "General",
    "message": "Critical: Temperature exceeded 39.5°C threshold",
    "severity": "critical",
    "timestamp": "2026-11-18T11:20:00",
    "acknowledged": true
  }
  ```
* **Deserialization (`fromJson`):**
  - Expects `acknowledged` as boolean (`json['acknowledged'] == true`).
  - Maps `severity` to enum: `'critical'`, `'warning'`, `'info'`.
  - Sets `isRead = acknowledged`.

---

## 4. VALIDATED IOT COMMUNICATION ARCHITECTURE (ESP32-C3)

### 4.1 Evaluation of Communication Protocols for MVP

| Protocol | Hardware Overhead on ESP32 | Latency | Infrastructure Required | Command Delivery Reliability | MVP Suitability |
|---|---|---|---|---|---|
| **A. HTTP Telemetry POST + Command Response Piggybacking** | **Lowest** (standard HTTP client) | 1–2 sec | None (direct to Spring Boot) | High (guaranteed request-response cycle) | **Recommended for MVP** |
| **B. HTTP Command Polling** | High (frequent separate HTTP requests) | 2–5 sec | None | Medium | Suboptimal (wastes CPU/network) |
| **C. MQTT (Publish / Subscribe)** | Low (lightweight binary protocol) | < 50ms | Requires MQTT Broker (Mosquitto/EMQX) + Spring MQTT adapter | High (QoS 1, persistent sessions, LWT) | **Recommended for Phase 2** |
| **D. WebSockets (ESP32 to Backend)** | High (TCP stream + WS handshake maintenance on ESP32) | < 20ms | Low | Medium (susceptible to Wi-Fi drops) | Not recommended for ESP32 |

### 4.2 Recommended Architecture for MVP: HTTP with Piggybacked Command ACK

To achieve maximum reliability without introducing broker dependencies during the MVP phase, we use an **atomic telemetry-command cycle**:

```
ESP32-C3 (SHT85 + OLED)                                     Spring Boot Backend
       │                                                             │
       │─── 1. POST /sensor (Telemetry + Last Ack'd CommandId) ─────►│
       │                                                             │ (Saves reading)
       │                                                             │ (Checks pending commands)
       │◄── 2. 201 Created (HTTP Response containing Pending Cmd) ───│
       │                                                             │
   [Executes Command / Safety Check]                                 │
       │                                                             │
       │─── 3. POST /sensor (Next Telemetry + Confirmed Cmd ACK) ────►│
       │                                                             │ (Marks command CONFIRMED)
```

#### Protocol Details:
1. **Device Authentication:** Each ESP32 transmits a provisioned pre-shared key via header: `X-Device-Token: <SECRET_KEY>`.
2. **Device-to-Patient Assignment:** The ESP32 knows only its hardware identity (`deviceId: "ESP-A4F2"`). The backend maintains the relational binding `patients.device_id = devices.device_id`. If unassigned, the reading is logged to device history without patient linkage.
3. **Command Delivery & Acknowledgement Workflow:**
   - Flutter calls `PUT /devices/{id}/heater` with payload `{ "mode": "manual", "active": true }`.
   - Backend creates a record in `heater_commands` with `status: "PENDING_DELIVERY"`.
   - On the next 2-second telemetry POST from the ESP32, the backend attaches the command to the HTTP response:
     ```json
     {
       "status": "RECORDED",
       "pendingCommand": {
         "commandId": "cmd-8921",
         "targetState": "ON",
         "maxDurationSeconds": 20
       }
     }
     ```
   - ESP32 executes the command and echoes `"acknowledgedCommandId": "cmd-8921"` in its subsequent telemetry POST.
   - Backend transitions command status to `"CONFIRMED"`.
   - Flutter polls command status or receives confirmation; **the UI does not show success until confirmation is recorded.**
4. **Heartbeat & Offline Detection:**
   - Every telemetry POST updates `devices.last_seen = NOW()`.
   - A Spring Boot `@Scheduled(fixedRate = 10000)` background task checks for devices where `last_seen < NOW() - INTERVAL 15 SECONDS`.
   - If stale, the backend sets `devices.is_connected = false` and generates a `critical` alert: `"Device ESP-A4F2 disconnected — no telemetry for 15s"`.
5. **Deduplication & Reconnection Buffer:**
   - If Wi-Fi drops, the ESP32 buffers up to 256 readings in internal RAM/Flash with relative millisecond timestamps.
   - Upon reconnection, readings are transmitted in an array: `POST /sensor/batch`.
   - Backend enforces database constraint `UNIQUE(device_id, recorded_at)` (`ON CONFLICT DO NOTHING`) to eliminate duplicates.

---

## 5. HEATER HARDWARE SAFETY & FAIL-SAFE RULES

Because this system interfaces with a physical heating element in a respiratory circuit, cloud software alone must **never** be the single point of safety failure.

```
+─────────────────────────────────────────────────────────────────────────────────+
|                           HEATER SAFETY ARCHITECTURE                            |
+────────────────────────────────────────┬────────────────────────────────────────+
| FIRMWARE / HARDWARE (NON-NEGOTIABLE)   | BACKEND CLOUD (VALIDATION & AUDITING)  |
+────────────────────────────────────────┼────────────────────────────────────────+
| 1. Hard Thermal Cutoff at 41.0°C       | 1. Clinician Authorization Check (JWT) |
| 2. Max 30-Second Hardware Timer Watchdog| 2. Parameter Sanitization & Bounds    |
| 3. Sensor Fault Lockout (I2C/CRC Error)| 3. Command Delivery Tracking & Timeout |
| 4. Network Loss Fallback to Local Safe | 4. Full Audit Trail in `heater_logs`   |
| 5. Physical PTC Thermistor / Fuse Cut  | 5. Alarm Generation on Over-temp/Fail  |
+────────────────────────────────────────┴────────────────────────────────────────+
```

### 5.1 Firmware & Hardware Safety Rules (Must exist on ESP32)
1. **Absolute Temperature Limit:** If the SHT85 temperature reads $> 41.0^\circ\text{C}$, the firmware hardware driver **immediately drives the heater MOSFET gate LOW**, overriding any cloud command.
2. **Hardware Watchdog Timer:** The heater control circuit must utilize an RC circuit or hardware watchdog timer ensuring that regardless of firmware state or microcontroller freeze, the heating element cannot physically remain energized for longer than **30 contiguous seconds**.
3. **Sensor Disconnection Fail-Safe:** If I2C communication with the SHT85 fails or returns a CRC checksum error, the heater is immediately disengaged and locked until reboot.
4. **Offline Autonomy:** In the event of Wi-Fi disconnection, the device defaults to its pre-programmed `AUTO` cycle (condensation prevention active only if $\text{RH} > 80\%$ and $T < 38.0^\circ\text{C}$ for 20 seconds every 30 minutes).
5. **No Autonomous Clinical Prescription:** Neither the ESP32 nor the backend will autonomously adjust clinical targets (e.g. attempting to alter patient core body temperature). The heater's sole function is local condensation prevention in the respiratory limb.

### 5.2 Backend Safety Mechanisms
1. **Command Timeout:** Commands pending delivery expire after 10 seconds. If not picked up by the ESP32, the status transitions to `EXPIRED` and an alert is triggered.
2. **Audit Logging:** Every command dispatched, acknowledged, or timed out is permanently written to `heater_command_logs` with clinician ID, device ID, timestamp, and duration.

---

## 6. SIMPLIFIED INITIAL DATABASE DESIGN (POSTGRESQL MVP)

To avoid premature partitioning while guaranteeing ACID integrity and high-speed queries, the initial schema uses standard, highly optimized relational tables:

```mermaid
erDiagram
    users ||--o{ patients : "clinically oversees"
    devices ||--o| patients : "assigned to"
    devices ||--o{ sensor_readings : "transmits"
    patients ||--o{ sensor_readings : "owns"
    patients ||--o{ alerts : "triggers"
    devices ||--o{ heater_command_logs : "executes"
    devices ||--o| device_thresholds : "operates under"

    users {
        bigint id PK
        varchar email UK
        varchar password_hash
        varchar full_name
        varchar specialization
        varchar hospital
        varchar role
        timestamptz created_at
    }

    devices {
        varchar device_id PK "e.g. ESP-A4F2"
        varchar serial_number UK
        varchar firmware_version
        varchar connection_type "wifi / usb"
        boolean is_connected
        integer signal_strength "dBm"
        timestamptz last_seen
        varchar api_secret_key
        timestamptz created_at
    }

    patients {
        bigint id PK
        varchar patient_name
        text image_url
        integer age
        date admission_date
        varchar room_number
        varchar device_id FK UK
        varchar status "stable / warning / critical / offline"
        bigint doctor_id FK
        timestamptz created_at
        timestamptz updated_at
    }

    sensor_readings {
        bigserial id PK
        bigint patient_id FK
        varchar device_id FK
        double_precision temperature "°C"
        double_precision relative_humidity "%"
        double_precision absolute_humidity "g/m³"
        integer heater_status "0 or 1"
        integer signal_strength "dBm"
        timestamp recorded_at
    }

    alerts {
        bigserial id PK
        bigint patient_id FK
        varchar alert_type
        text message
        varchar severity "critical / warning / info"
        varchar status "open / acknowledged / dismissed"
        boolean acknowledged
        timestamp triggered_at
        timestamp resolved_at
    }

    device_thresholds {
        bigserial id PK
        varchar device_id FK UK
        double_precision temp_min
        double_precision temp_max
        double_precision rh_min
        double_precision rh_max
        double_precision ah_min
        double_precision ah_max
        integer heater_cycle_interval_sec
        integer heater_active_duration_sec
    }

    heater_command_logs {
        bigserial id PK
        varchar command_id UK
        varchar device_id FK
        bigint patient_id FK
        bigint requested_by_user_id FK
        varchar mode "auto / manual"
        boolean target_state
        integer duration_seconds
        varchar status "PENDING / DELIVERED / CONFIRMED / EXPIRED / FAILED"
        timestamp requested_at
        timestamp acknowledged_at
    }
```

### 6.1 Practical MVP DDL (No Partitioning Overhead)

```sql
-- 1. Users
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    email VARCHAR(150) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    full_name VARCHAR(100) NOT NULL,
    specialization VARCHAR(100) DEFAULT 'General Medicine',
    hospital VARCHAR(150) DEFAULT 'JIPMER, Puducherry',
    role VARCHAR(50) NOT NULL DEFAULT 'DOCTOR',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- 2. Devices
CREATE TABLE devices (
    device_id VARCHAR(50) PRIMARY KEY,
    serial_number VARCHAR(100) NOT NULL UNIQUE,
    firmware_version VARCHAR(20) DEFAULT '1.0.0',
    connection_type VARCHAR(20) DEFAULT 'wifi',
    is_connected BOOLEAN DEFAULT FALSE,
    signal_strength INTEGER DEFAULT -50,
    last_seen TIMESTAMP WITH TIME ZONE,
    api_secret_key VARCHAR(255),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- 3. Patients
CREATE TABLE patients (
    id BIGSERIAL PRIMARY KEY,
    patient_name VARCHAR(150) NOT NULL,
    image_url TEXT DEFAULT '',
    age INTEGER CHECK (age >= 0 AND age <= 130),
    admission_date DATE DEFAULT CURRENT_DATE,
    room_number VARCHAR(50) NOT NULL,
    device_id VARCHAR(50) UNIQUE REFERENCES devices(device_id) ON DELETE SET NULL,
    status VARCHAR(30) NOT NULL DEFAULT 'stable',
    doctor_id BIGINT REFERENCES users(id) ON DELETE SET NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- 4. Sensor Readings (Standard Table with Composite B-Tree Index)
CREATE TABLE sensor_readings (
    id BIGSERIAL PRIMARY KEY,
    patient_id BIGINT NOT NULL REFERENCES patients(id) ON DELETE CASCADE,
    device_id VARCHAR(50) REFERENCES devices(device_id) ON DELETE SET NULL,
    temperature DOUBLE PRECISION NOT NULL,
    relative_humidity DOUBLE PRECISION NOT NULL,
    absolute_humidity DOUBLE PRECISION NOT NULL,
    heater_status INTEGER NOT NULL DEFAULT 0,
    signal_strength INTEGER DEFAULT -50,
    recorded_at TIMESTAMP NOT NULL,
    CONSTRAINT uq_device_timestamp UNIQUE(device_id, recorded_at)
);

-- Indexes for sub-millisecond polling & history loading
CREATE INDEX idx_sensor_patient_time ON sensor_readings (patient_id, recorded_at DESC);
CREATE INDEX idx_sensor_device_time ON sensor_readings (device_id, recorded_at DESC);

-- 5. Alerts
CREATE TABLE alerts (
    id BIGSERIAL PRIMARY KEY,
    patient_id BIGINT NOT NULL REFERENCES patients(id) ON DELETE CASCADE,
    alert_type VARCHAR(50) NOT NULL DEFAULT 'General',
    message TEXT NOT NULL,
    severity VARCHAR(20) NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'open',
    acknowledged BOOLEAN NOT NULL DEFAULT FALSE,
    triggered_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    resolved_at TIMESTAMP
);

CREATE INDEX idx_alerts_patient_active ON alerts (patient_id, acknowledged, triggered_at DESC);
CREATE INDEX idx_alerts_global_active ON alerts (acknowledged, triggered_at DESC);

-- 6. Device Operating Thresholds
CREATE TABLE device_thresholds (
    id BIGSERIAL PRIMARY KEY,
    device_id VARCHAR(50) NOT NULL UNIQUE REFERENCES devices(device_id) ON DELETE CASCADE,
    temp_min DOUBLE PRECISION DEFAULT 35.0,
    temp_max DOUBLE PRECISION DEFAULT 39.0,
    rh_min DOUBLE PRECISION DEFAULT 30.0,
    rh_max DOUBLE PRECISION DEFAULT 85.0,
    ah_min DOUBLE PRECISION DEFAULT 10.0,
    ah_max DOUBLE PRECISION DEFAULT 30.0,
    heater_cycle_interval_sec INTEGER DEFAULT 1800,
    heater_active_duration_sec INTEGER DEFAULT 20
);

-- 7. Heater Command Delivery & Audit Logs
CREATE TABLE heater_command_logs (
    id BIGSERIAL PRIMARY KEY,
    command_id VARCHAR(64) NOT NULL UNIQUE,
    device_id VARCHAR(50) NOT NULL REFERENCES devices(device_id) ON DELETE CASCADE,
    patient_id BIGINT REFERENCES patients(id) ON DELETE SET NULL,
    requested_by_user_id BIGINT REFERENCES users(id),
    mode VARCHAR(20) NOT NULL,
    target_state BOOLEAN NOT NULL,
    duration_seconds INTEGER DEFAULT 20,
    status VARCHAR(30) NOT NULL DEFAULT 'PENDING_DELIVERY', -- PENDING_DELIVERY, CONFIRMED, EXPIRED, FAILED
    requested_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    acknowledged_at TIMESTAMP
);

CREATE INDEX idx_heater_cmd_pending ON heater_command_logs (device_id, status);
```

### 6.2 Future Scaling Path (Post-MVP)
When the active sensor reading count exceeds **20,000,000 rows** (or ward size exceeds 50 beds):
1. **TimescaleDB Extension:** Convert `sensor_readings` to a TimescaleDB hypertable (`SELECT create_hypertable('sensor_readings', 'recorded_at');`). This maintains standard SQL while automating chunk compression without application code modifications.
2. **Downsampled Continuous Aggregates:** Create automatic 1-minute and 1-hour rollup views for long-term clinical analytics.

---

## 7. BACKEND ARCHITECTURE & DEPENDENCY VALIDATION

### 7.1 Technology Stack & Versions
- **Language:** **Java 21 LTS**
  * *Justification:* Long-Term Support with native Virtual Threads (Project Loom) enabling lightweight handling of concurrent 3-second HTTP polling without thread pool starvation.
- **Framework:** **Spring Boot 3.3.x**
  * *Justification:* Modern Jakarta EE namespace, native GraalVM readiness, and native integration with Spring Security 6.
- **Build Tool:** **Maven**
  * *Justification:* Superior reproducibility in medical compliance environments, strict dependency lifecycle, and seamless Flyway plugin integration.

### 7.2 Dependency Justification Table

| Dependency Group & Artifact | Version | Architectural Purpose |
|---|---|---|
| `org.springframework.boot:spring-boot-starter-web` | 3.3.x | Embedded Tomcat 10, REST Controller annotations, JSON serialization via Jackson. |
| `org.springframework.boot:spring-boot-starter-data-jpa` | 3.3.x | Hibernate 6 ORM, `@Transactional` boundaries, JpaRepository query execution. |
| `org.postgresql:postgresql` | 42.7.x | High-performance JDBC driver for PostgreSQL. |
| `org.springframework.boot:spring-boot-starter-validation` | 3.3.x | Jakarta Validation (`@NotNull`, `@Size`, `@Min`, `@Max`) for incoming DTO validation. |
| `org.springframework.boot:spring-boot-starter-security` | 3.3.x | Security filter chain, BCrypt password hashing, authorization checks. |
| `io.jsonwebtoken:jjwt-api`, `jjwt-impl`, `jjwt-jackson` | 0.12.5 | Stateless JWT generation and token verification for clinician sessions. |
| `org.flywaydb:flyway-core`, `flyway-database-postgresql` | 10.x | Versioned, repeatable database migrations preventing manual DDL drift. |
| `org.springdoc:springdoc-openapi-starter-webmvc-ui` | 2.5.0 | Automated OpenAPI 3.0 documentation and interactive Swagger UI at `/swagger-ui.html`. |
| `org.springframework.boot:spring-boot-starter-actuator` | 3.3.x | Production health monitoring (`/actuator/health`) for container readiness checks. |
| `org.projectlombok:lombok` | 1.18.x | Reduces boilerplate code (Getters, Setters, Builders, Loggers). |

---

## 8. DEPLOYMENT ARCHITECTURE & COST/TRADE-OFF COMPARISON

The Flutter application is a mobile client connecting across local network or Internet to the backend.

### 8.1 Deployment Options Evaluation

| Option | Architecture | Monthly Cost | Cold Starts & Latency | IoT / Polling Compatibility | Overall Recommendation |
|---|---|---|---|---|---|
| **Option 1: Single-Node Linux VPS (Docker Compose)** | Ubuntu 24.04 VPS (Hetzner / DigitalOcean / EC2) running Docker Compose (Spring Boot + PostgreSQL + Nginx SSL) | **\$10 – \$20 / month** | **Zero cold starts.** Immediate sub-millisecond local network response. | **100% compatible.** Handles persistent polling, WebSockets, or MQTT with zero teardown. | **RECOMMENDED FOR MVP & HOSPITAL PILOT** |
| **Option 2: Serverless Containers (GCP Cloud Run / AWS Fargate)** | Managed container service + Managed Cloud SQL / Supabase PG | \$45 – \$120 / month | 5–15 sec cold starts unless minimum 1 instance is kept hot (increasing cost). | Poor for frequent polling unless always-on; expensive idle costs. | Not cost-effective for MVP |
| **Option 3: Managed PaaS (Railway / Render)** | Containerized Spring Boot + Managed Postgres | \$15 – \$35 / month | Minimal cold starts on paid tiers. | Good, but dependent on external PaaS routing and egress limits. | Viable secondary cloud option |

### 8.2 Recommended Deployment for HumiView (Hospital / Local Environment)
For an ICU monitoring application, **reliability and low latency take precedence over complex cloud scaling**:
1. **MVP / Pilot:** Deploy via Docker Compose on an on-premise hospital server (or local development machine / Linux VPS):
   - `spring-boot-app` container (Java 21).
   - `postgres` container with persistent volume.
   - `nginx` reverse proxy with SSL termination and CORS handling.
2. **Zero Internet Dependency:** The system can run entirely within an isolated hospital Wi-Fi subnet (e.g. `192.168.1.0/24`), protecting patient data from external leaks and operating even if hospital Internet goes down.

---

## 9. UNRESOLVED QUESTIONS REQUIRING USER INPUT

Before backend implementation code is generated, the user should clarify:

1. **Backend Location Preference:** Should the Spring Boot project be initialized inside a `backend/` subfolder of this repository, or in an independent companion repository?
2. **Authentication Enforcement for MVP:** Currently, the Flutter client's [AuthProvider.dart](file:///d:/HumiView-Mobile-App/lib/providers/auth_provider.dart) uses mock credentials. Should we enforce JWT Bearer tokens on all endpoints immediately, or allow open access during the initial local hardware testing phase?
3. **ESP32 Firmware Target:** Do you require an Arduino IDE sketch or an ESP-IDF C++ project for the ESP32-C3 firmware implementation?

---

## 10. FINAL IMPLEMENTATION SEQUENCE (PHASED EXECUTION)

```mermaid
flowchart TD
    S1["Step 1: Scaffold Spring Boot 3.3 Project Structure"] --> S2["Step 2: Add Flyway Migrations & Create Initial Tables"]
    S2 --> S3["Step 3: Implement JPA Entities & DTOs Matching Flutter Schema"]
    S3 --> S4["Step 4: Implement Repositories & Sensor Validation Engine"]
    S4 --> S5["Step 5: Implement REST Controllers (Patients, Sensor, Alerts)"]
    S5 --> S6["Step 6: Implement Heater Safety Workflow & Command ACK Engine"]
    S6 --> S7["Step 7: Automated Postman & Contract Testing"]
    S7 --> S8["Step 8: Connect Flutter App & Validate End-to-End Live Polling"]
    S8 --> S9["Step 9: ESP32-C3 Firmware Integration & Hardware Smoke Test"]
```

---
*End of Architectural Review — Awaiting explicit user approval before generating backend code.*

