# HumiView — End-to-End Implementation Roadmap

**Architecture Target:** Full-Stack IoT Environmental Monitoring Platform  
**Backend:** Java 21 / Spring Boot 3.3+ / Spring Data JPA / Spring Security 6  
**Database:** PostgreSQL 16+ with Partitions & Flyway Migrations  
**Frontend:** Flutter 3.x / Dart 3.x / Material 3  
**Hardware:** ESP32-C3 / SHT85 / OLED Display / Heating Element  

---

## ROADMAP OVERVIEW & DEPENDENCY GRAPH

```mermaid
flowchart TD
    M1["Phase 1: Environment & Tooling Setup"] --> M2["Phase 2: Database Provisioning & Schema Migration"]
    M2 --> M3["Phase 3: Spring Boot Project Initialization"]
    M3 --> M4["Phase 4: JPA Entities & Data Transfer Objects (DTOs)"]
    M4 --> M5["Phase 5: Repositories & Business Logic Services"]
    M5 --> M6["Phase 6: REST API Controllers & Exception Handlers"]
    M6 --> M7["Phase 7: Spring Security & JWT Implementation"]
    M7 --> M8["Phase 8: Postman & Automated API Contract Testing"]
    M8 --> M9["Phase 9: Flutter Frontend Integration"]
    M9 --> M10["Phase 10: ESP32-C3 Hardware & Telemetry Ingestion"]
    M10 --> M11["Phase 11: End-to-End Clinical Simulation & QA"]
    M11 --> M12["Phase 12: Production Deployment & Monitoring"]
```

---

## PHASE-BY-PHASE EXECUTION PLAN

### Phase 1: Environment & Tooling Setup
- **Goal:** Verify and establish all developer dependencies and workspace configurations without modifying Flutter source files.
- **Prerequisites:**
  - JDK 21 (Temurin or OpenJDK) installed.
  - Maven 3.9+ or Maven Wrapper installed.
  - PostgreSQL 16+ service running locally or in Docker.
  - Flutter SDK `^3.12.2` verified via `flutter doctor`.
- **Deliverables:**
  - Dedicated backend repository directory: `backend/` or companion repository `HumiView-Backend`.
  - Local database `humiview_db` created.
- **Completion Criteria:**
  - `psql -U postgres -c "CREATE DATABASE humiview_db;"` executes cleanly.
  - `mvn -version` and `java -version` return JDK 21.

---

### Phase 2: Database Provisioning & Flyway Migrations
- **Goal:** Instantiate the relational schema, tables, foreign keys, constraints, partitioned telemetry, and initial clinical seeds.
- **Prerequisites:** Phase 1 complete.
- **Deliverables:**
  - Flyway migration script: `backend/src/main/resources/db/migration/V1__init_schema.sql`.
  - Initial seed data script: `V2__seed_demo_data.sql`.
  - Verification of indexes: `idx_sensor_patient_time`, `idx_sensor_recorded_at_brin`.
- **Completion Criteria:**
  - Tables `users`, `devices`, `patients`, `sensor_readings`, `alerts`, `device_thresholds`, `heater_logs` visible in PostgreSQL.
  - Insertion and query of a test telemetry record succeeds in $< 1\text{ms}$.

---

### Phase 3: Spring Boot Project Initialization
- **Goal:** Scaffold the production-ready Spring Boot application using Spring Initializr conventions.
- **Prerequisites:** Phase 2 complete.
- **Dependencies (`pom.xml`):**
  - `spring-boot-starter-web`
  - `spring-boot-starter-data-jpa`
  - `spring-boot-starter-security`
  - `spring-boot-starter-validation`
  - `org.postgresql:postgresql`
  - `org.flywaydb:flyway-core` & `org.flywaydb:flyway-database-postgresql`
  - `io.jsonwebtoken:jjwt-api:0.12.5`
  - `org.springdoc:springdoc-openapi-starter-webmvc-ui:2.5.0` (Swagger UI)
  - `org.projectlombok:lombok`
  - `spring-boot-starter-test`
- **Deliverables:**
  - `com.humiview.backend.HumiViewApplication.java`
  - `application.yml` with profiles (`dev`, `prod`).
- **Completion Criteria:**
  - `mvn clean compile` succeeds without errors.
  - Application boots up on port 8080 and establishes database connection pool.

---

### Phase 4: JPA Entities & Data Transfer Objects (DTOs)
- **Goal:** Implement the object-relational mapping and request/response contracts, including versioned doctor thresholds and device assignment history.
- **Prerequisites:** Phase 3 complete.
- **Deliverables:**
  - **Entities:** `User.java`, `Device.java`, `Patient.java`, `DeviceAssignment.java`, `PatientThresholdConfig.java`, `SensorReading.java`, `Alert.java`, `HeaterCommandLog.java`, `DeviceConfigSyncLog.java`.
  - **DTOs:**
    - `LoginRequest.java`, `AuthResponse.java`
    - `PatientCreateRequest.java` (with optional thresholds object), `PatientResponse.java`
    - `ThresholdConfigDto.java`, `ThresholdUpdateRequest.java`
    - `DeviceAssignmentRequest.java`, `DeviceAssignmentResponse.java`
    - `SensorReadingRequest.java`, `SensorReadingResponse.java`
    - `AlertResponse.java`, `AlertUpdateRequest.java`
    - `HeaterControlRequest.java`, `DeviceResponse.java`
- **Completion Criteria:**
  - DTOs strictly mirror the field names expected by Flutter's `Patient.fromJson()`, `SensorReading.fromJson()`, and `Alert.fromJson()`.
  - Automated unit tests verify serialization and deserialization of timestamps, numbers, and nested threshold presets.

---

### Phase 5: Repositories & Business Logic Services
- **Goal:** Implement database access layers, doctor threshold versioning engine, and core clinical monitoring logic.
- **Prerequisites:** Phase 4 complete.
- **Deliverables:**
  - **Repositories:**
    - `PatientRepository.java` (active patients, status queries).
    - `DeviceAssignmentRepository.java` (`findByDeviceIdAndUnassignedAtIsNull`, `findByPatientIdAndUnassignedAtIsNull`).
    - `PatientThresholdConfigRepository.java` (`findByPatientIdAndIsActiveTrue`, version audit history).
    - `SensorReadingRepository.java` (`findLatestByPatientId`, `findHistoryByPatientId`).
    - `AlertRepository.java` (`findByAcknowledgedFalseOrderByTriggeredAtDesc`).
    - `DeviceRepository.java`, `HeaterCommandLogRepository.java`.
  - **Services:**
    - `PatientService.java`: CRUD operations and device assignment management.
    - `ThresholdService.java`: Validates low < high limits, archives previous versions, and creates new revisions.
    - `SensorService.java`: Ingests telemetry, detects outdated device config versions, compares values against doctor-specific thresholds, and triggers explainable alerts.
    - `AlertService.java`: Alarm generation with threshold version audit trail, acknowledgement, and dismissal.
    - `DeviceService.java`: Registration, heartbeat tracking, offline detection, and config sync handshake.
    - `HeaterControlService.java`: Actuator command dispatch with delivery tracking.
- **Completion Criteria:**
  - When `SensorService.saveReading()` processes a reading that violates the active `PatientThresholdConfig`, an explainable alert is generated linking directly to `threshold_config_id`.
  - If a device transmits with an outdated config version, the response automatically returns the new configuration payload.

---

### Phase 6: REST API Controllers & Exception Handlers
- **Goal:** Expose the REST endpoints with input validation, role checks, and standardized error payloads.
- **Prerequisites:** Phase 5 complete.
- **Deliverables:**
  - Controllers:
    - `PatientController.java` (`/patients`, `/patients/{id}`, `/patients/{id}/assign-device`)
    - `ThresholdController.java` (`/patients/{id}/thresholds`)
    - `SensorController.java` (`/sensor`, `/sensor/latest/{id}`, `/sensor/history/{id}`)
    - `AlertController.java` (`/alerts`, `/alerts/update`, `/alerts/{id}`)
    - `DeviceController.java` (`/devices`, `/devices/{id}/config`, `/devices/{id}/heater`)
    - `AnalyticsController.java` (`/analytics/summary`)
  - Exception Advice:
    - `GlobalExceptionHandler.java` handling `MethodArgumentNotValidException`, `ResourceNotFoundException`, and `BadCredentialsException`.
- **Completion Criteria:**
  - Endpoints respond with valid HTTP status codes (`200`, `201`, `204`, `400`, `404`).
  - Threshold validation rejects inverted limits (e.g., Low > High) with `400 Bad Request`.
  - OpenAPI/Swagger UI accessible at `http://localhost:8080/swagger-ui.html`.

---

### Phase 7: Spring Security & JWT Implementation
- **Goal:** Secure medical endpoints with stateless JWT authentication while keeping the IoT ingest endpoint accessible.
- **Prerequisites:** Phase 6 complete.
- **Deliverables:**
  - `SecurityConfig.java` configuring `SecurityFilterChain`.
  - `JwtTokenProvider.java` and `JwtAuthenticationFilter.java`.
  - `CustomUserDetailsService.java` loading clinicians by email.
  - Endpoint security rules:
    - `/auth/**` $\rightarrow$ `permitAll()`
    - `/sensor` (POST) $\rightarrow$ `permitAll()` (or device token validation)
    - All other endpoints $\rightarrow$ `authenticated()`
  - `CorsConfig.java` enabling CORS for local development IPs and Flutter clients.
- **Completion Criteria:**
  - Requesting `/patients` without a token returns `401 Unauthorized`.
  - Logging in via `POST /auth/login` returns a token that grants access to `/patients`.

---

### Phase 8: Postman & Automated API Contract Testing
- **Goal:** Validate API compliance against realistic payloads before touching Flutter code.
- **Prerequisites:** Phase 7 complete.
- **Deliverables:**
  - `HumiView_API.postman_collection.json` containing test cases for all 20 endpoints.
  - JUnit 5 / MockMvc automated integration test suite (`@SpringBootTest`).
- **Completion Criteria:**
  - 100% of Postman requests succeed with expected JSON shapes.
  - Edge cases tested: patient not found, duplicate device registration, invalid email format.

---

### Phase 9: Flutter Frontend Integration
- **Goal:** Connect the existing Flutter screens to the live Spring Boot backend.
- **Prerequisites:** Phase 8 complete.
- **Deliverables:**
  - Update `lib/core/constants/api_constants.dart` with backend IP.
  - Update `AuthProvider.dart` to make real HTTP POST to `/auth/login` and store the JWT.
  - Update `MonitoringProvider.dart` to dispatch heater mode changes to `PUT /devices/{id}/heater`.
  - Update `AnalyticsScreen.dart` to consume `/analytics/summary`.
  - Test on Android emulator, iOS simulator, or physical phone.
- **Completion Criteria:**
  - Logging in with `doctor@hospital.com` navigates to Dashboard with real database patients.
  - 3-second live charts on `LiveMonitoringScreen` update smoothly without freezing the UI.
  - Alert badges update in real-time when new alerts are triggered in the database.

---

### Phase 10: ESP32-C3 Hardware & Telemetry Ingestion
- **Goal:** Connect the physical ESP32-C3 and SHT85 sensor to the backend over Wi-Fi.
- **Prerequisites:** Phase 9 complete.
- **Deliverables:**
  - Arduino / ESP-IDF sketch:
    - I2C driver for SHT85 (GPIO 8/9).
    - SSD1306 OLED display driver.
    - Wi-Fi connection manager.
    - HTTP client posting to `POST http://<SERVER_IP>:8080/sensor` every 2 seconds.
    - Heating element MOSFET driver (GPIO 10) driven by threshold logic.
- **Completion Criteria:**
  - ESP32 boots, displays current Temp and RH on OLED, connects to Wi-Fi.
  - Backend logs `POST /sensor` incoming packets; Flutter app displays readings live.

---

### Phase 11: End-to-End Clinical Simulation & QA
- **Goal:** Conduct end-to-end stress, fault tolerance, and clinical workflow validation.
- **Prerequisites:** Phase 10 complete.
- **Deliverables:**
  - Load test script (Python) simulating 10 concurrent ESP32 devices publishing readings every second.
  - Disconnection test: power off ESP32 and verify backend raises an offline alarm within 30 seconds.
  - Clinical alarm test: breathe warm air on SHT85 to elevate humidity above 85%; verify:
    - ESP32 triggers heater MOSFET.
    - Backend generates critical alarm.
    - Flutter app turns red and rings notification badge.
- **Completion Criteria:**
  - System handles sustained 50 requests/sec with $< 50\text{ms}$ response latency.
  - No database connection leaks or memory degradation.

---

### Phase 12: Production Deployment & Monitoring
- **Goal:** Deploy the backend and database to target hospital environment.
- **Prerequisites:** Phase 11 complete.
- **Deliverables:**
  - `docker-compose.yml` packaging PostgreSQL and the Spring Boot application.
  - Spring Boot Actuator endpoints enabled (`/actuator/health`, `/actuator/metrics`).
  - Production reverse proxy configuration (Nginx with SSL).
- **Completion Criteria:**
  - `docker compose up -d` starts backend and DB with automated restart policies.
  - Secure TLS encryption configured for all patient data in transit.

