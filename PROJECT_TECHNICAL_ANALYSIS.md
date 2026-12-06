# HumiView — Comprehensive Technical Blueprint & Architecture Analysis

**Project Name:** HumiView Mobile Application & IoT Backend Ecosystem  
**Application Domain:** Precision Healthcare Environmental Monitoring & Condensation Control (ICU / Mechanical Ventilation)  
**Date of Analysis:** November 2026  
**Document Status:** Ready for Architecture Approval (No source code modified)  
**Target Backend:** Java 21 / Spring Boot 3.x / Spring Data JPA  
**Target Frontend:** Flutter 3.x / Dart 3.x / Material 3  
**Target IoT Hardware:** ESP32-C3 Microcontroller, Sensirion SHT85 Precision Sensor, OLED Display, Heating Circuit  

---

## EXECUTIVE SUMMARY

HumiView is a mission-critical medical IoT monitoring system engineered for intensive care units (ICUs) and neonatal intensive care units (NICUs). It provides real-time telemetry of temperature, relative humidity (RH), and absolute humidity (AH) inside patient respiratory circuits, along with automated condensation prevention via active heating elements.

This technical blueprint documents the findings of an exhaustive repository inspection across all source files, models, services, UI screens, and state managers of the existing Flutter mobile application. It presents a production-grade backend architecture, complete REST API specification, database design, IoT communication model, security architecture, and implementation plan.

---

## 1. PHASE 1 — COMPLETE REPOSITORY ANALYSIS

### 1.1 Repository Structure Overview

The repository `HumiView-Mobile-App` is structured as a modular Flutter application with strict separation of concerns:

```
d:/HumiView-Mobile-App/
├── .gitignore
├── .metadata
├── analysis_options.yaml
├── devtools_options.yaml
├── pubspec.yaml
├── pubspec.lock
├── README.md
├── assets/
│   └── images/
│       ├── logo.png
│       ├── logo_circle.png
│       └── logo_padded.png
├── lib/
│   ├── app.dart                                # MaterialApp.router root widget & theme binding
│   ├── main.dart                               # Entry point, Provider hierarchy setup
│   ├── core/
│   │   ├── constants/
│   │   │   ├── api_constants.dart              # Base URL, endpoints, network timeouts
│   │   │   ├── app_icons.dart                  # Centralized icon definitions
│   │   │   └── app_strings.dart                # Centralized UI string dictionary
│   │   ├── responsive/
│   │   │   ├── breakpoints.dart                # Mobile/Tablet/Desktop/Landscape breakpoints
│   │   │   ├── responsive_layout.dart          # Responsive widget wrappers
│   │   │   └── responsive_utils.dart           # BuildContext responsive extensions
│   │   ├── theme/
│   │   │   ├── app_colors.dart                 # Color palette (Primary, Critical, Warning, etc.)
│   │   │   ├── app_shadows.dart                # Elevation shadows and critical alert glow
│   │   │   ├── app_spacing.dart                # Standard padding and gap values
│   │   │   ├── app_theme.dart                  # Material 3 light & dark theme definitions
│   │   │   └── app_typography.dart             # Google Fonts (Inter / JetBrains Mono) typography
│   │   └── utils/
│   │       ├── formatters.dart                 # Value formatters (temperature, RH, dates, countdowns)
│   │       └── validators.dart                 # Form input validation rules (email, password, required)
│   ├── data/
│   │   ├── mock/
│   │   │   ├── mock_alerts.dart                # 10 realistic sample clinical alerts
│   │   │   ├── mock_analytics.dart             # Daily metrics, weekly trends, uptime generators
│   │   │   ├── mock_patients.dart              # 10 clinical test patients (ICU-101 to Ward-202)
│   │   │   └── mock_readings.dart              # Time-series synthetic sensor generators
│   │   └── models/
│   │       ├── alert.dart                      # Clinical alert model with JSON serialization
│   │       ├── device.dart                     # ESP32 hardware device representation
│   │       ├── doctor.dart                     # Clinician profile model
│   │       ├── heater_status.dart              # Operating mode, active flag, cycle durations
│   │       ├── patient.dart                    # Patient entity with clinical & device linkage
│   │       └── sensor_reading.dart             # Telemetry record (Temp, RH, AH, Heater, Timestamp)
│   ├── navigation/
│   │   ├── app_router.dart                     # GoRouter configuration with auth guard redirect
│   │   └── main_shell.dart                     # StatefulShellRoute with AdaptiveNav (Bottom Bar / Nav Rail)
│   ├── providers/
│   │   ├── alert_provider.dart                 # 3-second alert polling, acknowledgement & dismissal
│   │   ├── auth_provider.dart                  # Authentication state & mock session handling
│   │   ├── monitoring_provider.dart            # Live patient polling (3s), history buffer, pause/resume
│   │   ├── patient_provider.dart               # Patient registry caching, search, status filtering, add/edit
│   │   └── theme_provider.dart                 # Light / Dark mode toggle
│   ├── screens/
│   │   ├── alerts/
│   │   │   ├── alert_center_screen.dart        # Severity-filtered alert management list
│   │   │   └── notifications_screen.dart       # Notification drawer with mark-all-read
│   │   ├── analytics/
│   │   │   └── analytics_screen.dart           # Hospital-wide statistical trends and charts
│   │   ├── auth/
│   │   │   └── login_screen.dart               # Clinician login form with email & password validation
│   │   ├── dashboard/
│   │   │   └── dashboard_screen.dart           # Multi-patient monitoring cards, search & filter chips
│   │   ├── heater/
│   │   │   └── heater_control_screen.dart      # Condensation heater status, mode switch & cycle timer
│   │   ├── monitoring/
│   │   │   └── live_monitoring_screen.dart     # Single patient live charts (Temp, RH, AH), active alerts
│   │   ├── patient/
│   │   │   ├── add_patient_screen.dart         # Register/edit patient form, room, ESP32 device ID, photo
│   │   │   └── patient_history_screen.dart     # Historical telemetry averages & heater duty cycle
│   │   ├── profile/
│   │   │   └── profile_screen.dart             # Clinician profile, photo picker, theme switch, logout
│   │   └── splash/
│   │       └── splash_screen.dart              # Animated splash screen with 3s redirect
│   ├── services/
│   │   ├── alert_api_service.dart              # HTTP service: GET /alerts, /patient/{id}, PUT /update, DELETE /{id}
│   │   ├── patient_api_service.dart            # HTTP service: GET /patients, POST /patients, PUT /patients/{id}
│   │   └── sensor_api_service.dart             # HTTP service: GET /sensor, /latest/{id}, /history/{id}, POST /sensor
│   └── widgets/
│       ├── alerts/
│       ├── charts/
│       ├── common/
│       ├── heater/
│       └── patient/
```

### 1.2 Dependencies in `pubspec.yaml`
- `sdk: ^3.12.2` (Dart 3 / Flutter 3)
- `provider: ^6.1.2`: Core state management pattern (`ChangeNotifierProvider`, `ChangeNotifierProxyProvider`).
- `go_router: ^17.3.0`: Declarative routing, auth redirect guards, and nested `StatefulShellRoute`.
- `http: ^1.2.1`: REST communication client with manual JSON serialization.
- `fl_chart: ^0.70.2`: Dynamic canvas line charts and bar charts.
- `flutter_animate: ^4.5.2`: UI transitions and micro-animations.
- `intl: ^0.20.1`: Date/time formatting.
- `shimmer: ^3.0.0`: Skeleton loading placeholders.
- `google_fonts: ^6.2.1`: Medical typography (`Inter`, `JetBrains Mono`).
- `image_picker: ^1.2.2`: Camera and gallery photo selection.

### 1.3 State Management & Architecture Patterns
- **Provider Architecture:** The application uses pure `ChangeNotifier` providers with reactive proxy relationships.
  - `AlertProvider` depends on `PatientProvider` via `ChangeNotifierProxyProvider` to enrich numeric `patientId` records with human-readable patient names and room numbers.
  - `MonitoringProvider` depends on `PatientProvider` to look up assigned patient metadata and propagate real-time status updates back to the global list.
- **Polling Strategy:**
  - `AlertProvider`: Recurring `Timer.periodic(const Duration(seconds: 3))` polling `/alerts`.
  - `MonitoringProvider`: Recurring `Timer.periodic(const Duration(seconds: 3))` polling `/sensor/latest/{patientId}`.
  - `PatientProvider`: On initialization, it fetches `/patients` and concurrently queries `/sensor/latest/{patientId}` for each patient to populate the dashboard metrics.

### 1.4 Verified Telemetry Differences: Expected vs. Actual

| Field Name | User's Preliminary Spec | Verified Flutter Implementation (`SensorReading`) | Architectural Discrepancy & Finding |
|---|---|---|---|
| `id` | Not mentioned | `String? id` (numeric in JSON) | Database primary key (e.g. `Long id`). |
| `timestamp` | Inferred | `DateTime timestamp` | Serialized as ISO-8601 string without trailing `'Z'` (`LocalDateTime`). |
| `temperature` | Expected | `double temperature` (°C) | Fully verified. Expected range 20.0°C – 45.0°C. |
| `relativeHumidity` | Expected | `double relativeHumidity` (%) | Fully verified. Expected range 0.0% – 100.0%. |
| `absoluteHumidity` | Expected | `double absoluteHumidity` (g/m³) | Fully verified. Computed or sensed. Range 0 – 50 g/m³. |
| `heaterStatus` | Expected | `int heaterStatus` | Flutter model explicitly comments: `Spring Boot expects Integer` (0 = OFF, 1 = ON). |
| `signalStrength` | Expected | `int signalStrength` (dBm) | In Flutter: `signalStrength: -50, // Not from DB`. The current frontend model has a placeholder and does not persist or receive Wi-Fi RSSI from the existing backend endpoints. |
| `patientId` vs `deviceId` | Expected `deviceId` | `String? patientId` in `SensorReading`; `deviceId` in `Patient` | **Critical finding:** In `SensorReading.toJson()`, the payload sends `patientId`, not `deviceId`. However, the ESP32 hardware transmits `deviceId` (e.g., `ESP-A4F2`), not a patient database ID. The backend must map incoming telemetry with `deviceId` to the currently admitted `patientId`. |

---

## 2. PHASE 2 — FUNCTIONAL REQUIREMENTS ANALYSIS

### 2.1 Screen-by-Screen Breakdown

#### 1. Splash Screen (`/splash`)
- **Purpose:** Brand identification and initialization of application state.
- **User Interactions:** None (automatic 3-second transition).
- **Input Fields:** None.
- **Displayed Information:** HumiView logo, app name, healthcare tagline, linear loading progress bar.
- **Data Required from Backend:** None (could optionally ping healthcheck endpoint `/actuator/health`).
- **Actions Requiring Backend Processing:** None.
- **Validation Requirements:** None.
- **Error & Loading States:** Local linear progress animation.
- **Dependencies:** Routes to `/login` via GoRouter redirect or timer.

#### 2. Login Screen (`/login`)
- **Purpose:** Clinician authentication and access control.
- **User Interactions:** Enter email/password, toggle password visibility, toggle Remember Me, click "Forgot Password", click "Login".
- **Input Fields:** Email (`TextEditingController`), Password (`TextEditingController`), Remember Me (`Checkbox`).
- **Displayed Information:** Hospital branding, login card, error feedback.
- **Data Required from Backend:** Clinician credentials verification, JWT token, user profile (name, role, hospital, unit).
- **Actions Requiring Backend Processing:** Authenticate user, issue session/token.
- **Validation Requirements:** Email regex match, password length $\ge 6$.
- **Error & Loading States:** Loading spinner on `AppButton`, SnackBar on failure.
- **Dependencies:** `AuthProvider`; routes to `/dashboard` upon success.

#### 3. Dashboard Screen (`/dashboard`)
- **Purpose:** Primary ward view showing all admitted patients, their current status, live metrics, and active notifications.
- **User Interactions:** Search by name/room/device, filter by clinical status (All, Critical, Warning, Stable, Offline), pull-to-refresh, click patient card to navigate to live monitoring, click notification bell to open notifications drawer, click FAB to add patient.
- **Input Fields:** Search query text input.
- **Displayed Information:** Doctor greeting ("Dr. Lenin Babu, JIPMER, ICU Unit"), unread alert counter badge, filter chips, patient list/grid with avatars, room numbers, device IDs, connection badges, temperature, RH, heater indicators.
- **Data Required from Backend:** List of all patients (`GET /patients`), latest telemetry for each patient (`GET /sensor/latest/{patientId}`), unread alert count (`GET /alerts`).
- **Actions Requiring Backend Processing:** Query patient list and aggregate status.
- **Validation Requirements:** Real-time search query filtering.
- **Error & Loading States:** 5-card shimmer placeholder during load; `EmptyState` widget when empty; pull-to-refresh indicator.
- **Dependencies:** `PatientProvider`, `AlertProvider`; routes to `/monitoring/:id`, `/notifications`, `/add-patient`.

#### 4. Live Monitoring Screen (`/monitoring/:id`)
- **Purpose:** Real-time clinical telemetry streaming for an individual patient.
- **User Interactions:** Play/Pause polling toggle, select time-range button (1H, 6H, 24H), zoom button (opens full-screen modal chart), horizontal drag on chart to inspect historical timestamps, acknowledge alert button, navigate to History (`/history/:id`), navigate to Heater Control (`/heater/:id`).
- **Input Fields:** Time-range selector (1H / 6H / 24H).
- **Displayed Information:** Patient header (name, age, room, device, connection status), live metrics (Temp, RH, AH with critical threshold coloring), pulsing heater status card ("Heater ON" / "Heater OFF"), 3 interactive live line charts (`fl_chart`), active alerts section for this patient.
- **Data Required from Backend:** Historical readings buffer (`GET /sensor/history/{patientId}`), recurring latest reading (`GET /sensor/latest/{patientId}`), active patient alerts (`GET /alerts`).
- **Actions Requiring Backend Processing:** 3-second telemetry polling, alert acknowledgement (`PUT /alerts/update`).
- **Validation Requirements:** Patient ID must exist; auto-scale chart bounds if readings exceed standard clinical window.
- **Error & Loading States:** CircularProgressIndicator when patient is loading; connection error card when backend is unreachable; empty alerts card when stable.
- **Dependencies:** `MonitoringProvider`, `AlertProvider`, `PatientProvider`.

#### 5. Heater Control Screen (`/heater/:id`)
- **Purpose:** Dedicated management of the anti-condensation heating element for a patient's breathing tube.
- **User Interactions:** Toggle operating mode (Auto vs Manual), navigate back.
- **Input Fields:** Segmented button (`HeaterMode.auto` vs `HeaterMode.manual`).
- **Displayed Information:** Heater status text ("Active" / "Idle"), animated heater coil graphic (`HeaterAnimation`), cycle configuration ("Cycle: Every 30 min → ON for 20 sec"), next cycle countdown timer, cumulative runtime today.
- **Data Required from Backend:** Heater operating state, current mode, cycle parameters, activation history.
- **Actions Requiring Backend Processing:** Dispatch heater mode command (`POST /devices/{deviceId}/commands` or `PUT /patients/{id}/heater`).
- **Validation Requirements:** Patient validation.
- **Error & Loading States:** Fallback message "Patient data not available".
- **Dependencies:** `MonitoringProvider`.

#### 6. Patient History Screen (`/history/:id`)
- **Purpose:** Comprehensive historical telemetry analysis and clinical averages.
- **User Interactions:** Pull-to-refresh, inspect summary cards, navigate back.
- **Input Fields:** None (could add date-range picker).
- **Displayed Information:** Patient header, statistical averages (Average Temp, Average RH, Average AH), heater duty cycle percentage (% active time today), empty state if no history exists.
- **Data Required from Backend:** Patient historical readings (`GET /sensor/history/{patientId}`).
- **Actions Requiring Backend Processing:** Fetch chronologically ordered sensor records.
- **Validation Requirements:** Non-empty history list.
- **Error & Loading States:** Centered spinner while loading, error text with critical color on HTTP failure, `_buildEmptyState()` when empty.
- **Dependencies:** `PatientProvider`, `SensorApiService`.

#### 7. Alert Center Screen (`/alerts`) & Notifications Screen (`/notifications`)
- **Purpose:** Global alarm management across all ICU beds and devices.
- **User Interactions:** Filter by severity (All, Critical, Warning, Info), pull-to-refresh, swipe-to-dismiss alert tile (`Dismissible`), click "Acknowledge" checkmark button, click "Mark All as Read" in notification drawer.
- **Input Fields:** Severity filter chips.
- **Displayed Information:** List of clinical alerts, patient name, room number, timestamp, severity badge, message, acknowledge/dismiss actions.
- **Data Required from Backend:** Global alerts list (`GET /alerts`).
- **Actions Requiring Backend Processing:** 3-second polling, acknowledge alert (`PUT /alerts/update`), dismiss alert (`DELETE /alerts/{id}` or `PUT /alerts/update`).
- **Validation Requirements:** None.
- **Error & Loading States:** Centered spinner; `cloud_off` icon with retry button on network error; `EmptyState` when zero alerts.
- **Dependencies:** `AlertProvider`, `PatientProvider`.

#### 8. Add / Edit Patient Screen (`/add-patient`)
- **Purpose:** Register a new ICU admission or modify existing patient demographic and hardware bindings.
- **User Interactions:** Upload/take patient photo, enter name, age, select admission date from DatePicker, enter room/ward number, assign ESP32 device ID, submit form.
- **Input Fields:** Name (`TextFormField`), Age (`TextFormField` numeric), Admission Date (`DatePicker`), Ward/Room (`TextFormField`), Device Name / ESP32 ID (`TextFormField`), Image Picker (`Camera` or `Gallery`).
- **Displayed Information:** Screen title ("Add Patient" / "Edit Patient"), avatar preview with edit badge, form inputs, submission button with loading state.
- **Data Required from Backend:** None for new patient; existing patient object if editing.
- **Actions Requiring Backend Processing:** Save patient (`POST /patients` or `PUT /patients/{id}`).
- **Validation Requirements:** Name required, room number required, device ID required, age must be numeric, date must be valid.
- **Error & Loading States:** Inline form validation errors, spinner inside button during submission, Red SnackBar on backend error, Green SnackBar on success.
- **Dependencies:** `PatientProvider`, `PatientApiService`.

#### 9. Analytics Screen (`/analytics`)
- **Purpose:** Aggregate ward-level clinical intelligence and equipment reliability metrics.
- **User Interactions:** Toggle time-range (Daily, Weekly, Monthly), click "Export" button.
- **Input Fields:** Segmented button.
- **Displayed Information:** 4 System KPI cards (Total Patients, Online Devices, Active Alerts, Avg Uptime %), Average Temperature Trend chart, Average RH Trend chart, Average AH Trend chart, Connection Stability bar chart, Heater Runtime bar chart.
- **Data Required from Backend:** Currently uses `MockAnalytics`! Requires aggregate analytics endpoint (`GET /analytics/summary`, `GET /analytics/trends`).
- **Actions Requiring Backend Processing:** Aggregate telemetry analytics across devices and date ranges.
- **Validation Requirements:** Valid date intervals.
- **Error & Loading States:** Responsive column/grid layout.
- **Dependencies:** Currently mock-only.

#### 10. Profile Screen (`/profile`)
- **Purpose:** Clinician profile details, app preferences, and session termination.
- **User Interactions:** Change profile picture (Camera/Gallery), toggle Push Notifications switch, toggle Dark/Light theme switch, navigate to Connected Devices, navigate to About, tap Logout with confirmation dialog.
- **Input Fields:** Switches, Photo picker.
- **Displayed Information:** Doctor avatar, full name, clinical title ("Senior Pulmonologist"), hospital name ("JIPMER"), app version ("Version 1.0.0").
- **Data Required from Backend:** Clinician profile information.
- **Actions Requiring Backend Processing:** Logout session invalidation (`POST /auth/logout`), profile image upload (`POST /users/profile-image`).
- **Validation Requirements:** Confirmation before logout.
- **Error & Loading States:** Confirmation AlertDialog.
- **Dependencies:** `AuthProvider`, `ThemeProvider`.

### 2.2 Requirements Categorization

```
+----------------------------------------------------------------------------------------------------+
|                                    REQUIREMENTS STATUS MATRIX                                      |
+----------------------------------+----------------------------------+------------------------------+
| 1. FULLY IMPLEMENTED (FLUTTER)   | 2. PARTIALLY IMPLEMENTED         | 3. MISSING / BACKEND NEEDED  |
+----------------------------------+----------------------------------+------------------------------+
| • Navigation & GoRouter routes   | • Authentication (UI works, but  | • Database persistence       |
| • Responsive UI (Mobile/Tablet)  |   AuthProvider uses mock delay)  | • Spring Boot REST backend   |
| • Patient listing & search/filter| • Heater Control (UI exists, but | • ESP32 ingestion endpoint   |
| • Patient Add/Edit forms & photos|   setHeaterMode only mutates     | • Device-to-Patient binding  |
| • Live Charts (fl_chart)         |   local memory; no API call)     | • Alert rule engine (temp/RH)|
| • Alert presentation & badges    | • Patient History (Averages      | • Real-time WebSocket/MQTT   |
| • Dark / Light Theme switching   |   work, but no date filters)     | • JWT security & passwords   |
| • Polling timers (3 seconds)     | • Wi-Fi signalStrength (model    | • Analytics summary API      |
| • HTTP client service classes    |   has field, but defaults to -50)| • Push notification service  |
+----------------------------------+----------------------------------+------------------------------+
```

---

## 3. PHASE 3 — BACKEND ARCHITECTURE DESIGN

### 3.1 Layered Architecture Pattern

The Spring Boot backend will be developed with clean separation of concerns, eliminating circular dependencies and unnecessary abstractions:

```
backend/
├── pom.xml
└── src/
    └── main/
        ├── java/
        │   └── com/humiview/backend/
        │       ├── HumiViewApplication.java
        │       ├── config/              # Security, CORS, OpenAPI/Swagger, Timezone, WebSocket/MQTT
        │       │   ├── SecurityConfig.java
        │       │   ├── CorsConfig.java
        │       │   ├── OpenApiConfig.java
        │       │   └── JacksonConfig.java
        │       ├── controller/          # REST API Controllers (HTTP request mapping & input validation)
        │       │   ├── AuthController.java
        │       │   ├── PatientController.java
        │       │   ├── SensorController.java
        │       │   ├── AlertController.java
        │       │   ├── DeviceController.java
        │       │   └── AnalyticsController.java
        │       ├── dto/                 # Request/Response Data Transfer Objects
        │       │   ├── request/
        │       │   │   ├── LoginRequest.java
        │       │   │   ├── PatientCreateRequest.java
        │       │   │   ├── PatientUpdateRequest.java
        │       │   │   ├── SensorReadingRequest.java
        │       │   │   ├── HeaterControlRequest.java
        │       │   │   └── DeviceRegisterRequest.java
        │       │   └── response/
        │       │       ├── AuthResponse.java
        │       │       ├── PatientResponse.java
        │       │       ├── SensorReadingResponse.java
        │       │       ├── AlertResponse.java
        │       │       ├── DeviceResponse.java
        │       │       └── AnalyticsSummaryResponse.java
        │       ├── entity/              # JPA Domain Entities (Database tables & relationships)
        │       │   ├── User.java
        │       │   ├── Patient.java
        │       │   ├── Device.java
        │       │   ├── SensorReading.java
        │       │   ├── Alert.java
        │       │   ├── DeviceThreshold.java
        │       │   └── HeaterLog.java
        │       ├── exception/           # Global exception handler & custom exceptions
        │       │   ├── GlobalExceptionHandler.java
        │       │   ├── ResourceNotFoundException.java
        │       │   ├── BadRequestException.java
        │       │   ├── DeviceOfflineException.java
        │       │   └── ErrorResponse.java
        │       ├── repository/         # Spring Data JPA Repositories (Database access)
        │       │   ├── UserRepository.java
        │       │   ├── PatientRepository.java
        │       │   ├── DeviceRepository.java
        │       │   ├── SensorReadingRepository.java
        │       │   ├── AlertRepository.java
        │       │   └── DeviceThresholdRepository.java
        │       ├── security/           # JWT filters, UserDetailsService, Token provider
        │       │   ├── JwtTokenProvider.java
        │       │   ├── JwtAuthenticationFilter.java
        │       │   └── CustomUserDetailsService.java
        │       └── service/            # Business logic, clinical thresholds, alert generation
        │           ├── AuthService.java
        │           ├── PatientService.java
        │           ├── SensorService.java
        │           ├── AlertService.java
        │           ├── DeviceService.java
        │           ├── HeaterControlService.java
        │           └── AnalyticsService.java
        └── resources/
            ├── application.yml
            ├── application-dev.yml
            ├── application-prod.yml
            └── db/migration/           # Flyway DB migration scripts (V1__init.sql)
```

### 3.2 Layer Responsibilities

1. **Controller Layer:** Handles incoming HTTP requests, validates `@Valid` DTO bodies, maps query parameters, and returns `ResponseEntity<T>` with standardized HTTP status codes.
2. **Service Layer:** Encapsulates business logic, transactions (`@Transactional`), clinical threshold evaluations (detecting critical temperature or high RH), automated alert creation, and device-to-patient binding.
3. **Repository Layer:** Extends `JpaRepository<Entity, ID>` for CRUD operations and custom native/JPQL queries with indexed lookups and pagination.
4. **Entity Layer:** JPA representations mapping directly to relational database tables with proper constraints, foreign keys, and indexes.
5. **DTO Layer:** Strict boundary objects decoupling internal database structures from client wire representations, ensuring backward compatibility with Flutter's expected JSON fields.
6. **Exception Layer:** Centralized `@RestControllerAdvice` converting exceptions into standardized, structured JSON errors (`status`, `error`, `message`, `timestamp`, `path`).
7. **Security Layer:** Stateless JWT authentication filter intercepting HTTP requests, validating signatures, and securing endpoints without session bloat.

---

## 4. PHASE 4 — COMPLETE REST API SPECIFICATION

The backend API is designed to preserve 100% compatibility with existing Flutter models and services while supplying the necessary endpoints for device telemetry, alerts, and management.

### 4.1 Master Endpoint Matrix

| # | Endpoint | HTTP Method | Category | Auth Required | Purpose | Consuming Flutter Component |
|---|---|---|---|---|---|---|
| 1 | `/patients` | `GET` | **Existing** | Yes | Retrieve all patients with status and room | `PatientApiService.getAllPatients()`, `DashboardScreen` |
| 2 | `/patients` | `POST` | **Existing** | Yes | Register a new ICU patient and assign device | `PatientApiService.savePatient()`, `AddPatientScreen` |
| 3 | `/patients/{id}` | `PUT` | **Existing** | Yes | Update patient demographics and room | `PatientApiService.updatePatient()`, `AddPatientScreen` |
| 4 | `/patients/{id}` | `GET` | **Required New** | Yes | Retrieve single patient profile by ID | `LiveMonitoringScreen`, `PatientHistoryScreen` |
| 5 | `/patients/{id}` | `DELETE` | **Optional Future**| Yes | Discharge/archive a patient | Ward discharge management |
| 6 | `/sensor` | `GET` | **Existing** | Yes | Retrieve all recent sensor readings | `SensorApiService.getAllReadings()` |
| 7 | `/sensor` | `POST` | **Existing** | No / API Key | Ingest telemetry from ESP32 or test client | `SensorApiService.saveReading()`, ESP32 Firmware |
| 8 | `/sensor/latest/{patientId}` | `GET` | **Existing** | Yes | Get the most recent telemetry record | `SensorApiService.getLatestReading()`, `MonitoringProvider` (3s poll) |
| 9 | `/sensor/history/{patientId}` | `GET` | **Existing** | Yes | Retrieve historical readings for charts | `SensorApiService.getPatientHistory()`, `LiveMonitoringScreen`, `PatientHistoryScreen` |
| 10| `/alerts` | `GET` | **Existing** | Yes | Retrieve all clinical alerts | `AlertApiService.getAllAlerts()`, `AlertProvider` (3s poll) |
| 11| `/alerts/patient/{patientId}` | `GET` | **Existing** | Yes | Retrieve alerts scoped to a specific patient | `AlertApiService.getAlertsByPatientId()`, `LiveMonitoringScreen` |
| 12| `/alerts/update` | `PUT` | **Existing** | Yes | Acknowledge or dismiss an alert | `AlertApiService.updateAlert()`, `AlertTile` |
| 13| `/alerts/{alertId}` | `DELETE` | **Existing** | Yes | Hard delete / clear dismissed alert | `AlertApiService.deleteAlert()`, `AlertCenterScreen` |
| 14| `/auth/login` | `POST` | **Required New** | No | Authenticate clinician & issue JWT | `AuthProvider.login()`, `LoginScreen` |
| 15| `/auth/me` | `GET` | **Required New** | Yes | Get logged-in clinician profile | `ProfileScreen`, `DashboardScreen` |
| 16| `/devices` | `GET` | **Required New** | Yes | List all registered ESP32 devices | `ConnectedDevicesScreen`, Device Selector |
| 17| `/devices/register` | `POST` | **Required New** | Yes | Provision new ESP32 serial number | Hardware provisioning |
| 18| `/devices/{deviceId}/heater` | `PUT` | **Required New** | Yes | Send heater mode command (Auto/Manual/Off)| `HeaterControlScreen`, `MonitoringProvider.setHeaterMode()` |
| 19| `/devices/{deviceId}/thresholds` | `PUT` | **Required New** | Yes | Configure temperature/RH limits | Threshold configuration |
| 20| `/analytics/summary` | `GET` | **Required New** | Yes | Ward KPIs (patients, uptime, active alarms)| `AnalyticsScreen` (replaces MockAnalytics) |

---

### 4.2 Detailed API Specifications with JSON Payloads

#### 1. Patient Ingestion & Query APIs

##### `GET /patients`
- **Purpose:** Fetches all currently registered/admitted patients.
- **Request Headers:** `Authorization: Bearer <JWT>`, `Accept: application/json`
- **Success Status:** `200 OK`
- **Response JSON:**
```json
[
  {
    "patientId": 1,
    "patientName": "Arjun Sharma",
    "imageUrl": "https://i.pravatar.cc/150?img=11",
    "age": 45,
    "admissionDate": "2026-11-10",
    "roomNumber": "ICU-101",
    "deviceId": "ESP-A4F2",
    "status": "stable"
  },
  {
    "patientId": 2,
    "patientName": "Priya Patel",
    "imageUrl": "https://i.pravatar.cc/150?img=5",
    "age": 38,
    "admissionDate": "2026-11-12",
    "roomNumber": "ICU-102",
    "deviceId": "ESP-B7D1",
    "status": "warning"
  }
]
```

##### `POST /patients`
- **Purpose:** Adopts a new patient into the ICU and binds them to an ESP32 hardware device.
- **Request Headers:** `Content-Type: application/json`, `Authorization: Bearer <JWT>`
- **Request JSON:**
```json
{
  "patientName": "Suresh Nair",
  "imageUrl": "",
  "age": 52,
  "admissionDate": "2026-11-18",
  "roomNumber": "ICU-107",
  "deviceId": "ESP-G5D7",
  "status": "stable"
}
```
- **Success Status:** `201 Created`
- **Response JSON:**
```json
{
  "patientId": 7,
  "patientName": "Suresh Nair",
  "imageUrl": "",
  "age": 52,
  "admissionDate": "2026-11-18",
  "roomNumber": "ICU-107",
  "deviceId": "ESP-G5D7",
  "status": "stable"
}
```

##### `PUT /patients/{id}`
- **Purpose:** Updates demographic details or device reassignment for patient with database ID `{id}`.
- **Request Headers:** `Content-Type: application/json`, `Authorization: Bearer <JWT>`
- **Request JSON:**
```json
{
  "patientId": 7,
  "patientName": "Suresh Nair",
  "imageUrl": "https://i.pravatar.cc/150?img=14",
  "age": 53,
  "admissionDate": "2026-11-18",
  "roomNumber": "ICU-107-B",
  "deviceId": "ESP-G5D7",
  "status": "stable"
}
```
- **Success Status:** `200 OK`

---

#### 2. Sensor Telemetry APIs

##### `POST /sensor`
- **Purpose:** Endpoint invoked by the ESP32-C3 microcontroller (or test harnesses) to transmit environmental readings.
- **Request Headers:** `Content-Type: application/json`, `X-Device-Token: <DEVICE_SECRET>` (optional for device auth)
- **Request JSON:**
```json
{
  "deviceId": "ESP-A4F2",
  "temperature": 36.8,
  "relativeHumidity": 64.2,
  "absoluteHumidity": 14.5,
  "heaterStatus": 0,
  "signalStrength": -48,
  "timestamp": "2026-11-18T11:15:30"
}
```
*(Note: To remain backward-compatible with Flutter's current `SensorReading.toJson()`, the backend accepts either `deviceId` or numeric `patientId`)*.
- **Success Status:** `201 Created`
- **Response JSON:**
```json
{
  "id": 10452,
  "patientId": 1,
  "temperature": 36.8,
  "relativeHumidity": 64.2,
  "absoluteHumidity": 14.5,
  "heaterStatus": 0,
  "timestamp": "2026-11-18T11:15:30"
}
```

##### `GET /sensor/latest/{patientId}`
- **Purpose:** Returns the single latest sensor reading for a specific patient. Polled every 3 seconds by `MonitoringProvider`.
- **Request Headers:** `Authorization: Bearer <JWT>`, `Accept: application/json`
- **Success Status:** `200 OK` (or `204 No Content` / `null` if no readings exist yet)
- **Response JSON:**
```json
{
  "id": 10452,
  "patientId": 1,
  "temperature": 36.8,
  "relativeHumidity": 64.2,
  "absoluteHumidity": 14.5,
  "heaterStatus": 0,
  "timestamp": "2026-11-18T11:15:30"
}
```

##### `GET /sensor/history/{patientId}`
- **Purpose:** Returns historical readings for charts on `LiveMonitoringScreen` and statistics on `PatientHistoryScreen`.
- **Query Parameters:** `?limit=100&timeRangeMinutes=60` (optional)
- **Success Status:** `200 OK`
- **Response JSON:**
```json
[
  {
    "id": 10352,
    "patientId": 1,
    "temperature": 36.4,
    "relativeHumidity": 61.0,
    "absoluteHumidity": 13.8,
    "heaterStatus": 0,
    "timestamp": "2026-11-18T10:15:30"
  },
  {
    "id": 10452,
    "patientId": 1,
    "temperature": 36.8,
    "relativeHumidity": 64.2,
    "absoluteHumidity": 14.5,
    "heaterStatus": 0,
    "timestamp": "2026-11-18T11:15:30"
  }
]
```

---

#### 3. Alert Management APIs

##### `GET /alerts`
- **Purpose:** Retrieves all global active and acknowledged clinical alerts. Polled every 3 seconds by `AlertProvider`.
- **Success Status:** `200 OK`
- **Response JSON:**
```json
[
  {
    "id": 101,
    "patientId": 3,
    "patientName": "Rajesh Kumar",
    "type": "General",
    "message": "Critical: Temperature exceeded 39.5°C threshold",
    "severity": "critical",
    "acknowledged": false,
    "timestamp": "2026-11-18T11:14:00"
  },
  {
    "id": 102,
    "patientId": 2,
    "patientName": "Priya Patel",
    "type": "General",
    "message": "Warning: Relative humidity above 75% — heater activated",
    "severity": "warning",
    "acknowledged": true,
    "timestamp": "2026-11-18T11:05:00"
  }
]
```

##### `PUT /alerts/update`
- **Purpose:** Persists alert state mutations when a nurse/doctor acknowledges or dismisses an alarm.
- **Request Headers:** `Content-Type: application/json`, `Authorization: Bearer <JWT>`
- **Request JSON:**
```json
{
  "id": 101,
  "patientId": 3,
  "type": "General",
  "message": "Critical: Temperature exceeded 39.5°C threshold",
  "severity": "critical",
  "timestamp": "2026-11-18T11:14:00",
  "acknowledged": true
}
```
- **Success Status:** `200 OK`
- **Response JSON:** Returns the updated alert object.

##### `DELETE /alerts/{alertId}`
- **Purpose:** Deletes or permanently dismisses an alert record.
- **Success Status:** `204 No Content` or `200 OK`

---

#### 4. Clinician Authentication & Device Control APIs

##### `POST /auth/login`
- **Purpose:** Authenticates hospital staff credentials and issues access tokens.
- **Request JSON:**
```json
{
  "email": "doctor@hospital.com",
  "password": "password123"
}
```
- **Success Status:** `200 OK`
- **Response JSON:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxIiwicm9sZSI6IkRPQ1RPUiIsImV4cCI6MTgwMDAwMDAwMH0...",
  "tokenType": "Bearer",
  "user": {
    "id": 1,
    "name": "Dr. Lenin Babu",
    "email": "doctor@hospital.com",
    "specialization": "Senior Pulmonologist",
    "hospital": "JIPMER, Puducherry",
    "unit": "ICU Unit"
  }
}
```

##### `PUT /devices/{deviceId}/heater`
- **Purpose:** Directly commands the condensation heater state on the ESP32.
- **Request Headers:** `Content-Type: application/json`, `Authorization: Bearer <JWT>`
- **Request JSON:**
```json
{
  "mode": "manual",
  "isActive": true,
  "durationSeconds": 20
}
```
- **Success Status:** `200 OK`
- **Response JSON:**
```json
{
  "deviceId": "ESP-A4F2",
  "heaterMode": "manual",
  "isActive": true,
  "updatedAt": "2026-11-18T11:16:00"
}
```

---

## 5. PHASE 5 — DATABASE ARCHITECTURE & SCHEMA DESIGN

### 5.1 Database Technology Recommendation: PostgreSQL

#### Evaluation of Options:
1. **MySQL (Mentioned in legacy README):**
   - *Limitations:* Inferior time-series analytics, lack of partial indexes, slower window aggregate computations across millions of sensor rows.
2. **Supabase (Managed PostgreSQL):**
   - *Strengths:* Built on top of PostgreSQL, provides instant Realtime WebSockets and auto-generated REST/GraphQL.
   - *Evaluation:* Excellent if using serverless frontend-direct architecture, but since this project requires a robust enterprise Spring Boot layer with clinical validation and device protocol adapters, using raw Supabase PostgREST bypasses the Spring backend. However, **Supabase's underlying PostgreSQL database** (or self-hosted PostgreSQL) is the premier database engine.
3. **PostgreSQL 16+ (Recommended Standard):**
   - **Technical Justification:**
     - **Time-Series Optimization:** PostgreSQL supports declarative table partitioning by timestamp range (e.g. weekly or monthly partitions for `sensor_readings`), preventing query degradation as readings scale into millions.
     - **BRIN (Block Range Indexing):** Perfect for sequential chronological sensor telemetry, using a fraction of the RAM of standard B-tree indexes.
     - **Full ACID & Foreign Key Guarantees:** Ensures patients, medical alerts, and device IDs maintain relational integrity.
     - **Spring Data JPA & Flyway Compatibility:** First-class support in Spring Boot 3 with automated schema migrations.

---

### 5.2 Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    USERS ||--o{ PATIENTS : "supervises"
    DEVICES ||--o| PATIENTS : "assigned to"
    DEVICES ||--o{ SENSOR_READINGS : "publishes"
    PATIENTS ||--o{ SENSOR_READINGS : "has historical"
    PATIENTS ||--o{ ALERTS : "triggers"
    DEVICES ||--o{ HEATER_LOGS : "executes"
    DEVICES ||--o| DEVICE_THRESHOLDS : "configured with"

    USERS {
        bigint id PK
        varchar email UK
        varchar password_hash
        varchar full_name
        varchar specialization
        varchar hospital
        varchar role
        timestamp created_at
    }

    DEVICES {
        varchar device_id PK "e.g. ESP-A4F2"
        varchar serial_number UK
        varchar firmware_version
        varchar connection_type "wifi / usb"
        boolean is_connected
        integer signal_strength "dBm"
        timestamp last_seen
        varchar api_secret_key
    }

    PATIENTS {
        bigint id PK
        varchar name
        varchar image_url
        integer age
        date admission_date
        varchar room_number
        varchar device_id FK UK
        varchar status "stable / warning / critical / offline"
        bigint doctor_id FK
        timestamp created_at
        timestamp updated_at
    }

    SENSOR_READINGS {
        bigint id PK
        bigint patient_id FK
        varchar device_id FK
        double_precision temperature
        double_precision relative_humidity
        double_precision absolute_humidity
        integer heater_status "0 or 1"
        integer signal_strength
        timestamp recorded_at
    }

    ALERTS {
        bigint id PK
        bigint patient_id FK
        varchar type
        varchar message
        varchar severity "critical / warning / info"
        varchar status "open / acknowledged / dismissed"
        boolean acknowledged
        timestamp triggered_at
        timestamp resolved_at
    }

    DEVICE_THRESHOLDS {
        bigint id PK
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

    HEATER_LOGS {
        bigint id PK
        varchar device_id FK
        bigint patient_id FK
        varchar trigger_mode "auto / manual"
        timestamp started_at
        timestamp ended_at
        integer duration_seconds
    }
```

---

### 5.3 PostgreSQL Table Definitions & Indexing Strategy

```sql
-- 1. Clinicians & System Users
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

-- 2. IoT Hardware Registry
CREATE TABLE devices (
    device_id VARCHAR(50) PRIMARY KEY, -- Matches ESP-A4F2
    serial_number VARCHAR(100) NOT NULL UNIQUE,
    firmware_version VARCHAR(20) DEFAULT '1.0.0',
    connection_type VARCHAR(20) DEFAULT 'wifi',
    is_connected BOOLEAN DEFAULT FALSE,
    signal_strength INTEGER DEFAULT -50,
    last_seen TIMESTAMP WITH TIME ZONE,
    api_secret_key VARCHAR(255),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- 3. Admitted Patients
CREATE TABLE patients (
    id BIGSERIAL PRIMARY KEY,
    patient_name VARCHAR(150) NOT NULL,
    image_url TEXT,
    age INTEGER,
    admission_date DATE,
    room_number VARCHAR(50) NOT NULL,
    device_id VARCHAR(50) UNIQUE REFERENCES devices(device_id) ON DELETE SET NULL,
    status VARCHAR(30) NOT NULL DEFAULT 'stable',
    doctor_id BIGINT REFERENCES users(id),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- 4. High-Volume Telemetry Table (Partitioned by Month)
CREATE TABLE sensor_readings (
    id BIGSERIAL,
    patient_id BIGINT NOT NULL REFERENCES patients(id) ON DELETE CASCADE,
    device_id VARCHAR(50) REFERENCES devices(device_id),
    temperature DOUBLE PRECISION NOT NULL,
    relative_humidity DOUBLE PRECISION NOT NULL,
    absolute_humidity DOUBLE PRECISION NOT NULL,
    heater_status INTEGER NOT NULL DEFAULT 0,
    signal_strength INTEGER DEFAULT -50,
    recorded_at TIMESTAMP NOT NULL,
    PRIMARY KEY (id, recorded_at)
) PARTITION BY RANGE (recorded_at);

-- Partition Examples
CREATE TABLE sensor_readings_2026_11 PARTITION OF sensor_readings
    FOR VALUES FROM ('2026-11-01 00:00:00') TO ('2026-12-01 00:00:00');
CREATE TABLE sensor_readings_2026_12 PARTITION OF sensor_readings
    FOR VALUES FROM ('2026-12-01 00:00:00') TO ('2027-01-01 00:00:00');

-- 5. Clinical Alerts Table
CREATE TABLE alerts (
    id BIGSERIAL PRIMARY KEY,
    patient_id BIGINT NOT NULL REFERENCES patients(id) ON DELETE CASCADE,
    alert_type VARCHAR(50) NOT NULL DEFAULT 'General',
    message TEXT NOT NULL,
    severity VARCHAR(20) NOT NULL, -- critical, warning, info
    status VARCHAR(20) NOT NULL DEFAULT 'open', -- open, acknowledged, dismissed
    acknowledged BOOLEAN NOT NULL DEFAULT FALSE,
    triggered_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    resolved_at TIMESTAMP
);

-- 6. Operational Thresholds per Device
CREATE TABLE device_thresholds (
    id BIGSERIAL PRIMARY KEY,
    device_id VARCHAR(50) NOT NULL UNIQUE REFERENCES devices(device_id) ON DELETE CASCADE,
    temp_min DOUBLE PRECISION DEFAULT 35.0,
    temp_max DOUBLE PRECISION DEFAULT 39.0,
    rh_min DOUBLE PRECISION DEFAULT 30.0,
    rh_max DOUBLE PRECISION DEFAULT 85.0,
    ah_min DOUBLE PRECISION DEFAULT 10.0,
    ah_max DOUBLE PRECISION DEFAULT 30.0,
    heater_cycle_interval_sec INTEGER DEFAULT 1800, -- 30 minutes
    heater_active_duration_sec INTEGER DEFAULT 20   -- 20 seconds
);

-- 7. Heater Activation Logs
CREATE TABLE heater_logs (
    id BIGSERIAL PRIMARY KEY,
    device_id VARCHAR(50) NOT NULL REFERENCES devices(device_id) ON DELETE CASCADE,
    patient_id BIGINT REFERENCES patients(id),
    trigger_mode VARCHAR(20) NOT NULL DEFAULT 'auto', -- auto, manual
    started_at TIMESTAMP NOT NULL,
    ended_at TIMESTAMP,
    duration_seconds INTEGER
);

-- ─── INDEXING STRATEGY ────────────────────────────────────────────────────────
-- B-Tree for frequent foreign key joins
CREATE INDEX idx_patients_device_id ON patients(device_id);
CREATE INDEX idx_patients_status ON patients(status);

-- Composite Index for fast Latest Reading lookups
CREATE INDEX idx_sensor_patient_time ON sensor_readings (patient_id, recorded_at DESC);

-- BRIN Index for large chronological table scans
CREATE INDEX idx_sensor_recorded_at_brin ON sensor_readings USING BRIN (recorded_at);

-- Alerts indexing for unread and open query filtering
CREATE INDEX idx_alerts_patient_status ON alerts(patient_id, acknowledged, severity);
CREATE INDEX idx_alerts_triggered_at ON alerts(triggered_at DESC);
```

---

## 6. PHASE 6 — IOT COMMUNICATION ARCHITECTURE

### 6.1 Architectural Data Flow: Hardware to Flutter

```mermaid
sequenceDiagram
    autonumber
    participant ESP as ESP32-C3 & SHT85
    participant BE as Spring Boot Backend
    participant DB as PostgreSQL Database
    participant FL as Flutter App

    Note over ESP: Reads SHT85 (Temp & RH)<br/>Computes Absolute Humidity (AH)<br/>Updates local OLED Display
    
    ESP->>BE: POST /sensor (Telemetry JSON + deviceId)
    activate BE
    BE->>DB: Lookup Patient mapped to deviceId
    BE->>DB: INSERT into sensor_readings
    
    alt Temp > 39.0°C or RH > 85.0% (Critical Alarm)
        BE->>DB: INSERT into alerts (severity=critical)
        BE->>DB: UPDATE patients SET status='critical'
    end
    
    BE-->>ESP: 201 Created {heaterMode: "auto", triggerHeater: false}
    deactivate BE
    
    loop Every 3 seconds (Live Polling)
        FL->>BE: GET /sensor/latest/{patientId}
        BE->>DB: SELECT * FROM sensor_readings WHERE patient_id=? ORDER BY recorded_at DESC LIMIT 1
        BE-->>FL: 200 OK (Latest SensorReading JSON)
        
        FL->>BE: GET /alerts
        BE->>DB: SELECT * FROM alerts WHERE acknowledged=false ORDER BY triggered_at DESC
        BE-->>FL: 200 OK (Alerts List JSON)
    end
```

### 6.2 Communication Protocol Evaluation

| Protocol | ESP32 to Backend | Backend to Flutter | Latency | Complexity | Recommendation for HumiView |
|---|---|---|---|---|---|
| **REST (HTTP/1.1)** | Excellent (HTTP POST) | Good (Polling 3s) | ~200ms | **Low (Current)** | **Phase 1 Foundation.** Already coded in Flutter; simple to deploy on local hospital network. |
| **MQTT** | Ideal (Pub/Sub broker) | Requires Bridge | < 50ms | Medium | **Phase 2 IoT Upgrade.** Best for ESP32 battery and cellular resilience; requires Mosquitto broker. |
| **WebSockets / STOMP** | Heavy on microcontroller | Ideal (Instant push) | < 20ms | Medium | **Phase 2 Frontend Upgrade.** Replaces 3-second HTTP polling with true instant push alerts in Flutter. |

**Recommended Strategy:**
1. **Immediate Phase:** Implement the Spring Boot REST endpoints (`POST /sensor`, `GET /sensor/latest/{id}`, `GET /alerts`). This immediately unlocks 100% of the existing Flutter app functionality without rewriting the mobile client.
2. **Seamless Upgrade Path:** Introduce Spring WebSocket (`spring-boot-starter-websocket`) with STOMP topic `/topic/patient/{id}` so Flutter can listen for real-time spikes without polling loops.

### 6.3 Microcontroller Responsibilities & Offline Resilience
1. **Sensor Acquisition:** SHT85 sampled every 1000ms over I2C.
2. **Absolute Humidity Calculation:**
   $$\text{AH } (g/m^3) = \frac{216.7 \times \left(\frac{\text{RH}}{100}\right) \times 6.112 \times \exp\left(\frac{17.62 \times T}{243.12 + T}\right)}{273.15 + T}$$
3. **Local OLED Display:** Always displays live values locally regardless of Wi-Fi status, ensuring patient safety even during complete network failure.
4. **Local Hardware Condensation Protection:** If RH > 80% and mode is `AUTO`, ESP32 drives the heating MOSFET independently of the cloud, preventing circuit water accumulation.
5. **Offline Ring Buffer (SD / Flash):** If Wi-Fi fails, ESP32 buffers readings locally (up to 2 hours) and flushes them in batches upon reconnection with their original timestamps.

---

## 7. PHASE 7 — FLUTTER-BACKEND INTEGRATION PLAN

### 7.1 Existing Code Audit & Integration Points

```
+--------------------------------------------------------------------------------------------------------+
|                                FLUTTER SCREEN INTEGRATION AUDIT                                        |
+--------------------------+-----------------------+-----------------------------------------------------+
| Screen                   | Current Status        | Concrete Required Changes                           |
+--------------------------+-----------------------+-----------------------------------------------------+
| LoginScreen              | Mock 2s timer         | Connect AuthProvider to POST /auth/login, save JWT. |
| DashboardScreen          | Integrated with /     | Fully functional; ensure backend returns patientId  |
|                          | patients & sensor     | as integer and ISO timestamps without 'Z'.          |
| LiveMonitoringScreen     | Polling every 3s via  | Connect heater command toggle; replace 3s timer     |
|                          | SensorApiService      | with optional WebSocket subscription in Phase 2.    |
| HeaterControlScreen      | Local state only      | Add HTTP call to PUT /devices/{id}/heater.          |
| PatientHistoryScreen     | Fetches /sensor/      | Add date filter query parameters (?days=7).         |
|                          | history/{id}          |                                                     |
| AlertCenterScreen        | Polling /alerts (3s)  | Fully functional; backend must support PUT /update. |
| AddPatientScreen         | POST & PUT to         | Add backend device validation check.                |
|                          | /patients             |                                                     |
| AnalyticsScreen          | MockAnalytics.dart    | Replace mock classes with AnalyticsApiService.      |
| ProfileScreen            | Local UI              | Connect to GET /auth/me and photo upload.           |
+--------------------------+-----------------------+-----------------------------------------------------+
```

### 7.2 Safe Dynamic Model Serialization

The Flutter models have specific expectations that the Spring Boot backend must honor:

1. **`SensorReading.toJson()` & `fromJson()`:**
   - Strips `'Z'` from ISO string: Spring Boot should parse `LocalDateTime` without timezone or serialize as standard ISO `yyyy-MM-dd'T'HH:mm:ss`.
   - `heaterStatus` is `Integer` (0 or 1).
   - `temperature`, `relativeHumidity`, `absoluteHumidity` are floating-point numbers.
2. **`Alert.toJson()` & `fromJson()`:**
   - Field `acknowledged` is a boolean.
   - Field `severity` is lowercase string (`critical`, `warning`, `info`).
   - Field `type` is string (`General`).
3. **`Patient.toJson()` & `fromJson()`:**
   - Accepts both `id` and `patientId` interchangeably.
   - `admissionDate` formatted as `yyyy-MM-dd`.

---

## 8. PHASE 8 — SECURITY, QUALITY & PRODUCTION READINESS

1. **Authentication & Authorization:**
   - Spring Security 6 with stateless JWT Bearer token validation.
   - BCrypt password hashing ($12$ rounds minimum) for all clinician accounts.
   - Role-Based Access Control (`ROLE_DOCTOR`, `ROLE_NURSE`, `ROLE_ADMIN`).
2. **IoT Device Authentication:**
   - Devices authenticate via pre-shared secret token in header: `X-Device-Token: <SECRET_KEY>`.
   - In production, Mutual TLS (mTLS) with device certificates.
3. **CORS Configuration:**
   - Permissive CORS for development (`*`), locked down to Flutter app domain / host IP in production.
4. **Secrets Management:**
   - Zero hardcoded passwords or API keys in Flutter or Git repository.
   - Environment variables for `DB_USERNAME`, `DB_PASSWORD`, `JWT_SECRET`.
5. **Audit Logging:**
   - Standardized SLF4J / Logback logging for all clinical alert acknowledgements, heater toggles, and login attempts.

---

## 9. PHASE 9 — TESTING STRATEGY

### 9.1 Test Pyramid Overview
- **Backend Unit Tests (JUnit 5 + Mockito):** Test service layer business logic, threshold violations, and alert triggers.
- **Backend Integration Tests (`@SpringBootTest` + Testcontainers PostgreSQL):** Test real database queries, partitioning, and repository constraints.
- **REST API Contract Tests (MockMvc):** Validate exact JSON structure matches Flutter's `fromJson()` parsers.
- **Flutter Unit & Widget Tests:** Test `PatientProvider`, `AlertProvider`, and widget rendering under critical alarm states.
- **End-to-End Simulation:** Python script streaming 1 reading every second to verify high-throughput ingestion without dropping packets.

---

## 10. PHASE 10 — IMPLEMENTATION ROADMAP SUMMARY

```mermaid
flowchart TD
    P1["Phase 1: Environment & Architecture Approval"] --> P2["Phase 2: Database Setup & Migrations (PostgreSQL)"]
    P2 --> P3["Phase 3: Spring Boot Project Scaffolding"]
    P3 --> P4["Phase 4: JPA Entities & Repositories"]
    P4 --> P5["Phase 5: Business Services & Clinical Rules"]
    P5 --> P6["Phase 6: REST Controllers & DTO Validation"]
    P6 --> P7["Phase 7: Security & JWT Implementation"]
    P7 --> P8["Phase 8: API Integration Testing (Postman)"]
    P8 --> P9["Phase 9: Flutter App End-to-End Connection"]
    P9 --> P10["Phase 10: ESP32 Hardware Integration"]
    P10 --> P11["Phase 11: Production Hardening & Deployment"]
```

*(Full step-by-step roadmap with deliverables and completion criteria is detailed in `IMPLEMENTATION_ROADMAP.md`)*.

---

## 11. RISKS, DEPENDENCIES & UNRESOLVED QUESTIONS

### 11.1 Key Technical Risks & Mitigations
1. **Risk:** 3-second HTTP polling from multiple tablet devices may overload a low-resource backend server.  
   *Mitigation:* Highly indexed composite queries (`patient_id, recorded_at DESC`), in-memory caching of the latest reading with Caffeine/Redis, and eventual migration to WebSockets.
2. **Risk:** ESP32 disconnects during ICU monitoring, leaving stale data on the dashboard.  
   *Mitigation:* Backend heartbeat monitor: if no telemetry received for $> 30$ seconds, backend automatically sets device to `offline` and generates a `warning` or `critical` disconnection alert.
3. **Risk:** Hardware clock drift on ESP32 without NTP access.  
   *Mitigation:* Backend assigns server arrival timestamp if ESP32 does not provide a valid synchronized RTC timestamp.

### 11.2 Clarification Points for the User
1. **Hospital Network Deployment:** Will the backend run on a local hospital server (on-premise LAN) or a cloud VM (AWS/GCP/DigitalOcean)?
2. **ESP32 Firmware Availability:** Is the ESP32 Arduino/ESP-IDF source code currently available in another repository, or will it be authored after the backend API is ready?
3. **User Accounts:** Should initial doctor/nurse accounts be seeded via database migrations, or is an open registration screen desired?

---
*End of Blueprint — Awaiting user architectural approval before creating backend code.*

