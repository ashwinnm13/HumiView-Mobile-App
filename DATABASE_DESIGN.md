# HumiView — Database Architecture & Schema Design

**Target Database:** PostgreSQL 16+ (or Supabase Managed PostgreSQL)  
**Schema Version:** 2.0.0 (Doctor-Managed Thresholds & Assignment History Architecture)  
**Encoding:** UTF-8  
**Architecture Purpose:** Precision Healthcare ICU Monitoring, High-Frequency Telemetry Ingestion & Patient-Specific Threshold Versioning  

---

## 1. DATABASE SELECTION & RELATIONAL FOUNDATION

### 1.1 Decision Rationale: PostgreSQL 16+
The inclusion of **doctor-managed patient-specific threshold versioning** and **historical device reassignments** reinforces PostgreSQL as the only viable architecture for this medical IoT system:

1. **Relational Traceability for Medical Alarms:** Every alert triggered must definitively point to the specific version of doctor-configured thresholds active at the exact moment of telemetry ingestion. This provides legal and clinical accountability.
2. **Device Reassignment History:** In an ICU, devices are sanitized and moved between beds and patients. The database must maintain an immutable log of historical device assignments while strictly enforcing that only one device is actively paired with a patient at any given time.
3. **Threshold Change Audit Trail:** Doctors' threshold modifications are versioned and stamped with the clinician's user ID, timestamp, and clinical rationale.
4. **Sub-Millisecond 3-Second Polling:** Standard composite B-tree indexes provide $< 0.5\text{ms}$ retrieval times for live telemetry without premature partition management overhead during the MVP.

---

## 2. UPDATED ENTITY RELATIONSHIP DIAGRAM (ERD)

```mermaid
erDiagram
    users ||--o{ patients : "clinically admits"
    users ||--o{ patient_threshold_configs : "authorizes / modifies"
    users ||--o{ device_assignments : "assigns"
    devices ||--o{ device_assignments : "paired in"
    patients ||--o{ device_assignments : "history of"
    patients ||--o{ patient_threshold_configs : "governed by"
    devices ||--o{ sensor_readings : "transmits"
    patients ||--o{ sensor_readings : "accumulates"
    patients ||--o{ alerts : "triggers"
    patient_threshold_configs ||--o{ alerts : "explains / audits"
    devices ||--o{ heater_command_logs : "executes"
    devices ||--o{ device_config_sync_logs : "synchronizes"

    users {
        bigserial id PK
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
        integer synced_config_version "Device cached version"
        timestamptz last_seen
        varchar api_secret_key
        timestamptz created_at
    }

    patients {
        bigserial id PK
        varchar patient_name
        text image_url
        integer age
        date admission_date
        varchar room_number
        varchar status "stable / warning / critical / offline"
        bigint doctor_id FK
        timestamptz created_at
        timestamptz updated_at
    }

    device_assignments {
        bigserial id PK
        bigint patient_id FK
        varchar device_id FK
        bigint assigned_by_user_id FK
        timestamptz assigned_at
        timestamptz unassigned_at "NULL if currently active"
    }

    patient_threshold_configs {
        bigserial id PK
        bigint patient_id FK
        integer version
        boolean is_active
        double_precision temp_low_critical
        double_precision temp_low_warning
        double_precision temp_high_warning
        double_precision temp_high_critical
        double_precision rh_low_critical
        double_precision rh_low_warning
        double_precision rh_high_warning
        double_precision rh_high_critical
        double_precision ah_low_warning
        double_precision ah_high_warning
        double_precision ah_high_critical
        double_precision heater_auto_trigger_rh
        integer heater_cycle_interval_sec
        integer heater_active_duration_sec
        bigint created_by_user_id FK
        text change_reason
        timestamptz created_at
        timestamptz superseded_at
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
        bigint threshold_config_id FK "Audit linkage"
        integer threshold_version
        double_precision triggering_value
        double_precision threshold_limit
        varchar alert_type
        text message
        varchar severity "critical / warning / info"
        varchar status "open / acknowledged / dismissed"
        boolean acknowledged
        timestamp triggered_at
        timestamp resolved_at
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

    device_config_sync_logs {
        bigserial id PK
        varchar device_id FK
        bigint patient_id FK
        bigint threshold_config_id FK
        integer version_sent
        integer version_acknowledged
        timestamptz sync_requested_at
        timestamptz sync_confirmed_at
    }
```

---

## 3. FULL DDL SCHEMA SPECIFICATION

```sql
-- ============================================================================
-- HumiView Production Schema with Doctor-Managed Thresholds (PostgreSQL 16+)
-- ============================================================================

CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- ----------------------------------------------------------------------------
-- 1. Clinicians & Users
-- ----------------------------------------------------------------------------
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    email VARCHAR(150) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    full_name VARCHAR(100) NOT NULL,
    specialization VARCHAR(100) DEFAULT 'General Medicine',
    hospital VARCHAR(150) DEFAULT 'JIPMER, Puducherry',
    role VARCHAR(50) NOT NULL DEFAULT 'DOCTOR', -- 'DOCTOR', 'NURSE', 'ADMIN'
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- ----------------------------------------------------------------------------
-- 2. IoT Hardware Device Registry
-- ----------------------------------------------------------------------------
CREATE TABLE devices (
    device_id VARCHAR(50) PRIMARY KEY, -- e.g. 'ESP-A4F2'
    serial_number VARCHAR(100) NOT NULL UNIQUE,
    firmware_version VARCHAR(20) DEFAULT '1.0.0',
    connection_type VARCHAR(20) DEFAULT 'wifi', -- 'wifi', 'usb'
    is_connected BOOLEAN DEFAULT FALSE,
    signal_strength INTEGER DEFAULT -50,
    synced_config_version INTEGER DEFAULT 0,    -- Version currently cached on device
    last_seen TIMESTAMP WITH TIME ZONE,
    api_secret_key VARCHAR(255),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- ----------------------------------------------------------------------------
-- 3. Patient Medical Records
-- ----------------------------------------------------------------------------
CREATE TABLE patients (
    id BIGSERIAL PRIMARY KEY,
    patient_name VARCHAR(150) NOT NULL,
    image_url TEXT DEFAULT '',
    age INTEGER CHECK (age >= 0 AND age <= 130),
    admission_date DATE DEFAULT CURRENT_DATE,
    room_number VARCHAR(50) NOT NULL,
    status VARCHAR(30) NOT NULL DEFAULT 'stable', -- 'stable', 'warning', 'critical', 'offline'
    doctor_id BIGINT REFERENCES users(id) ON DELETE SET NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- ----------------------------------------------------------------------------
-- 4. Device Assignment History (Preserves Reassignment Records)
-- ----------------------------------------------------------------------------
CREATE TABLE device_assignments (
    id BIGSERIAL PRIMARY KEY,
    patient_id BIGINT NOT NULL REFERENCES patients(id) ON DELETE CASCADE,
    device_id VARCHAR(50) NOT NULL REFERENCES devices(device_id) ON DELETE RESTRICT,
    assigned_by_user_id BIGINT REFERENCES users(id),
    assigned_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    unassigned_at TIMESTAMP WITH TIME ZONE -- NULL represents currently active assignment
);

-- Enforce: Only ONE active assignment per device at any time
CREATE UNIQUE INDEX uq_active_device_assignment 
ON device_assignments(device_id) 
WHERE unassigned_at IS NULL;

-- Enforce: Only ONE active assignment per patient at any time
CREATE UNIQUE INDEX uq_active_patient_assignment 
ON device_assignments(patient_id) 
WHERE unassigned_at IS NULL;

-- ----------------------------------------------------------------------------
-- 5. Doctor-Configured Patient-Specific Monitoring Thresholds (Versioned)
-- ----------------------------------------------------------------------------
CREATE TABLE patient_threshold_configs (
    id BIGSERIAL PRIMARY KEY,
    patient_id BIGINT NOT NULL REFERENCES patients(id) ON DELETE CASCADE,
    version INTEGER NOT NULL DEFAULT 1,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    
    -- Temperature Limits (°C)
    temp_low_critical DOUBLE PRECISION NOT NULL DEFAULT 34.0,
    temp_low_warning DOUBLE PRECISION NOT NULL DEFAULT 35.5,
    temp_high_warning DOUBLE PRECISION NOT NULL DEFAULT 37.5,
    temp_high_critical DOUBLE PRECISION NOT NULL DEFAULT 39.0,
    
    -- Relative Humidity Limits (%)
    rh_low_critical DOUBLE PRECISION NOT NULL DEFAULT 25.0,
    rh_low_warning DOUBLE PRECISION NOT NULL DEFAULT 30.0,
    rh_high_warning DOUBLE PRECISION NOT NULL DEFAULT 75.0,
    rh_high_critical DOUBLE PRECISION NOT NULL DEFAULT 85.0,
    
    -- Absolute Humidity Limits (g/m³)
    ah_low_warning DOUBLE PRECISION NOT NULL DEFAULT 10.0,
    ah_high_warning DOUBLE PRECISION NOT NULL DEFAULT 30.0,
    ah_high_critical DOUBLE PRECISION NOT NULL DEFAULT 35.0,
    
    -- Actuator Operating Rules
    heater_auto_trigger_rh DOUBLE PRECISION NOT NULL DEFAULT 80.0,
    heater_cycle_interval_sec INTEGER NOT NULL DEFAULT 1800, -- 30 minutes
    heater_active_duration_sec INTEGER NOT NULL DEFAULT 20,  -- 20 seconds
    
    -- Audit & Clinical Accountability
    created_by_user_id BIGINT NOT NULL REFERENCES users(id),
    change_reason TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    superseded_at TIMESTAMP WITH TIME ZONE,
    
    -- Logical Constraints: Low < High
    CONSTRAINT chk_temp_logical_order CHECK (
        temp_low_critical < temp_low_warning AND
        temp_low_warning < temp_high_warning AND
        temp_high_warning < temp_high_critical AND
        temp_high_critical <= 40.5 -- Medical safety limit
    ),
    CONSTRAINT chk_rh_logical_order CHECK (
        rh_low_critical < rh_low_warning AND
        rh_low_warning < rh_high_warning AND
        rh_high_warning < rh_high_critical AND
        rh_high_critical <= 99.0
    ),
    CONSTRAINT uq_patient_threshold_version UNIQUE(patient_id, version)
);

-- Partial index: Only ONE active threshold configuration per patient
CREATE UNIQUE INDEX uq_patient_active_threshold 
ON patient_threshold_configs(patient_id) 
WHERE is_active = TRUE;

-- ----------------------------------------------------------------------------
-- 6. Sensor Telemetry Table (Optimized Standard Table for MVP)
-- ----------------------------------------------------------------------------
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

CREATE INDEX idx_sensor_patient_time ON sensor_readings (patient_id, recorded_at DESC);
CREATE INDEX idx_sensor_device_time ON sensor_readings (device_id, recorded_at DESC);

-- ----------------------------------------------------------------------------
-- 7. Clinical Alerts with Complete Threshold Traceability
-- ----------------------------------------------------------------------------
CREATE TABLE alerts (
    id BIGSERIAL PRIMARY KEY,
    patient_id BIGINT NOT NULL REFERENCES patients(id) ON DELETE CASCADE,
    threshold_config_id BIGINT REFERENCES patient_threshold_configs(id) ON DELETE SET NULL,
    threshold_version INTEGER NOT NULL DEFAULT 1,
    triggering_value DOUBLE PRECISION,
    threshold_limit DOUBLE PRECISION,
    alert_type VARCHAR(50) NOT NULL DEFAULT 'General',
    message TEXT NOT NULL,
    severity VARCHAR(20) NOT NULL, -- 'critical', 'warning', 'info'
    status VARCHAR(20) NOT NULL DEFAULT 'open', -- 'open', 'acknowledged', 'dismissed'
    acknowledged BOOLEAN NOT NULL DEFAULT FALSE,
    triggered_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    resolved_at TIMESTAMP
);

CREATE INDEX idx_alerts_patient_active ON alerts (patient_id, acknowledged, triggered_at DESC);
CREATE INDEX idx_alerts_global_active ON alerts (acknowledged, triggered_at DESC);

-- ----------------------------------------------------------------------------
-- 8. Heater Command Logs with Clinician Authorization
-- ----------------------------------------------------------------------------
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

-- ----------------------------------------------------------------------------
-- 9. Device Threshold Configuration Synchronization Audit Logs
-- ----------------------------------------------------------------------------
CREATE TABLE device_config_sync_logs (
    id BIGSERIAL PRIMARY KEY,
    device_id VARCHAR(50) NOT NULL REFERENCES devices(device_id) ON DELETE CASCADE,
    patient_id BIGINT NOT NULL REFERENCES patients(id) ON DELETE CASCADE,
    threshold_config_id BIGINT NOT NULL REFERENCES patient_threshold_configs(id),
    version_sent INTEGER NOT NULL,
    version_acknowledged INTEGER,
    sync_requested_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    sync_confirmed_at TIMESTAMP WITH TIME ZONE
);

CREATE INDEX idx_device_sync_device ON device_config_sync_logs(device_id, version_sent);
```

---

## 4. SAMPLE SEED DATA & HISTORICAL ASSIGNMENT DEMONSTRATION

```sql
-- 1. Insert Clinician
INSERT INTO users (id, email, password_hash, full_name, specialization, hospital, role)
VALUES 
(1, 'doctor@hospital.com', '$2a$12$e80Y3pUe8W9yK9M2Qx.7uuR2Vf.T0q8V7q2Dq8z1L4z9u8w5y8w5y', 'Dr. Lenin Babu', 'Senior Pulmonologist', 'JIPMER, Puducherry', 'DOCTOR');

-- 2. Insert Devices
INSERT INTO devices (device_id, serial_number, firmware_version, connection_type, is_connected, signal_strength, synced_config_version, last_seen, api_secret_key)
VALUES 
('ESP-A4F2', 'SN-ESP32-984210', '1.0.0', 'wifi', true, -42, 1, CURRENT_TIMESTAMP, 'secret_token_a4f2'),
('ESP-B7D1', 'SN-ESP32-984211', '1.0.0', 'wifi', true, -58, 1, CURRENT_TIMESTAMP, 'secret_token_b7d1'),
('ESP-C3E9', 'SN-ESP32-984212', '1.0.0', 'usb', true, -35, 1, CURRENT_TIMESTAMP, 'secret_token_c3e9');

-- 3. Insert Patient
INSERT INTO patients (id, patient_name, image_url, age, admission_date, room_number, status, doctor_id)
VALUES 
(1, 'Arjun Sharma', 'https://i.pravatar.cc/150?img=11', 45, '2026-11-10', 'ICU-101', 'stable', 1);

-- 4. Assign Device to Patient
INSERT INTO device_assignments (patient_id, device_id, assigned_by_user_id, assigned_at)
VALUES 
(1, 'ESP-A4F2', 1, CURRENT_TIMESTAMP);

-- 5. Insert Doctor-Configured Threshold (Version 1)
INSERT INTO patient_threshold_configs (
    id, patient_id, version, is_active,
    temp_low_critical, temp_low_warning, temp_high_warning, temp_high_critical,
    rh_low_critical, rh_low_warning, rh_high_warning, rh_high_critical,
    ah_low_warning, ah_high_warning, ah_high_critical,
    heater_auto_trigger_rh, heater_cycle_interval_sec, heater_active_duration_sec,
    created_by_user_id, change_reason
) VALUES (
    1, 1, 1, TRUE,
    34.0, 35.5, 37.5, 39.0,
    25.0, 30.0, 75.0, 85.0,
    10.0, 30.0, 35.0,
    80.0, 1800, 20,
    1, 'Initial ICU admission configuration'
);

-- 6. Insert Sensor Reading Triggering Alert
INSERT INTO sensor_readings (patient_id, device_id, temperature, relative_humidity, absolute_humidity, heater_status, signal_strength, recorded_at)
VALUES 
(1, 'ESP-A4F2', 39.4, 62.3, 14.2, 0, -42, CURRENT_TIMESTAMP);

-- 7. Insert Explainable Alert referencing Threshold Config Version 1
INSERT INTO alerts (
    patient_id, threshold_config_id, threshold_version, 
    triggering_value, threshold_limit, alert_type, message, severity, status, acknowledged
) VALUES (
    1, 1, 1, 
    39.4, 39.0, 'General', 'Critical: Temperature exceeded 39.0°C threshold (Doctor Config v1)', 
    'critical', 'open', FALSE
);
```

---

## 5. REASSIGNMENT & DEVICE CONFIG SYNC QUERIES

### 5.1 Device Reassignment Workflow
When Bed ICU-101 is discharged and `ESP-A4F2` is moved to a new patient (e.g. Patient 2):
```sql
-- Step 1: Deactivate previous assignment
UPDATE device_assignments 
SET unassigned_at = CURRENT_TIMESTAMP 
WHERE device_id = 'ESP-A4F2' AND unassigned_at IS NULL;

-- Step 2: Create new assignment
INSERT INTO device_assignments (patient_id, device_id, assigned_by_user_id, assigned_at)
VALUES (2, 'ESP-A4F2', :doctorId, CURRENT_TIMESTAMP);
```

### 5.2 Device Telemetry Ingestion & Config Check
When `ESP-A4F2` transmits telemetry:
```sql
-- Step 1: Find currently active patient for this device
SELECT a.patient_id, p.patient_name, t.id AS config_id, t.version AS active_version
FROM device_assignments a
JOIN patients p ON a.patient_id = p.id
JOIN patient_threshold_configs t ON t.patient_id = p.id AND t.is_active = TRUE
WHERE a.device_id = :deviceId AND a.unassigned_at IS NULL;
```
If the device reports `currentConfigVersion < active_version`, the backend automatically responds with the new threshold payload.
