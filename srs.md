### SOFTWARE REQUIREMENTS SPECIFICATION (SRS)

### Automated Vehicle Collision Detection & Direct Emergency Hospital Dispatch System (ACDS)

IEEE Std 830-1998 structured specification | Version 1.0

This is the consolidated, submission-ready SRS. It retains your original architecture, service ports, API contracts, functional requirements, database schema, and testing constraints while reorganizing them according to the IEEE 830-1998 structure.

### 1\. Introduction

### 1.1 Purpose

This Software Requirements Specification (SRS) document describes the functional and non-functional requirements of the Automated Vehicle Collision Detection & Direct Emergency Hospital Dispatch System (ACDS).

The purpose of this document is to establish a clear and complete description of the system's expected behavior, interfaces, constraints, and quality attributes. It serves as a reference for software development, testing, technical evaluation, and future deployment.

This document is intended for:

* Project developers and software engineers.

* Project evaluators and technical reviewers.

* Test engineers and quality assurance personnel.

* System administrators and potential deployment stakeholders.

### 1.2 Scope

ACDS is a simulated end-to-end emergency response system designed to detect vehicle collisions, identify nearby hospitals, and facilitate emergency notifications.

The system consists of four independent services:

1\. Collision Engine (`collision_engine`, Port 8001): Processes six-axis Inertial Measurement Unit (IMU) sensor readings using a multi-stage collision detection algorithm. It identifies potential collisions while filtering false positives such as potholes, hard braking, and minor bumps.

2\. Hospital Intelligence and Routing (`hospital_intelligence`, Port 8002): Discovers nearby hospitals using OpenStreetMap (OSM) Overpass API and ranks them based on estimated road distance and driving time using OSRM. It provides labelled demonstration data and geometric routing fallbacks when external services are unavailable.

3\. Backend Core (`backend`, Port 8000): Coordinates the system, manages collision events, maintains patient and vehicle records, prevents duplicate event processing, and dispatches emergency SMS and voice notifications.

4\. Hospital Dashboard (`frontend`, Port 3000): Provides a web-based interface for hospital operators to monitor collision events, view accident locations and hospital routes, access linked patient information, and acknowledge emergency events.

The system aims to demonstrate an automated emergency response workflow that reduces dependency on manual accident reporting.

The current implementation is intended for academic demonstration and simulation. It is not a certified emergency response system and does not replace existing emergency services.

### 1.3 Definitions, Acronyms and Abbreviations

| Term         | Description                                                                       |
| ------------ | --------------------------------------------------------------------------------- |
| ACDS         | Automated Vehicle Collision Detection & Direct Emergency Hospital Dispatch System |
| IMU          | Inertial Measurement Unit                                                         |
| Delta-V      | Estimated horizontal velocity change during impact, measured in m/s               |
| OSM          | OpenStreetMap                                                                     |
| Overpass API | API used to retrieve OpenStreetMap geographic data                                |
| OSRM         | Open Source Routing Machine                                                       |
| ETA          | Estimated Time of Arrival                                                         |
| API          | Application Programming Interface                                                 |
| REST         | Representational State Transfer                                                   |
| JSON         | JavaScript Object Notation                                                        |
| UTC          | Coordinated Universal Time                                                        |
| DLT          | TRAI Distributed Ledger Technology framework for telecom compliance               |
| SMS          | Short Message Service                                                             |
| TwiML        | Twilio Markup Language                                                            |
| PII          | Personally Identifiable Information                                               |
| WAL          | Write-Ahead Logging                                                               |
| MEMS         | Micro-Electro-Mechanical Systems                                                  |
| ER           | Emergency Room                                                                    |
| HTTP         | Hypertext Transfer Protocol                                                       |
| SSR          | Not applicable; server-side rendering is not required by the current system       |

Sensor measurement units:

* Accelerometer readings (`ax`, `ay`, `az`): g.

* Gyroscope readings (`gx`, `gy`, `gz`): degrees per second.

* Timestamp offsets (`t_ms`): milliseconds.

* Geographic coordinates: latitude and longitude in decimal degrees.

### 1.4 References

The following documents and technologies are referenced in this specification:

* IEEE Std 830-1998 – IEEE Recommended Practice for Software Requirements Specifications.

* `docs/CONTRACTS.md` – API contracts, version 1.

* `README.md` – Project overview and setup instructions.

* `backend/README.md` – Backend installation and configuration instructions.

* `docs/QA_REPORT.md` – Quality assurance and verification results.

* OpenStreetMap Overpass API documentation.

* OSRM API documentation.

* FastAPI and Pydantic documentation.

* SQLAlchemy ORM documentation.

* Twilio Programmable Messaging and Voice documentation.

* TRAI regulations concerning commercial communications and DLT registration.

### 1.5 Overview

This document is organized into three major sections:

* Section 1 – Introduction: Describes the purpose, scope, terminology, and references of the system.

* Section 2 – Overall Description: Explains the system architecture, product functionality, user characteristics, operating environment, constraints, and assumptions.

* Section 3 – Specific Requirements: Defines external interfaces, functional requirements, performance requirements, database requirements, design constraints, and software quality attributes.

### 2\. Overall Description

### 2.1 Product Perspective

ACDS is a modular software system consisting of four independently executable services communicating through RESTful APIs.

The system operates as an integrated emergency response pipeline. Simulated IMU sensor readings are submitted to the backend, which forwards them to the collision detection engine. If a collision is detected, the backend requests hospital information, stores the event, resolves the associated patient record, and initiates emergency notifications.

The hospital dashboard retrieves event information periodically and provides operators with real-time visibility into emergency incidents.

### 2.1.1 System Architecture

The overall architecture is illustrated below.

```mermaid

flowchart TD
    A["Simulated IMU Sensor Stream"]
    B["Backend Core :8000"]
    C["Collision Engine :8001"]
    D["Hospital Intelligence :8002"]
    E[("SQLite / PostgreSQL Database")]
    F["Notification Dispatcher"]
    G["Twilio SMS / Voice"]
    H["Hospital Dashboard :3000"]
    I["Hospital Operator"]

    A --> B
    B -->|"Analyze IMU data"| C
    C -->|"Collision result"| B
    B -->|"Find nearby hospitals"| D
    D -->|"Hospital and route details"| B
    B --> E
    B --> F
    F -->|"Mock or real alerts"| G
    H -->|"Poll every 5 seconds"| B
    B -->|"Events and patient data"| H
    H --> I
```

### 2.1.2 Service Description

| Component             | Port | Primary Responsibility                                                 |
| --------------------- | ---- | ---------------------------------------------------------------------- |
| Collision Engine      | 8001 | Sensor processing and collision classification                         |
| Hospital Intelligence | 8002 | Hospital discovery and road routing                                    |
| Backend Core          | 8000 | Event management, database operations, authorization and notifications |
| Hospital Dashboard    | 3000 | Monitoring, visualization, patient information and acknowledgement     |

Each service maintains a separate responsibility and communicates with other components through documented API contracts.

### 2.2 Product Functions

The major functions provided by ACDS are:

* Accept simulated six-axis IMU sensor readings.

* Calculate acceleration and angular velocity characteristics.

* Detect potential collisions using a multi-stage detection algorithm.

* Reject false-positive events such as potholes and minor bumps.

* Classify detected collisions according to severity.

* Discover nearby hospitals using geographic data.

* Calculate road distance, driving ETA, and route geometry.

* Create and persist collision event records.

* Associate vehicles with registered patient records.

* Prevent duplicate collision event processing.

* Generate SMS and voice emergency notifications.

* Display active collision events on a hospital dashboard.

* Visualize accident locations, hospital locations, and routes.

* Allow authorized hospital operators to acknowledge incidents.

* Maintain historical event records and notification logs.

* Support simulated crash scenarios for testing and demonstration.

### 2.3 User Classes and Characteristics

The system supports three primary user classes.

| User Class                 | Authentication                                                     | Description and Capabilities                                                                                       |
| -------------------------- | ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| Hospital Operator          | X-API-Key: dev-hospital-key                                        | Monitors collision events, searches incident history, accesses linked patient records, and acknowledges incidents. |
| System Administrator       | X-API-Key: dev-admin-key                                           | Performs all hospital operator operations and additionally creates patient records and vehicle mappings.           |
| Vehicle / Simulator Client | Public simulation endpoint or API key for protected event creation | Submits sensor readings or detected collision information to the backend.                                          |

### 2.3.1 Hospital Operator

The hospital operator is expected to have basic computer and web application knowledge. The operator uses the dashboard to monitor incidents, review available patient information, and acknowledge incoming emergencies.

### 2.3.2 System Administrator

The administrator is responsible for managing patient information and vehicle-to-patient associations. The administrator is expected to have sufficient technical knowledge to configure and maintain the system.

### 2.3.3 Vehicle / Simulator Client

The vehicle or simulator client submits sensor readings in the prescribed JSON format. It does not require direct access to the hospital dashboard or patient management functions.

### 2.4 Operating Environment

### 2.4.1 Backend and Microservices

The backend and microservices operate using:

* Python 3.13

* FastAPI

* Uvicorn

* Pydantic v2

* SQLAlchemy ORM

* HTTPX

* NumPy

* Twilio Python SDK

* python-dotenv

### 2.4.2 Database Environment

The system supports:

* SQLite as the default database.

* PostgreSQL as an alternative database.

Default SQLite connection:

`sqlite:///./vehicle_emergency.db`

SQLite is configured for Write-Ahead Logging (WAL) compatibility.

### 2.4.3 Frontend Environment

The dashboard uses:

* Node.js

* React 18

* TypeScript 5.6

* Vite 5.4

* Tailwind CSS 3.4

* Leaflet 1.9

### 2.4.4 Operating Systems

The system is designed to support:

* Windows using Command Prompt or PowerShell.

* Linux using Bash or Zsh.

* macOS using Zsh or Bash.

### 2.5 Design and Implementation Constraints

The following constraints apply to the current implementation:

* The collision detection system processes synthetic IMU sensor data. Physical sensor integration is not included in the current implementation.

* Low-cost MEMS accelerometers may saturate near 16g, limiting the accuracy of high-impact measurements.

* The system depends on external OpenStreetMap Overpass and OSRM services for hospital discovery and routing.

* External service failures may require fallback mechanisms.

* SQLite is the default database, while PostgreSQL requires appropriate connection configuration.

* The dashboard uses static API keys during local demonstration. These keys are not suitable for production deployment.

* Real SMS and voice notifications require valid Twilio credentials and an explicitly configured hospital alert phone number.

* Real deployment in India requires compliance with applicable TRAI DLT regulations.

* Actual emergency dispatch integration with India's 112 emergency response system is outside the current project scope.

* Hospital contact details and bed availability obtained through external geographic data are not independently verified.

### 2.6 User Documentation

The following documentation shall be provided:

| Document          | Purpose                                                                   |
| ----------------- | ------------------------------------------------------------------------- |
| README.md         | Project overview, prerequisites, installation, and execution instructions |
| backend/README.md | Backend configuration and execution instructions                          |
| docs/CONTRACTS.md | API endpoint definitions and request/response specifications              |
| docs/QA_REPORT.md | Test coverage, verification results, and known limitations                |

### 2.7 Assumptions and Dependencies

The system operates under the following assumptions:

* All sensor readings are synthetic or simulated.

* Incoming sensor data follows the specified JSON request format.

* Timestamps are supplied in ISO 8601 format.

* External geographic services are accessible through HTTP requests when required.

* A vehicle identifier is available to associate collision events with registered patient records.

* Hospital information from OSM is treated as discovery data and is not guaranteed to reflect actual emergency readiness.

* Mock notification mode is enabled by default.

* Real Twilio notifications are dependent on valid credentials and an authorized destination number.

* Hospital operators and administrators possess valid API keys.

* The dashboard can reach the backend through the configured network connection.

* The system clock is sufficiently synchronized to generate meaningful UTC timestamps.

### 3\. Specific Requirements

### 3.1 External Interface Requirements

### 3.1.1 User Interfaces

The system shall provide a browser-based hospital dashboard.

The dashboard shall include:

* An active collision alert banner.

* A map displaying the accident location and selected hospital.

* A route visualization between the accident location and the hospital.

* Hospital distance and estimated driving time.

* A collision telemetry gauge displaying peak acceleration in g.

* Collision severity and event details.

* UTC-formatted timestamps.

* Patient information linked to the affected vehicle.

* Search and filtering facilities for historical incidents.

* An acknowledgement mechanism for hospital operators.

* A crash injection modal for testing.

The dashboard shall support both mock-data and live-backend modes.

### 3.1.2 Hardware Interfaces

The current system does not directly interface with physical vehicle hardware.

It accepts simulated IMU sensor data containing six measurements:

| Sensor Type   | Parameters | Unit           |
| ------------- | ---------- | -------------- |
| Accelerometer | ax, ay, az | g              |
| Gyroscope     | gx, gy, gz | degrees/second |

The sensor data is submitted to the backend through HTTP requests.

Future implementations may integrate physical IMU hardware or vehicle telematics systems.

### 3.1.3 Software Interfaces

The system shall interact with the following software components:

| Software                   | Purpose                                          |
| -------------------------- | ------------------------------------------------ |
| FastAPI services           | Internal REST API communication                  |
| SQLite / PostgreSQL        | Persistent storage of events and patient records |
| OpenStreetMap Overpass API | Nearby hospital discovery                        |
| OSRM                       | Road distance, ETA and route geometry            |
| Twilio API                 | Optional SMS and voice notifications             |
| React / Vite               | Hospital dashboard application                   |
| Leaflet                    | Geographic visualization                         |

### API Contract Summary

| Service               | Endpoint                              | Method | Authentication   | Purpose                       |
| --------------------- | ------------------------------------- | ------ | ---------------- | ----------------------------- |
| Collision Engine      | /health                               | GET    | None             | Service health                |
| Collision Engine      | /api/v1/collision/analyze             | POST   | None             | Analyze IMU readings          |
| Collision Engine      | /api/v1/simulator/scenarios           | GET    | None             | Retrieve simulator scenarios  |
| Collision Engine      | /api/v1/simulator/run/{scenario_name} | POST   | None             | Execute a test scenario       |
| Hospital Intelligence | /health                               | GET    | None             | Service health                |
| Hospital Intelligence | /api/v1/location/nearest-hospitals    | POST   | None             | Discover and rank hospitals   |
| Backend               | /health                               | GET    | None             | Service health                |
| Backend               | /api/v1/events                        | POST   | Hospital / Admin | Create collision event        |
| Backend               | /api/v1/events                        | GET    | Hospital / Admin | Retrieve collision events     |
| Backend               | /api/v1/events/{event_id}             | GET    | Hospital / Admin | Retrieve an individual event  |
| Backend               | /api/v1/events/{event_id}/acknowledge | POST   | Hospital / Admin | Acknowledge an event          |
| Backend               | /api/v1/simulate/analyze              | POST   | None             | Analyze simulated sensor data |
| Backend               | /api/v1/patients                      | POST   | Admin            | Create patient records        |
| Backend               | /api/v1/patients/{patient_id}         | GET    | Hospital / Admin | Retrieve patient information  |

All REST API request and response bodies shall use JSON.

### 3.1.4 Communication Interfaces

* All internal service communication shall use HTTP-based REST APIs.

* Requests and responses shall use JSON serialization.

* Protected backend endpoints shall use the `X-API-Key` HTTP header.

* The hospital dashboard shall communicate with the backend through HTTP requests.

* The dashboard shall poll the backend every five seconds in live mode.

* Overpass and OSRM shall be accessed through external HTTP APIs.

* Twilio shall be accessed only when real notification mode is explicitly enabled.

* UTC shall be used as the standard timestamp representation across the system.

### 3.2 Functional Requirements

### 3.2.1 Collision Detection Engine

FR-1.1: Sensor Data Input

The collision engine shall expose:

`POST /api/v1/collision/analyze`

The endpoint shall accept:

* `vehicle_id`

* ISO 8601 `timestamp`

* A non-empty collection of sensor readings.

Each reading shall contain:

* `t_ms`

* `ax`

* `ay`

* `az`

* `gx`

* `gy`

* `gz`

All sensor values shall be finite numerical values, and `t_ms` shall be non-negative.

FR-1.2: Sensor Data Processing

The engine shall calculate:

* Acceleration vector magnitude.

* Angular velocity magnitude.

* Peak acceleration in g.

* Peak angular velocity in degrees per second.

* Sustained impact duration in milliseconds.

* Estimated horizontal Delta-V in m/s.

Sustained duration shall be calculated using the median positive timestamp spacing, with a default sampling interval of 10 milliseconds when no valid spacing is available.

FR-1.3: False Positive Filtering

The engine shall compare the detected acceleration against a naive baseline of 6.0g and report the result using `naive_6g_triggered`.

The system shall reject false-positive events using the following filters:

* Pothole Filter: If the vertical acceleration exceeds 4.5g, horizontal acceleration on both axes remains below 1.5g, impact duration is at most 20ms, and angular speed is below 30 degrees/second, the event shall not be classified as a collision.

* Sub-threshold Filter: Events with peak acceleration below the configured `COLLISION_THRESHOLD_G` value, defaulting to 6.0g, shall be rejected unless rollover conditions are satisfied.

FR-1.4: Collision Classification

The system shall detect rollover when:

* Vertical acceleration `az` is below -0.4g.

* The condition occurs for at least three samples.

* Angular speed exceeds 120 degrees/second.

A detected rollover shall be classified as `CRITICAL`.

The system shall also detect sustained impacts when:

* Impact duration is at least 20ms with angular speed of at least 15 degrees/second; or

* Peak acceleration reaches at least 7.5g.

Detected collisions shall be classified into one of the following severity categories:

* `LOW`

* `MEDIUM`

* `HIGH`

* `CRITICAL`

FR-1.5: Simulator Support

The engine shall expose:

* `GET /api/v1/simulator/scenarios`

* `POST /api/v1/simulator/run/{scenario_name}`

The simulator shall support the following scenarios:

* `normal_driving`

* `hard_braking`

* `pothole`

* `minor_bump`

* `high_impact_collision`

* `rollover`

FR-1.6: Input Validation

The engine shall reject:

* Empty sensor reading collections.

* Missing vehicle identifiers.

* Negative timestamps.

* Missing sensor values.

* NaN or infinite numerical values.

* Invalid request formats.

Invalid requests shall return HTTP `422` with a JSON error response containing a `detail` field. Invalid input shall not result in an unhandled HTTP `500` response.

### 3.2.2 Hospital Discovery and Routing

FR-2.1: Location Input

The hospital intelligence service shall expose:

`POST /api/v1/location/nearest-hospitals`

The endpoint shall validate:

* Latitude within `[-90, 90]`.

* Longitude within `[-180, 180]`.

* Positive `radius_km`, defaulting to 15.0 km.

FR-2.2: Hospital Discovery

The system shall query OpenStreetMap Overpass using the following criteria:

* Search for nodes, ways, and relations with `amenity=hospital`.

* Retrieve up to 20 results using `out center 20`.

* Use a request timeout of 3 seconds.

* Expand the search radius from 15 km to 30 km if no hospitals are initially found.

Missing hospital names shall be represented as:

`Unnamed hospital (OpenStreetMap)`

Missing addresses and phone numbers shall be represented as `null`.

FR-2.3: Fallback Mechanism

If the Overpass API fails or times out:

* The service shall activate a 60-second failure cooldown.

* It shall return labelled demonstration hospitals where available.

* Demonstration hospital phone numbers and addresses shall be `null`.

* It shall not represent demonstration hospitals as verified real-world facilities.

* It shall return an empty list (`[]`) for remote locations without demonstration coverage.

FR-2.4: Hospital Routing

The service shall use OSRM to calculate:

* Road distance in kilometres.

* Estimated driving time in minutes.

* Route geometry as a sequence of `[latitude, longitude]` coordinate pairs.

The service shall use:

* OSRM `/table` for distance and duration calculations.

* OSRM `/route` for route geometry.

* A request timeout of 1.8 seconds.

If OSRM is unavailable, the service shall use Haversine-based geometric distance calculations as a fallback.

Hospital candidates shall be sorted in ascending order of estimated driving time (`eta_min`).

### 3.2.3 Backend Event Management and Orchestration

FR-3.1: Health Monitoring

The backend shall expose:

`GET /health`

The endpoint shall return HTTP `200` without requiring authentication when the backend service is operational.

FR-3.2: Collision Event Creation

The backend shall expose:

`POST /api/v1/events`

The endpoint shall:

* Validate latitude and longitude.

* Validate severity against `LOW`, `MEDIUM`, `HIGH`, `CRITICAL`, or `null`.

* Validate confidence score within the range `[0, 1]`.

* Retrieve the nearest hospital through the Hospital Intelligence service.

* Use `MOCK Hospital A (test data)` if the hospital service is unavailable within 12 seconds.

* Resolve the associated patient identifier through the vehicle-to-patient mapping.

* Persist the collision event in the database.

* Initiate emergency notification dispatch.

* Update notification status to `SENT` or `FAILED`.

FR-3.3: Duplicate Event Prevention

The backend shall prevent duplicate processing using a unique event identifier.

If an event with an existing `event_id` is submitted again:

* The backend shall return HTTP `200`.

* The existing accident record shall be returned.

* No additional SMS or voice notifications shall be dispatched.

FR-3.4: Event Retrieval

The backend shall expose:

`GET /api/v1/events`

The endpoint shall:

* Return events in newest-first order.

* Use microsecond-precision UTC timestamps for `created_at`.

* Support optional filtering by severity.

* Support optional filtering by notification status.

* Support substring search through the `q` parameter against the accident identifier.

FR-3.5: Individual Event Retrieval and Acknowledgement

The backend shall expose:

* `GET /api/v1/events/{event_id}`

* `POST /api/v1/events/{event_id}/acknowledge`

The system shall:

* Return HTTP `404` for unknown event identifiers.

* Set `acknowledged=true` when an event is acknowledged.

* Record `acknowledged_at` in UTC.

* Ensure acknowledgement is idempotent.

* Preserve the existing notification status during acknowledgement.

FR-3.6: Integrated Collision Analysis

The backend shall expose:

`POST /api/v1/simulate/analyze`

The endpoint shall:

* Forward incoming sensor data to the Collision Engine.

* Return HTTP `502` if the Collision Engine is unavailable.

* Create a collision event only when `collision_detected=true`.

* Return HTTP `200` without creating an event when the sensor analysis identifies a non-collision.

* Ensure false-positive scenarios such as potholes do not trigger emergency notifications.

### 3.2.4 Patient Records and Authorization

FR-4.1: API Key Authorization

Protected backend endpoints shall require the `X-API-Key` header.

The system shall:

* Return HTTP `401` for missing or invalid API keys.

* Return HTTP `403` when a hospital operator attempts to access administrator-only operations.

* Permit authorized hospital operators and administrators to access their respective endpoints.

FR-4.2: Patient Record Creation

The backend shall expose:

`POST /api/v1/patients`

The endpoint shall be accessible only to system administrators.

It shall support the following patient information:

* `patient_id`

* `name`

* `blood_group`

* `allergies`

* `medical_conditions`

* `emergency_contact`

An optional `vehicle_id` shall be accepted for creating a vehicle-to-patient mapping.

The system shall:

* Return HTTP `201` when a patient record is successfully created.

* Return HTTP `409` if the patient identifier already exists.

* Persist the patient record and optional vehicle association.

FR-4.3: Patient Record Retrieval

The backend shall expose:

`GET /api/v1/patients/{patient_id}`

The endpoint shall:

* Be accessible to authorized hospital operators and administrators.

* Return HTTP `200` with patient information when the record exists.

* Return HTTP `404` when the patient identifier does not exist.

### 3.2.5 Notification Management

FR-5.1: Mock Notification Mode

When `MOCK_NOTIFICATIONS=true`, the notification dispatcher shall:

* Generate an SMS notification message.

* Generate a voice notification script.

* Create separate `sms` and `voice` records in `notification_logs`.

* Mark both notification records as `SENT`.

* Log notification activity through the application logger or console.

* Return `SENT`.

* Avoid importing or constructing `twilio.rest.Client`.

Mock mode shall be enabled by default.

FR-5.2: Real Notification Mode

When `MOCK_NOTIFICATIONS=false` and all required credentials are configured, the system shall:

* Use `TWILIO_ACCOUNT_SID`.

* Use `TWILIO_AUTH_TOKEN`.

* Use `TWILIO_PHONE_NUMBER`.

* Use `HOSPITAL_ALERT_PHONE`.

The dispatcher shall:

* Send SMS notifications through Twilio.

* Place voice calls using XML-escaped TwiML in the format `<Response><Say>...</Say></Response>`.

* Send real notifications only to `HOSPITAL_ALERT_PHONE`.

* Never use phone numbers obtained from OSM or demonstration data as notification destinations.

* Record successful notification status as `SENT`, including the Twilio SID where available.

* Record unsuccessful notification status as `FAILED`.

* Catch Twilio exceptions without crashing event persistence.

* Never log or persist `TWILIO_AUTH_TOKEN`.

* Return `SENT` if at least one notification channel succeeds, otherwise return `FAILED`.

FR-5.3: Missing Credentials

If real notification mode is selected but one or more required credentials or the hospital alert number are missing, the dispatcher shall:

* Log a warning.

* Fall back to mock notification mode.

* Continue execution without raising an unhandled exception.

FR-5.4: Voice Notification Privacy

Voice notifications shall contain only:

* Collision alert information.

* Collision severity.

* Event identifier.

* Vehicle identifier.

* Accident coordinates.

* Selected hospital name.

Voice notifications shall not include patient names or blood groups.

### 3.2.6 Hospital Dashboard

FR-6.1: Data Source Configuration

The frontend shall support two operational modes:

Mock Mode

When `VITE_USE_MOCK_DATA=true`:

* The application shall use built-in sample data.

* A running backend shall not be required.

Live Mode

When `VITE_USE_MOCK_DATA=false`:

* The application shall retrieve collision events from `GET /api/v1/events`.

* It shall poll the backend every five seconds.

* It shall include the configured `X-API-Key` header in protected API requests.

FR-6.2: Collision Visualization

The dashboard shall display:

* An active collision alert banner.

* Accident and hospital markers on a Leaflet map.

* OSRM or fallback road route geometry.

* Estimated hospital arrival time.

* Peak acceleration telemetry gauge.

* Collision severity.

* UTC-formatted event timestamps.

The frontend shall append `Z` to timestamps when the timezone information is omitted and format timestamps using the UTC timezone.

FR-6.3: Missing Patient Records

The frontend shall safely handle events with `patient_id=null`.

It shall:

* Display `No patient record linked.`

* Avoid requesting `/api/v1/patients/null`.

* Handle missing patient information during polling, searching, acknowledgement, and event display.

FR-6.4: Event History and Filtering

The dashboard shall provide search functionality for:

* Accident identifier.

* Vehicle identifier.

* Patient identifier.

* Patient name.

* Blood group.

* Hospital name.

It shall also support the following filters:

Severity:

* `CRITICAL`

* `HIGH`

* `MEDIUM`

* `LOW`

Notification Status:

* `SENT`

* `PENDING`

* `FAILED`

Acknowledgement Status:

* Acknowledged.

* Unacknowledged.

FR-6.5: Crash Injector

The dashboard shall provide a Crash Injector modal for testing.

The modal shall submit:

`POST /api/v1/events`

The request shall include a unique `event_id` and all contract-compliant collision event fields.

The dashboard shall display the result of the submission.

### 3.3 Performance Requirements

The system shall satisfy the following performance and timing requirements:

| ID   | Requirement                                                                                                                                                     |
| ---- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| PR-1 | The Collision Engine shall process sensor windows containing up to 1,000 readings within a target response time of 1 second under the defined test environment. |
| PR-2 | Overpass API requests shall use a maximum timeout of 3 seconds.                                                                                                 |
| PR-3 | OSRM requests shall use a maximum timeout of 1.8 seconds.                                                                                                       |
| PR-4 | The backend shall apply a maximum 12-second timeout to hospital discovery requests.                                                                             |
| PR-5 | The hospital dashboard shall poll the backend at five-second intervals in live mode.                                                                            |
| PR-6 | The Overpass failure cooldown shall be 60 seconds.                                                                                                              |
| PR-7 | The event retrieval endpoint shall return collision records in descending order of creation time.                                                               |
| PR-8 | The system shall prevent duplicate notification dispatch for repeated event identifiers.                                                                        |

The one-second collision processing target is a proposed performance requirement and shall be verified through benchmarking. External API timeouts represent configured limits and do not guarantee successful responses within those limits.

### 3.4 Logical Database Requirements

The system shall maintain persistent records using a relational database.

The database shall contain the following entities:

### 3.4.1 Accidents Table

| Attribute           | Description                                       |
| ------------------- | ------------------------------------------------- |
| accident_id         | Primary key identifying the collision event       |
| vehicle_id          | Identifier of the involved vehicle                |
| timestamp           | Original event timestamp                          |
| latitude            | Accident latitude                                 |
| longitude           | Accident longitude                                |
| severity            | Collision severity                                |
| impact_magnitude    | Measured impact magnitude                         |
| confidence_score    | Collision detection confidence                    |
| selected_hospital   | Selected hospital information stored as JSON text |
| notification_status | Notification status: PENDING, SENT, or FAILED     |
| acknowledged        | Boolean acknowledgement indicator                 |
| acknowledged_at     | UTC acknowledgement timestamp                     |
| patient_id          | Associated patient identifier, nullable           |
| created_at          | UTC record creation timestamp                     |

### 3.4.2 Patients Table

| Attribute          | Description                                       |
| ------------------ | ------------------------------------------------- |
| patient_id         | Primary key identifying the patient               |
| name               | Patient name                                      |
| blood_group        | Patient blood group                               |
| allergies          | Allergy information stored as JSON text           |
| medical_conditions | Medical conditions stored as JSON text            |
| emergency_contact  | Emergency contact information stored as JSON text |

### 3.4.3 Vehicle Links Table

| Attribute  | Description                         |
| ---------- | ----------------------------------- |
| vehicle_id | Primary key identifying the vehicle |
| patient_id | Associated patient identifier       |

### 3.4.4 Notification Logs Table

| Attribute   | Description                         |
| ----------- | ----------------------------------- |
| id          | Primary key                         |
| accident_id | Associated collision event          |
| channel     | Notification channel: sms or voice  |
| status      | Notification result: SENT or FAILED |
| message     | Notification message or script      |
| created_at  | UTC notification timestamp          |

### 3.4.5 Entity Relationships

The database shall maintain the following relationships:

* A patient may be associated with multiple vehicle mappings.

* Each vehicle mapping shall reference a registered patient.

* A vehicle may be associated with multiple collision events over time.

* A collision event may be linked to a patient or remain unlinked.

* A collision event may generate multiple notification log entries.

* Each notification log entry shall reference its corresponding collision event.

```mermaid

erDiagram
    PATIENTS ||--o{ VEHICLE_LINKS : associated_with
    VEHICLE_LINKS ||--o{ ACCIDENTS : identifies
    PATIENTS o|--o{ ACCIDENTS : linked_to
    ACCIDENTS ||--o{ NOTIFICATION_LOGS : generates

    PATIENTS {
        string patient_id PK
        string name
        string blood_group
        json allergies
        json medical_conditions
        json emergency_contact
    }

    VEHICLE_LINKS {
        string vehicle_id PK
        string patient_id FK
    }

    ACCIDENTS {
        string accident_id PK
        string vehicle_id
        datetime timestamp
        float latitude
        float longitude
        string severity
        float impact_magnitude
        float confidence_score
        json selected_hospital
        string notification_status
        boolean acknowledged
        datetime acknowledged_at
        string patient_id FK
        datetime created_at
    }

    NOTIFICATION_LOGS {
        integer id PK
        string accident_id FK
        string channel
        string status
        string message
        datetime created_at
    }
```

### 3.5 Design Constraints

The following design constraints shall be observed:

* The system shall use a modular microservice architecture.

* The four primary components shall operate independently and communicate through REST APIs.

* The backend shall act as the central orchestration service.

* Collision detection logic shall remain isolated within the Collision Engine.

* Hospital discovery and routing logic shall remain isolated within Hospital Intelligence.

* Persistent data shall be managed through SQLAlchemy ORM.

* API request validation shall use Pydantic models.

* The frontend shall use React and TypeScript.

* Geographic visualization shall use Leaflet.

* The system shall support configurable environment variables for service URLs, database connections, API keys, and notification settings.

* Mock notification mode shall be the default operating configuration.

* Fallback mechanisms shall be used where specified to maintain demonstration continuity.

### 3.6 Software System Attributes

### 3.6.1 Reliability

* The system shall validate incoming sensor and event data before processing.

* Failure of the hospital discovery service shall not prevent collision event persistence.

* Notification failures shall not cause event persistence to fail.

* Duplicate event submissions shall not generate duplicate notifications.

### 3.6.2 Availability

* Each microservice shall expose a health endpoint.

* Health endpoints shall be accessible without authentication.

* The frontend shall support mock-data operation without a running backend.

* External service unavailability shall activate the specified fallback mechanisms.

### 3.6.3 Security

* Protected backend endpoints shall require API-key authentication.

* Unauthorized requests shall receive appropriate HTTP error codes.

* Administrator-only operations shall be restricted to administrator credentials.

* Twilio authentication tokens shall never be logged or persisted.

* Voice notifications shall exclude patient names and blood groups.

* The current static API keys and unrestricted CORS configuration shall be treated as demonstration-only settings.

### 3.6.4 Privacy

* Patient records shall be accessible only through authorized endpoints.

* The system shall avoid disclosing unnecessary patient information through voice notifications.

* Sensitive credentials shall be stored in environment configuration rather than hardcoded into application source.

* Production deployment shall require explicit patient consent and appropriate data protection safeguards.

### 3.6.5 Maintainability

* Each service shall have a clearly defined responsibility.

* Service communication shall follow documented API contracts.

* Configuration shall be managed through environment variables.

* The system shall maintain separate test suites for independent components.

### 3.6.6 Portability

The application shall support execution on Windows, Linux, and macOS environments, subject to the availability of the required software dependencies.

### 3.6.7 Testability

The system shall provide deterministic simulation scenarios for:

* Normal driving.

* Hard braking.

* Potholes.

* Minor bumps.

* High-impact collisions.

* Vehicle rollovers.

The system shall support automated testing of collision detection, hospital discovery, event persistence, authorization, notification dispatch, and frontend compilation.

### 3.6.8 Fault Tolerance

* The backend shall return HTTP `502` when the Collision Engine is unavailable during integrated sensor analysis.

* The backend shall use the configured mock hospital fallback when Hospital Intelligence is unavailable within the specified timeout.

* The hospital service shall use demonstration data when Overpass is unavailable and local demo coverage exists.

* The routing service shall use geometric distance calculations when OSRM is unavailable.

* The notification dispatcher shall catch Twilio exceptions and preserve event persistence.

### 3.7 Other Requirements

### 3.7.1 Configuration Requirements

The system shall support environment-based configuration for:

* Collision detection thresholds.

* Database connection URLs.

* Backend and microservice URLs.

* API authentication keys.

* Mock notification settings.

* Twilio credentials.

* Hospital alert destination number.

* Frontend API configuration.

### 3.7.2 Deployment Requirements

The system shall support local execution of all four services.

Each service shall be independently configurable and executable using its documented setup instructions.

### 3.7.3 Legal and Regulatory Requirements

The current implementation is intended only for academic demonstration.

Production deployment shall require:

* Integration with authorized emergency response infrastructure, including appropriate 112 dispatch integration.

* Explicit patient consent for processing and sharing medical information.

* Compliance with applicable Indian data protection laws.

* TRAI DLT registration and applicable SMS compliance.

* Secure authentication and authorization mechanisms.

* Verification of hospital contact information and emergency readiness.

* Appropriate security and safety validation before operational use.

### 4\. Verification and Acceptance Criteria

The system shall be considered ready for academic demonstration when the following conditions are satisfied:

| Component             | Acceptance criteria                                                                |
| --------------------- | ---------------------------------------------------------------------------------- |
| Collision Engine      | All 14 automated tests pass.                                                       |
| Hospital Intelligence | All 11 automated tests pass.                                                       |
| Backend Core          | All 32 automated tests pass.                                                       |
| Frontend              | TypeScript compilation and Vite production build complete without errors.          |
| Collision Detection   | All six predefined simulation scenarios produce the expected classifications.      |
| Hospital Routing      | Hospital discovery and fallback mechanisms operate as specified.                   |
| Event Management      | Event persistence, duplicate prevention, and acknowledgement work correctly.       |
| Authorization         | Invalid credentials and unauthorized role access are rejected.                     |
| Notifications         | Mock notification records are generated without requiring Twilio credentials.      |
| Dashboard             | Mock and live modes display collision events and associated information correctly. |

### 4.1 Known Limitations

* Physical vehicle sensor integration has not been performed.

* Collision detection thresholds have not been validated through real-world crash testing.

* Hospital availability and emergency readiness are not verified.

* Actual emergency dispatch through 112 is not implemented.

* Static API keys and unrestricted CORS are restricted to demonstration environments.

* Real notification delivery requires valid Twilio configuration.

Important implementation clarifications before submission:

* The API-level `event_id` and database-level `accident_id` should be explicitly documented as the same logical identifier if that is how your implementation works.

* If one notification channel succeeds and the other fails, the event-level `notification_status` should follow the dispatcher's documented aggregate result (`SENT` if at least one channel succeeds).

* The exact LOW, MEDIUM, HIGH and CRITICAL severity boundaries should be documented from the actual collision engine implementation rather than invented.

Document complete

Standard followed: IEEE Std 830-1998, three-section SRS organization. This is IEEE 830-aligned; formal compliance also depends on verifying that the documented requirements match the actual implementation.