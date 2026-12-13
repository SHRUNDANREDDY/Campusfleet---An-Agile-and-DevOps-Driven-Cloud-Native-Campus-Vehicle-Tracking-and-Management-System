# Campusfleet---An-Agile-and-DevOps-Driven-Cloud-Native-Campus-Vehicle-Tracking-and-Management-System

# CampusFleet

### An Agile and DevOps-Driven Cloud-Native Campus Vehicle Tracking and Management System

**Every Vehicle. Every Route. In Real Time.**

![Status](https://img.shields.io/badge/status-planned%20%2F%20in%20development-orange)
![Methodology](https://img.shields.io/badge/methodology-Agile%20%26%20Scrum-blue)
![Architecture](https://img.shields.io/badge/architecture-Cloud%20Native-326CE5)
![DevOps](https://img.shields.io/badge/DevOps-CI%2FCD-2088FF)
![Focus](https://img.shields.io/badge/focus-IaC%20%26%20Observability-purple)

> **Application 6 — Smart Campus Transit & Shuttle Tracker**  
> **Extended product scope:** Campus-wide tracking and management of authorized passenger, service and restricted vehicles.  
> **Focus area:** Cloud-Native Architecture, Infrastructure as Code (IaC) and Observability.

---

## Table of Contents

- [About the Product](#about-the-product)
- [Problem Statement](#problem-statement)
- [Proposed Solution](#proposed-solution)
- [Objectives](#objectives)
- [Vehicle Categories and Access](#vehicle-categories-and-access)
- [Target Users](#target-users)
- [Product Features](#product-features)
- [System Architecture](#system-architecture)
- [Product Workflow](#product-workflow)
- [Product Modules](#product-modules)
- [ETA Calculation](#eta-calculation)
- [Database Design](#database-design)
- [Proposed API Endpoints](#proposed-api-endpoints)
- [Technology Stack](#technology-stack)
- [Agile and DevOps Methodology](#agile-and-devops-methodology)
- [CI/CD Pipeline](#cicd-pipeline)
- [Infrastructure as Code](#infrastructure-as-code)
- [Observability](#observability)
- [Reports and Analytics](#reports-and-analytics)
- [Testing and Quality Assurance](#testing-and-quality-assurance)
- [Security and Privacy](#security-and-privacy)
- [Product Roadmap](#product-roadmap)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Contributing](#contributing)
- [Team and Academic Information](#team-and-academic-information)
- [Project Status](#project-status)

## About the Product

CampusFleet is a proposed cloud-native platform for real-time tracking, coordination and management of authorized university-operated vehicles. It extends the traditional campus shuttle tracker into a unified fleet management system supporting student transportation, food distribution, maintenance, logistics and other institutional vehicle operations.

The platform is designed to ingest GPS events, estimate arrival times at stops and service destinations, display live vehicle positions, manage routes and schedules, and deliver role-appropriate notifications. A microservices-based architecture supported by automated deployment, Infrastructure as Code and centralized observability forms the technical foundation of the product.

CampusFleet is being developed as part of the M.Tech Computer Science and Engineering course **Software Engineering (Agile & DevOps)**.

## Problem Statement

Campus transportation and logistics often lack a unified source of real-time vehicle information. Students may experience uncertain shuttle arrival times, unnecessary waiting and missed trips. Operational staff may struggle to coordinate food transportation, maintenance and other campus services without reliable visibility into vehicle location and status.

Delayed or inaccurate GPS updates, fragmented fleet records and limited operational monitoring further complicate vehicle management. A secure, scalable and observable system is needed to support both commuter-facing and internal campus fleet operations.

## Proposed Solution

CampusFleet aims to provide a centralized platform that connects campus vehicles, commuters, drivers, service personnel and administrators through real-time GPS tracking, route-aware ETA estimation, fleet management and notifications.

The product is intended to reduce uncertainty for commuters, improve coordination for campus service teams and provide administrators with actionable fleet and system health information.

## Objectives

- Collect, validate and process real-time GPS data from authorized campus vehicles.
- Calculate dynamic ETAs for passenger stops and service destinations.
- Display live vehicle locations, routes and operational status on a responsive campus map.
- Manage vehicles, drivers, routes, stops, schedules and trips.
- Provide arrival, delay and service-disruption notifications.
- Enforce role-based access to passenger, service and restricted vehicle information.
- Automate builds, testing, deployment and infrastructure provisioning.
- Monitor application health, GPS quality, ETA accuracy, logs and infrastructure performance.

## Vehicle Categories and Access

| Category | Example vehicles | Intended use | Visibility |
| --- | --- | --- | --- |
| Passenger | Campus shuttles, college buses | Student and staff transportation | Authorized commuters and fleet administrators |
| Service | Food transit trucks, maintenance and logistics vehicles | Food distribution, maintenance and goods transportation | Assigned service personnel and authorized administrators |
| Restricted | Security patrol, emergency and administrative vehicles | Sensitive institutional operations | Explicitly authorized personnel only |

Vehicle examples describe the intended product scope, not confirmed university fleet inventory. Vehicles must be registered and approved before tracking is enabled. Restricted vehicle locations are never exposed through the commuter map. Fleet-wide access is granted only to appropriately authorized administrators.

## Target Users

| User | Responsibilities and capabilities |
| --- | --- |
| Students, faculty and staff | View passenger vehicles, stops, routes, schedules, ETA and arrival notifications |
| Drivers and vehicle operators | Start/end trips, transmit GPS data and report service disruptions |
| Service personnel | Track assigned service vehicles and coordinate deliveries or operational tasks |
| Fleet/transport administrators | Manage vehicles, routes, schedules, trips, assignments and authorized fleet reports |
| System/DevOps administrators | Monitor deployments, metrics, logs, alerts and service health; operational access does not automatically grant access to sensitive locations |

## Product Features

| Feature | Description |
| --- | --- |
| Real-time GPS tracking | Receive vehicle coordinates, speed, heading and timestamps |
| Live campus map | Display authorized vehicles, routes, stops and service destinations |
| Dynamic ETA | Estimate remaining travel time using route geometry, speed and stop dwell time |
| Smart stop alerts | Notify subscribed commuters before their shuttle arrives |
| Service vehicle tracking | Coordinate food, maintenance and logistics trips |
| Fleet management | Register vehicles and manage categories, assignments, routes and schedules |
| GPS freshness indicators | Identify stale, delayed or unavailable location updates |
| Role-based access | Restrict vehicle visibility, API responses and notifications by permission |
| Fleet reports | Review trip history, delays, GPS quality and ETA performance |
| Automated delivery | Build, test and deploy services through CI/CD |
| Operational observability | Monitor metrics, logs and alerts through centralized dashboards |

### Product Differentiation

CampusFleet is designed around the needs of a private university fleet rather than only public passenger transport. Its proposed differentiators are unified passenger and service vehicle tracking, campus-specific access controls, personalized stop alerts and integrated cloud-native operational monitoring.

## System Architecture

The following target architecture extends the original Smart Campus Transit & Shuttle Tracker design to cover all authorized campus vehicle categories. Application services run in containers; Kubernetes manages deployment and recovery, while infrastructure automation and observability support the application across all layers.

```mermaid
flowchart TB
    subgraph CLIENTS["Users and GPS Sources"]
        direction LR
        C["Students / Staff"]
        D["Drivers / Operators"]
        A["Fleet Admin / Service Staff"]
        GPS["Vehicle GPS Device / Simulator"]
    end

    subgraph APP["Cloud-Native Application - Kubernetes"]
        direction TB
        UI["React Web App / PWA"]
        GW["API Gateway - FastAPI<br/>Authentication and RBAC"]
        HUB["Tracking WebSocket Hub"]
        subgraph MS["FastAPI Business Microservices"]
            direction LR
            ING["GPS Ingestion"]
            TRK["Tracking"]
            ETA["ETA Calculation"]
            FLT["Fleet and Route Management"]
            NOT["Notifications"]
        end
        subgraph DATA["Data and Event Layer"]
            direction LR
            DB[("PostgreSQL<br/>Persistent Records")]
            REDIS[("Redis<br/>Cache and Event Streams")]
        end
    end

    C --> UI
    D --> UI
    A --> UI
    GPS -->|Authenticated HTTPS GPS events| GW
    UI <-->|HTTPS REST API| GW
    UI <-->|Authorized WSS updates| HUB
    GW --> ING
    GW --> TRK
    GW --> ETA
    GW --> FLT
    GW --> NOT
    ING -->|Validated GPS history| DB
    ING -->|Publish validated events| REDIS
    REDIS --> TRK
    REDIS --> ETA
    TRK --> HUB
    ETA -->|Read route and stop data| FLT
    FLT --> DB
    ETA -->|Store predictions| DB
    ETA -->|Publish ETA events| REDIS
    REDIS --> NOT
    NOT --> DB
    NOT -->|Authorized alert events| HUB
    TRK -->|Latest vehicle state| REDIS

    subgraph OBS["Observability and Operations"]
        P["Prometheus - Metrics"]
        L["Loki - Logs"]
        G["Grafana - Dashboards"]
        AM["Alertmanager - Alerts"]
    end
    MS -. Metrics .-> P
    MS -. Structured logs via collector .-> L
    P --> G
    L --> G
    P --> AM
    AM --> OPS["Authorized DevOps Operators"]
    G --> OPS

    subgraph DEVOPS["CI/CD and Infrastructure Automation"]
        J["Jira and GitHub"] --> CI["GitHub Actions - Test / Build / Scan"]
        CI --> REG["Docker Images / GHCR"]
        REG --> CD["Deployment Workflow"]
        TF["Terraform - Provision Infrastructure"] --> AN["Ansible - Configure Host / K3s"]
        AN --> CL["Kubernetes Cluster"]
        CD --> CL
    end
    CL -. Hosts .-> APP
    CL -. Hosts monitoring .-> OBS
```

**Architecture notes:**

- GPS devices and the simulator submit authenticated requests to the ingestion API, not directly to the database.
- PostgreSQL is the persistent source of truth; Redis supports latest-state caching and asynchronous events. Durable Redis Streams with consumer acknowledgements are proposed for processing events; ephemeral Pub/Sub may be used for live UI fan-out.
- The real-time hub enforces vehicle-level access before delivering updates. It may be deployed as part of the tracking service rather than as an additional microservice.
- Services own their respective logical data schemas. The initial release may share a single PostgreSQL instance to reduce operational complexity.
- Deployment and observability are cross-cutting concerns, not sequential steps in the GPS data path.
- The initial target is a local Docker Compose environment, followed by Kubernetes (K3s or a local test cluster). Managed cloud infrastructure is a future deployment option.

<!-- Optional: upload the approved architecture artwork to docs/images/architecture.png and uncomment the following line. -->
<!-- ![CampusFleet Architecture](docs/images/architecture.png) -->

## Product Workflow

```mermaid
flowchart TD
    A["Register vehicle and assign route / destination"] --> B["Driver starts trip"]
    B --> C["Device or simulator sends GPS event"]
    C --> D{"Event valid and authorized?"}
    D -->|No| E["Reject or flag event; record metric"]
    D -->|Yes| F["Persist event and update vehicle state"]
    F --> G["Calculate route-aware ETA"]
    G --> H["Publish location and ETA updates"]
    H --> I{"User authorized for vehicle?"}
    I -->|No| J["Do not disclose location"]
    I -->|Yes| K["Update live map / service dashboard"]
    G --> L{"Arrival or delay alert condition met?"}
    L -->|Yes| M["Send deduplicated alert to authorized subscribers"]
    L -->|No| N["Continue tracking"]
    K --> N
    M --> N
    N --> O{"Trip completed?"}
    O -->|No| C
    O -->|Yes| P["Store trip summary and report metrics"]
```

### Example Use Cases

**Passenger vehicle:** A student subscribes to a hostel stop. As a shuttle approaches, the system updates the ETA and sends an arrival alert when the configured threshold is crossed.

**Service vehicle:** Authorized mess staff track a food transportation truck and view the estimated arrival at its delivery destination.

**Restricted vehicle:** Authorized security or emergency personnel can monitor assigned vehicles without exposing their live locations to general commuters.

## Product Modules

| Module | Key responsibilities |
| --- | --- |
| GPS Ingestion | Receive, authenticate, validate, deduplicate and persist GPS events |
| Vehicle and Fleet Management | Register vehicles, classify access, manage drivers, routes, stops, schedules and trips |
| Tracking and Live Map | Maintain latest vehicle position, show route geometry, broadcast authorized live updates |
| ETA Calculation | Estimate arrivals, detect stop arrival and measure prediction errors |
| Notifications | Handle subscriptions, arrival/delay alerts, service disruptions and delivery status |
| Cloud Operations and Observability | Support CI/CD, infrastructure automation, deployment, monitoring, logs and alerts |

Authentication, authorization and reporting are supporting capabilities shared across these modules.

## ETA Calculation

The initial ETA algorithm uses the remaining distance along the predefined route, smoothed vehicle speed and estimated dwell time at intermediate stops.

$$
ETA = \frac{D_{remaining}}{V_{effective}} + \sum_{i=1}^{n} t_i
$$

Where remaining distance is measured in meters, effective speed in meters per second, and dwell times in seconds. An exponential moving average can smooth noisy speed measurements:

$$
V_t = \alpha v_t + (1-\alpha)V_{t-1}
$$

The planned algorithm will project the vehicle position onto route segments, calculate remaining route distance, apply speed smoothing and detect arrivals using geofences. When GPS is stale or the vehicle is stationary, the system should use an appropriate fallback or display unavailable/low-confidence ETA rather than a misleading prediction. Service trips require a configured route or destination before ETA calculation is possible.

Prediction accuracy will be evaluated using Mean Absolute Error (MAE) against recorded actual arrival times at consistent prediction horizons.

## Database Design

| Entity | Purpose |
| --- | --- |
| `users`, `roles`, `vehicle_access` | User identity, roles and vehicle-level permissions |
| `vehicles` | Vehicle registration, category and operating status |
| `routes`, `stops`, `route_stops` | Route geometry, destinations and ordered stops |
| `schedules` | Planned service timings |
| `trips` | Vehicle assignments and trip lifecycle |
| `gps_logs` | Timestamped GPS event history |
| `eta_predictions` | Predicted arrivals and prediction timestamps |
| `stop_arrivals` | Actual arrival events |
| `subscriptions`, `notifications` | User alert preferences and delivery records |

```mermaid
erDiagram
    USERS ||--o{ TRIPS : operates
    USERS ||--o{ VEHICLE_ACCESS : receives
    VEHICLES ||--o{ VEHICLE_ACCESS : grants
    VEHICLES ||--o{ TRIPS : performs
    ROUTES ||--o{ TRIPS : follows
    ROUTES ||--o{ ROUTE_STOPS : contains
    STOPS ||--o{ ROUTE_STOPS : references
    ROUTES ||--o{ SCHEDULES : defines
    TRIPS ||--o{ GPS_LOGS : generates
    TRIPS ||--o{ ETA_PREDICTIONS : produces
    TRIPS ||--o{ STOP_ARRIVALS : records
    STOPS ||--o{ ETA_PREDICTIONS : destination
    STOPS ||--o{ STOP_ARRIVALS : reached
    USERS ||--o{ SUBSCRIPTIONS : creates
    STOPS ||--o{ SUBSCRIPTIONS : selects
    USERS ||--o{ NOTIFICATIONS : receives
    TRIPS ||--o{ NOTIFICATIONS : triggers
```

This is a conceptual data model; migrations, constraints and access policies will be finalized during implementation.

## Proposed API Endpoints

Application REST endpoints use the `/api/v1` prefix. Internal health and metrics endpoints are restricted to infrastructure or authorized operators.

| Method | Path | Description |
| --- | --- | --- |
| POST | `/api/v1/auth/login` | Authenticate user |
| POST | `/api/v1/gps` | Submit authenticated GPS event |
| GET | `/api/v1/vehicles` | List permitted vehicles |
| POST | `/api/v1/vehicles` | Register vehicle (admin) |
| GET | `/api/v1/vehicles/live` | Retrieve authorized live vehicle positions |
| GET | `/api/v1/routes` | Retrieve permitted routes |
| GET | `/api/v1/routes/{id}/stops` | Retrieve route stops |
| GET | `/api/v1/schedules` | Retrieve service schedules |
| POST | `/api/v1/trips/start` | Start assigned trip |
| POST | `/api/v1/trips/{id}/end` | Complete assigned trip |
| GET | `/api/v1/eta/{trip_id}/{stop_id}` | Get authorized arrival estimate |
| POST | `/api/v1/subscriptions` | Subscribe to permitted alerts |
| GET | `/api/v1/notifications` | Retrieve user notifications |
| GET | `/api/v1/reports/fleet` | Retrieve authorized fleet report |
| WS | `/ws/live` | Stream authorized location, ETA and alert updates |
| GET | `/health/live` | Liveness probe |
| GET | `/health/ready` | Readiness probe |
| GET | `/metrics` | Prometheus metrics |

These are proposed contracts, not yet verified running endpoints.

## Technology Stack

| Layer | Planned technology |
| --- | --- |
| Frontend | React, TypeScript, Tailwind CSS |
| Map visualization | Leaflet, OpenStreetMap or approved tile provider |
| Backend | Python, FastAPI |
| Persistent storage | PostgreSQL |
| Cache and asynchronous events | Redis |
| Real-time communication | WebSockets |
| Authentication | JWT, role- and vehicle-level access controls |
| GPS simulation | Python |
| Containerization | Docker, Docker Compose |
| Container registry | GitHub Container Registry (GHCR) |
| Orchestration | Kubernetes / K3s |
| Infrastructure provisioning | Terraform |
| Configuration management | Ansible |
| CI/CD | GitHub Actions |
| Metrics and visualization | Prometheus, Grafana |
| Logs and alerts | Loki with log collector, Alertmanager |
| Testing and security scanning | Pytest, Vitest, Playwright, Locust, Trivy |
| Planning and version control | Jira, GitHub |

## Agile and DevOps Methodology

CampusFleet follows an incremental Agile approach using Scrum practices and relevant Extreme Programming (XP) techniques. Requirements are organized into user stories and prioritized in a product backlog. Each sprint should deliver a testable product increment and incorporate feedback from reviewers.

| Practice | Application |
| --- | --- |
| Sprint planning | Prioritize stories and define acceptance criteria |
| Daily coordination | Review progress, dependencies and blockers |
| Pair programming | Collaborate on complex GPS, ETA and integration logic |
| Continuous testing | Validate changes through automated checks |
| Code review | Review pull requests before merging |
| Sprint review | Demonstrate completed product features |
| Retrospective | Improve the team's engineering process |

### DevOps Lifecycle

```mermaid
flowchart LR
    A["Plan - Jira"] --> B["Code - GitHub"]
    B --> C["Build - Docker"]
    C --> D["Test - Automated Tests"]
    D --> E["Release - GHCR"]
    E --> F["Deploy - Kubernetes"]
    F --> G["Operate - IaC and Runbooks"]
    G --> H["Monitor - Prometheus / Grafana"]
    H --> A
```

## CI/CD Pipeline

GitHub Actions will automate code validation, testing, container builds, security scanning and deployment to a staging environment. Versioned images will be tagged with commit identifiers for traceability.

```mermaid
flowchart TD
    A["Feature branch commit"] --> B["Open pull request"]
    B --> C["Lint, type checks and automated tests"]
    C --> D{"Checks passed?"}
    D -->|No| E["Fix and rerun checks"]
    E --> C
    D -->|Yes| F["Peer review and merge to main"]
    F --> G["Build Docker images and scan"]
    G --> H{"Build and scan passed?"}
    H -->|No| E
    H -->|Yes| I["Publish versioned images to GHCR"]
    I --> J["Deploy to Kubernetes staging"]
    J --> K["Readiness and smoke tests"]
    K --> L{"Release healthy?"}
    L -->|Yes| M["Approve release and monitor"]
    L -->|No| N["Rollback to previous compatible release"]
```

Production promotion, cloud credentials and deployment approvals will be configured only when the target environment is available.

## Infrastructure as Code

- **Terraform:** define and provision approved compute, networking, firewall and storage resources.
- **Ansible:** configure deployment hosts, install dependencies and prepare K3s where applicable.
- **Kubernetes manifests:** define Deployments, Services, Ingress, ConfigMaps, Secrets, persistent volumes, resource requests/limits and health probes.
- **GitHub Actions:** deploy immutable application images to the configured cluster.

Infrastructure state and secrets must be protected. Application Kubernetes resources will have a single deployment owner to avoid conflicting updates. Local development precedes any paid cloud deployment.

## Observability

| Tool | Responsibility |
| --- | --- |
| Prometheus | Collect application and infrastructure metrics |
| Grafana | Visualize service health and fleet performance |
| Loki | Store and query centralized structured logs |
| Alertmanager | Route operational alerts to authorized operators |

Planned metrics include GPS event throughput, invalid/duplicate GPS events, stale vehicle count, GPS processing latency, ETA prediction error, API latency/error rate, WebSocket connections, notification delivery status and container resource usage. Logs and metrics must avoid raw restricted GPS coordinates and sensitive identifiers.

Proposed alerts cover unavailable services, high API error rates, elevated latency, stale GPS data and notification failures. Thresholds will be tuned during testing.

## Reports and Analytics

| Report | Content |
| --- | --- |
| Live Fleet Status | Active vehicles, category, current trip, route and last GPS update |
| ETA Performance | Predicted vs. actual arrival times and prediction error |
| Trip and Route Summary | Completed trips, stop arrivals, operational delays and route activity |
| GPS Data Quality | Valid, invalid, duplicate, missing and stale GPS updates |
| Notification Delivery | Generated, sent, failed alerts and delivery latency |
| Platform Health | API availability, latency, errors and service uptime |

Reports will be access-controlled and may support date, route and vehicle filters plus CSV export. Passenger occupancy is not inferred from GPS alone.

## Testing and Quality Assurance

| Test type | Scope |
| --- | --- |
| Unit | GPS validation, route projection, ETA and notification rules |
| Integration | API, PostgreSQL, Redis and event processing |
| End-to-end | Vehicle-to-map tracking, trip workflow and alerts |
| Access control | Prevent cross-role and unauthorized vehicle disclosure through APIs, WebSockets and reports |
| Load | Concurrent commuters and simulated vehicle GPS events |
| Resilience | Stale GPS, duplicate events, service restart and failed deployment |
| Acceptance | Validate commuter, service staff and administrator requirements |

Initial evaluation targets (not measured results): 10 simulated vehicles, 100 concurrent commuters, 5-second GPS sampling, P95 REST latency below 500 ms, location update latency below 2 seconds after server receipt, and ETA MAE below 60 seconds in defined test scenarios. Targets will be revisited based on actual test conditions.

## Security and Privacy

- Authenticate GPS producers and scope credentials to assigned vehicles.
- Enforce server-side role- and vehicle-level authorization for reads, writes and live subscriptions.
- Use HTTPS/WSS and secure password hashing; keep secrets outside source control.
- Validate GPS input, reject unauthorized submissions and handle duplicate/out-of-order events.
- Track only approved vehicles during authorized operations and apply a defined data retention policy.
- Restrict sensitive location history, reports, logs and exports.
- Never publish real security or emergency vehicle routes, credentials or private campus data in the repository.

## Product Roadmap

| Sprint | Planned increment | Deliverable |
| --- | --- | --- |
| 1 | Foundation and fleet data model | Requirements, repository, database and fleet/route APIs |
| 2 | GPS ingestion | Simulator, authenticated ingestion, event validation and latest state |
| 3 | ETA calculation | Route-aware predictions, arrival detection and accuracy evaluation |
| 4 | Live map and user workflows | Commuter, operator and admin interfaces with role-aware live updates |
| 5 | Notifications, reports and DevOps | Alerts, reports, Kubernetes, IaC, CI/CD and observability |
| Final validation | Integration and acceptance testing | Tested demonstration, documentation and deployment evidence |

Basic automated testing and metrics should be introduced early rather than postponed until the final sprint. Actual sprint dates and scope will be agreed by the team.

## Repository Structure

Planned monorepo layout (directories will be added as implementation progresses):

```text
CampusFleet/
├── README.md
├── .gitignore
├── .env.example
├── docker-compose.yml
├── frontend/
│   ├── src/
│   └── Dockerfile
├── backend/
│   ├── api-gateway/
│   ├── gps-ingestion/
│   ├── tracking-service/
│   ├── eta-service/
│   ├── fleet-management/
│   ├── notification-service/
│   └── shared/
├── database/
│   ├── migrations/
│   └── seed.sql
├── simulator/
│   ├── gps_simulator.py
│   └── routes/
├── infrastructure/
│   ├── terraform/
│   ├── ansible/
│   └── kubernetes/
├── observability/
│   ├── prometheus/
│   ├── grafana/
│   ├── loki/
│   └── alertmanager/
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── e2e/
│   └── load/
├── docs/
│   ├── images/
│   ├── SRS.md
│   ├── API.md
│   ├── deployment.md
│   └── sprint-reports/
└── .github/
    └── workflows/
        ├── ci.yml
        ├── build.yml
        └── deploy.yml
```

## Getting Started

The project is currently in the planning and initial development stage. A verified application setup guide, environment variables and execution commands will be published once the first runnable release is available.

### Planned Development Prerequisites

Git, Python, Node.js LTS, Docker and Docker Compose. Kubernetes tooling, Terraform and Ansible are required for the infrastructure phase. WSL2 with Ubuntu is recommended for Windows-based infrastructure development.

The repository's **Code** button provides the actual clone URL. Initial development will use synthetic vehicle routes and GPS events until authorized campus data is available.

## Contributing

Team members should create a feature branch from `main`, implement the assigned Jira story, add relevant tests, commit changes with descriptive messages and open a pull request for peer review. Merge only after required CI checks pass.

Suggested branch names: `feature/fleet-management`, `feature/gps-ingestion`, `feature/eta-service`, `feature/live-map`, `devops/infrastructure`, `devops/observability`.

## Team and Academic Information

**Group:** 6  
**Programme:** M.Tech Computer Science and Engineering  
**Course:** Software Engineering (Agile & DevOps)  
**Institution:** Amrita Vishwa Vidyapeetham, Coimbatore  
**Faculty Guide:** Dr. T. Senthil Kumar, Professor, CSE Department

| Team member | Roll number | Primary technical contribution |
| --- | --- | --- |
| Tanala Phanendra | CB.SC.P2CSE26029 | ETA calculation and route/stop data model |
| Shrundan Reddy Govind | CB.SC.P2CSE26037 | GPS ingestion API, location validation and event handling |

Both members will collaborate on system integration, testing, documentation and DevOps implementation. Additional responsibilities will be assigned through sprint planning.

## Project Status

CampusFleet is under development. The architecture, features, endpoints, performance objectives and deployment pipeline described in this README represent the intended implementation, not verified completed functionality. Real campus vehicle inventory, approved routes, GPS access and cloud environment remain subject to confirmation.

**Product demo:** To be published after a working release is available.

**License:** To be confirmed by the project team and institution. Refer to the repository's LICENSE file if one has been adopted.

---

<p align="center"><strong>CampusFleet</strong><br>Every Vehicle. Every Route. In Real Time.</p>
