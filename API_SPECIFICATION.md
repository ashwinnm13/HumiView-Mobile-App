# HumiView — Complete REST API Specification

**Version:** 2.0.0 (Doctor-Managed Thresholds & Assignment Architecture)  
**Base URL:** `http://<HOST_IP>:8080`  
**Protocol:** HTTP/1.1 & JSON  
**Target Consumers:** HumiView Flutter Mobile/Tablet App & ESP32-C3 Microcontroller  

---

## 1. ENDPOINT SUMMARY & CONSUMPTION MATRIX

| Category | Endpoint | Method | Authentication | Consuming Component |
|---|---|---|---|---|
| **Client-Expected** | `/patients` | `GET` | Required (Bearer JWT) | `PatientApiService.getAllPatients()`, `DashboardScreen` |
| **Client-Expected** | `/patients` | `POST` | Required (Bearer JWT) | `PatientApiService.savePatient()`, `AddPatientScreen` |
| **Client-Expected** | `/patients/{id}` | `PUT` | Required (Bearer JWT) | `PatientApiService.updatePatient()`, `AddPatientScreen` |
| **Client-Expected** | `/sensor` | `GET` | Required (Bearer JWT) | `SensorApiService.getAllReadings()` |
| **Client-Expected** | `/sensor` | `POST` | Device Token / Open | `SensorApiService.saveReading()`, ESP32 Firmware |
| **Client-Expected** | `/sensor/latest/{patientId}` | `GET` | Required (Bearer JWT) | `SensorApiService.getLatestReading()`, `MonitoringProvider` |
| **Client-Expected** | `/sensor/history/{patientId}`| `GET` | Required (Bearer JWT) | `SensorApiService.getPatientHistory()`, `LiveMonitoringScreen` |
| **Client-Expected** | `/alerts` | `GET` | Required (Bearer JWT) | `AlertApiService.getAllAlerts()`, `AlertProvider` |
| **Client-Expected** | `/alerts/patient/{patientId}` | `GET` | Required (Bearer JWT) | `AlertApiService.getAlertsByPatientId()` |
| **Client-Expected** | `/alerts/update` | `PUT` | Required (Bearer JWT) | `AlertApiService.updateAlert()`, `AlertTile` |
| **Client-Expected** | `/alerts/{alertId}` | `DELETE` | Required (Bearer JWT) | `AlertApiService.deleteAlert()`, `AlertCenterScreen` |
| **Doctor Threshold** | `/patients/{id}/thresholds` | `GET` | Required (Bearer JWT) | Threshold View / History Screen |
| **Doctor Threshold** | `/patients/{id}/thresholds` | `POST` | Doctor Only (Bearer JWT) | Threshold Edit Modal / Add Patient Form |
| **Device Assignment** | `/patients/{id}/assign-device` | `POST` | Doctor/Admin (JWT) | Device Reassignment Workflow |
| **Device Sync** | `/devices/{deviceId}/config` | `GET` | Device Token / Bearer | ESP32 Config Pull on Boot |
| **Actuator Control** | `/devices/{deviceId}/heater` | `PUT` | Required (Bearer JWT) | `HeaterControlScreen`, `MonitoringProvider` |
| **Auth** | `/auth/login` | `POST` | Public | `AuthProvider.login()`, `LoginScreen` |
| **Auth** | `/auth/me` | `GET` | Required (Bearer JWT) | `ProfileScreen`, `DashboardScreen` |
| **Devices** | `/devices` | `GET` | Required (Bearer JWT) | Device Manager, `AddPatientScreen` |
| **Analytics** | `/analytics/summary` | `GET` | Required (Bearer JWT) | `AnalyticsScreen` |

---

## 2. DETAILED ENDPOINT SPECIFICATIONS

### 2.1 Doctor-Managed Patient Threshold APIs

#### 2.1.1 Get Active & Historical Thresholds for a Patient
- **Endpoint:** `/patients/{id}/thresholds`
- **Method:** `GET`
- **Purpose:** Retrieve the currently active clinical threshold configuration along with versioned audit history.
- **Authentication:** Required (`Bearer <JWT>`)
- **Query Parameters:** `includeHistory=true` (optional, default: `false`)
- **Response Body (`200 OK`):**
  ```json
  {
    "patientId": 1,
    "activeConfig": {
      "configId": 12,
      "version": 2,
      "isActive": true,
      "temperature": {
        "lowCritical": 34.0,
        "lowWarning": 35.5,
        "highWarning": 37.5,
        "highCritical": 39.0
      },
      "relativeHumidity": {
        "lowCritical": 25.0,
        "lowWarning": 30.0,
        "highWarning": 75.0,
        "highCritical": 85.0
      },
      "absoluteHumidity": {
        "lowWarning": 10.0,
        "highWarning": 30.0,
        "highCritical": 35.0
      },
      "heaterRules": {
        "autoTriggerRh": 80.0,
        "cycleIntervalSec": 1800,
        "activeDurationSec": 20
      },
      "createdBy": {
        "userId": 1,
        "name": "Dr. Lenin Babu"
      },
      "changeReason": "Adjusted high-temperature alarm for postoperative fever monitoring",
      "createdAt": "2026-11-18T10:30:00"
    },
    "history": [
      {
        "configId": 1,
        "version": 1,
        "isActive": false,
        "tempHighCritical": 38.5,
        "createdAt": "2026-11-10T08:00:00",
        "supersededAt": "2026-11-18T10:30:00",
        "changeReason": "Initial admission thresholds"
      }
    ]
  }
  ```

#### 2.1.2 Update / Create New Threshold Revision (Doctor Authorized)
- **Endpoint:** `/patients/{id}/thresholds`
- **Method:** `POST`
- **Purpose:** Doctor updates monitoring thresholds. Creates a new version (e.g. v3), supersedes the previous active version, and queues device synchronization.
- **Authentication:** Required (`ROLE_DOCTOR` or `ROLE_ADMIN`)
- **Request Headers:**
  ```http
  Content-Type: application/json
  Authorization: Bearer <DOCTOR_JWT>
  ```
- **Request Body:**
  ```json
  {
    "tempLowCritical": 34.0,
    "tempLowWarning": 35.5,
    "tempHighWarning": 37.5,
    "tempHighCritical": 38.8,
    "rhLowCritical": 25.0,
    "rhLowWarning": 30.0,
    "rhHighWarning": 75.0,
    "rhHighCritical": 85.0,
    "ahLowWarning": 10.0,
    "ahHighWarning": 30.0,
    "ahHighCritical": 35.0,
    "heaterAutoTriggerRh": 80.0,
    "heaterCycleIntervalSec": 1800,
    "heaterActiveDurationSec": 20,
    "changeReason": "Tightened temperature limits for hypothermia protocol"
  }
  ```
- **Validation Rules Enforced by Backend:**
  - `tempLowCritical < tempLowWarning < tempHighWarning < tempHighCritical <= 40.5`
  - `rhLowCritical < rhLowWarning < rhHighWarning < rhHighCritical <= 99.0`
  - `heaterActiveDurationSec <= 30` (Safety hardware boundary)
- **Response Body (`201 Created`):**
  ```json
  {
    "configId": 13,
    "patientId": 1,
    "version": 3,
    "isActive": true,
    "deviceSyncStatus": "PENDING_DELIVERY",
    "assignedDeviceId": "ESP-A4F2",
    "createdAt": "2026-11-18T11:42:00"
  }
  ```

---

### 2.2 Patient Registration with Initial Thresholds

#### `POST /patients` (Updated for Doctor Threshold Configuration)
- **Endpoint:** `/patients`
- **Method:** `POST`
- **Purpose:** Register new patient, pair ESP32 device, and initialize doctor thresholds in a single atomic transaction.
- **Request Body:**
  ```json
  {
    "patientName": "Kavita Joshi",
    "imageUrl": "https://i.pravatar.cc/150?img=22",
    "age": 34,
    "admissionDate": "2026-11-18",
    "roomNumber": "ICU-108",
    "deviceId": "ESP-H9E3",
    "status": "stable",
    "thresholds": {
      "tempLowCritical": 34.5,
      "tempLowWarning": 35.8,
      "tempHighWarning": 37.4,
      "tempHighCritical": 38.9,
      "rhLowCritical": 25.0,
      "rhLowWarning": 30.0,
      "rhHighWarning": 75.0,
      "rhHighCritical": 85.0,
      "heaterAutoTriggerRh": 80.0
    }
  }
  ```
- *(Note: If `thresholds` is omitted by the legacy Flutter form, the backend automatically seeds clinical standard ICU presets so the patient is never unmonitored).*
- **Response Body (`201 Created`):**
  ```json
  {
    "patientId": 8,
    "patientName": "Kavita Joshi",
    "imageUrl": "https://i.pravatar.cc/150?img=22",
    "age": 34,
    "admissionDate": "2026-11-18",
    "roomNumber": "ICU-108",
    "deviceId": "ESP-H9E3",
    "status": "stable",
    "activeThresholdVersion": 1
  }
  ```

---

### 2.3 Device Assignment & Historical Preservation

#### `POST /patients/{id}/assign-device`
- **Endpoint:** `/patients/{id}/assign-device`
- **Method:** `POST`
- **Purpose:** Assign or reassign an ESP32 hardware device to a patient. Gracefully closes previous active device assignments and links historical sensor logs.
- **Request Body:**
  ```json
  {
    "deviceId": "ESP-A4F2",
    "forceReassign": true,
    "reason": "Previous device ESP-B7D1 sent for autoclaving/cleaning"
  }
  ```
- **Response Body (`200 OK`):**
  ```json
  {
    "patientId": 1,
    "previousDeviceId": "ESP-B7D1",
    "newDeviceId": "ESP-A4F2",
    "assignmentId": 48,
    "assignedAt": "2026-11-18T11:43:00",
    "pendingConfigSyncVersion": 3
  }
  ```

---

### 2.4 Device-to-Backend Synchronization Contracts (ESP32-C3)

#### 2.4.1 Telemetry Ingestion with Configuration Version Handshake
- **Endpoint:** `/sensor`
- **Method:** `POST`
- **Purpose:** Ingest telemetry while simultaneously verifying that the ESP32 is running the latest doctor-approved thresholds.
- **Request Body (from ESP32):**
  ```json
  {
    "deviceId": "ESP-A4F2",
    "temperature": 36.8,
    "relativeHumidity": 64.2,
    "absoluteHumidity": 14.5,
    "heaterStatus": 0,
    "signalStrength": -48,
    "currentConfigVersion": 1,
    "timestamp": "2026-11-18T11:43:30"
  }
  ```
- **Backend Response (`201 Created` with Config Outdated Sync Payload):**
  ```json
  {
    "status": "RECORDED",
    "configSyncRequired": true,
    "configPayload": {
      "patientId": 1,
      "configId": 13,
      "version": 3,
      "tempLowCritical": 34.0,
      "tempHighCritical": 38.8,
      "rhHighCritical": 85.0,
      "heaterAutoTriggerRh": 80.0,
      "heaterActiveDurationSec": 20
    }
  }
  ```
- **Subsequent Request (Once ESP32 applies v3 to its EEPROM):**
  ESP32 reports `"currentConfigVersion": 3, "acknowledgedConfigVersion": 3` $\rightarrow$ Backend acknowledges and updates `devices.synced_config_version = 3`.

#### 2.4.2 Explicit Device Config Pull (On Device Boot)
- **Endpoint:** `/devices/{deviceId}/config`
- **Method:** `GET`
- **Headers:** `X-Device-Token: <SECRET>`
- **Response Body (`200 OK`):**
  ```json
  {
    "deviceId": "ESP-A4F2",
    "assignedPatientId": 1,
    "configVersion": 3,
    "tempLowCritical": 34.0,
    "tempHighCritical": 38.8,
    "rhHighCritical": 85.0,
    "heaterAutoTriggerRh": 80.0,
    "heaterActiveDurationSec": 20
  }
  ```

---

### 2.5 Explainable Alert Traceability

#### `GET /alerts` (Updated with Audit Metadata)
Every alert triggered now carries the exact threshold version and triggering value:
```json
[
  {
    "id": 105,
    "patientId": 1,
    "patientName": "Arjun Sharma",
    "type": "General",
    "message": "Critical: Temperature 39.2°C exceeded doctor threshold 38.8°C",
    "severity": "critical",
    "acknowledged": false,
    "timestamp": "2026-11-18T11:44:00",
    "auditTrail": {
      "thresholdConfigId": 13,
      "thresholdVersion": 3,
      "triggeringValue": 39.2,
      "thresholdLimit": 38.8,
      "configuredBy": "Dr. Lenin Babu"
    }
  }
]
```
