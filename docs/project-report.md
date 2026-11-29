# Smart Urban Flood Notification System

**Academic project · Systems Analysis and Design · Saigon Technology University · 2026**  
**Contributors:** Mai Xuan Hieu and Vo Van Hoai

## Executive Summary

This project proposes a community-based information system that helps residents report urban flooding, view affected locations, receive nearby alerts, and consider alternative routes. A report contains a GPS position, a field photo, and a severity level. The system groups eligible reports by area and uses a time-based threshold to decide whether a community flood event should appear on the map. Administrators review evidence, manage reports and flood locations, and can remove a report from the evidence supporting an event.

This English edition presents the requirements, design decisions, data model, workflows, and interface concepts from the [original Vietnamese course report](project-report-original-vi.pdf). The technology stack and interfaces are proposed. The repository contains design documentation and illustrative scenarios.

## 1. Introduction

### Background and problem

During heavy rain and high tides, urban travelers may have to choose a route before they know where roads are flooded. Reports found in social media groups or messaging channels can be fragmented, outdated, or hard to locate on a map. Administrators need a way to review reports, update public information, and analyze incidents over time.

The proposal combines contributions from residents with evidence requirements and administrator review. The reporting interface lets users submit local observations from a mobile device. The public map turns qualifying observations into time-limited flood events. Location-based notifications and route suggestions help users act on that information.

### Scope and comparison

The scope includes requirements analysis, architecture, data and business rules, two detailed workflows, and interface wireframes. The source report compares UDI Maps, a local flood-information reference, with Google Maps and Waze, which illustrate familiar map-based navigation. The proposed system applies those references to a specific problem: collecting local flood evidence and making it actionable through a shared map and a review process.

## 2. System Analysis

### 2.1 Actors

| Actor | Responsibilities and needs |
| --- | --- |
| Resident or driver | View the flood map, submit field evidence, receive nearby alerts, and check route options. |
| Administrator | Review reports, manage flood locations and accounts, and view regional or time-based statistics. |
| Moderator | A role considered in the architecture for dashboard access. The detailed design reserves review decisions and administrative changes for authorized administrators under BR05. |

### 2.2 Functional requirements

| ID | Function | Primary actor | Expected behavior |
| --- | --- | --- | --- |
| FR01 | Sign in | All users | Authenticate and expose functions appropriate to the account role. |
| FR02 | View flood map | Resident | Display flood locations backed by active events. |
| FR03 | Report flooding | Resident | Submit GPS coordinates, a field photo, and flood severity. |
| FR04 | Receive alerts | Resident | Notify users when their current location is near an affected area. |
| FR05 | Find a route | Resident | Suggest route options that account for known flooded roads. |
| FR06 | Review reports | Administrator | Inspect evidence and approve, reject, or mark reports as false. |
| FR07 | Manage flood locations | Administrator | Create, update, or remove manually managed map locations. |
| FR08 | View analytics | Administrator | Review flood statistics by area and time period. |
| FR09 | Manage accounts | Administrator | Manage accounts and lock or unlock access when appropriate. |

### 2.3 Non-functional requirements

| ID | Area | Design target |
| --- | --- | --- |
| NFR01 | Response time | Load the map and show flood locations within three seconds under normal network conditions. |
| NFR02 | Capacity | Remain stable during sharp increases in traffic during heavy rain. |
| NFR03 | Security and privacy | Protect account passwords and prevent unauthorized sharing of GPS data. The proposed route and proximity checks process current coordinates within the session. |
| NFR04 | Usability | Prioritize mobile devices and keep reporting controls large enough for outdoor use. |
| NFR05 | Availability | Target continuous operation and avoid planned maintenance downtime during the rainy season. |

### 2.4 Business rules and data constraints

| Rule | Design behavior |
| --- | --- |
| BR01 / RB01 | Require a field photo, valid GPS coordinates in a supported area, and a value from the severity catalog. Latitude and longitude must be within their standard ranges. |
| BR02 / RB02 | A community event can open when at least three eligible reports arrive in the same area within a 30-minute window. The boundary timestamp counts. Pending and accepted reports count, while rejected, false, and removed reports are excluded. |
| BR03 / RB03 | Hide a community event two hours after the latest qualifying update if no newer update arrives. Keep the closed event in history. An administrator decides when to close a manual event. |
| BR04 / RB04 | Five newly false reports trigger a seven-day reporting lock. The first count starts at account creation, and later counts start after the previous application. Each account may have at most one active reporting lock. |
| BR05 / RB05 | Restrict manual approvals, report removal, account locks, and manual location management to administrators. Account access and permission to submit reports are separate controls. |
| RB06 | Each area may have at most one community location and may have multiple manual locations. Each location may have at most one open event. An event update must come from a report tied to the same location. |
| RB07 | A review records its administrator and timestamp. Rejection or classification as false requires a reason. Report removal records the administrator and removal time. |
| RB08 | The map, alerts, and route suggestions use active events at managed locations. Analytics may also use closed events. |

## 3. System Design

### 3.1 Architecture

A mobile client serves residents and drivers. A web dashboard serves administrators and supports the proposed moderator role within its permissions. Both use a shared REST API so that report submission, moderation, event eligibility, and map visibility use consistent rules. A relational database stores application and geospatial records. The design proposes centralized cloud hosting to support both clients and accommodate changes in demand.

![Proposed architecture with mobile app, admin dashboard, REST API and MySQL](../diagrams/system-architecture.png)

### 3.2 Functional decomposition and use cases

The resident side covers sign-in, flood mapping, reporting, alerts, and route checking. The administration side covers moderation, location and account management, and analytics.

![Functional decomposition](../diagrams/functional-decomposition.png)

![System use cases and actor associations](../diagrams/use-case-diagram.png)

### 3.3 Conceptual data model

An **area** groups flood locations and qualifying reports. A **flood location** is a mappable place. A **flood event** represents a period of flood activity at that place. Separating the two lets the system hide an expired event while retaining the location and historical records. A **flood report** is an observation submitted by an account. An **alert** records a notification sent to an account for a flood event. A **reporting lock** records an account's temporary loss of reporting privileges.

![Conceptual entity relationship diagram](../diagrams/erd.png)

| Relationship | Cardinality and role |
| --- | --- |
| Area → Flood location | Each location is in one area. An area can contain many locations. |
| Flood location → Flood report | Each report identifies one location. A location can receive many reports. |
| Account → Flood report | One account submits each report. An account may submit many reports. An administrator may separately review or remove reports. |
| Flood location → Flood event | A location can have many events over time. Each event belongs to one location. |
| Flood report → Flood event | An event can reference its most recent update report. A manual event may have no update report. |
| Administrator → Flood event | A manual opening or closing can record the responsible administrator. |
| Account → Reporting lock | An account may have a history of reporting locks and at most one currently active lock. |
| Flood event → Alert; Account → Alert | Each alert references one event and one recipient. |

### 3.4 Logical data model

The relational diagram retains the table and key names from the Vietnamese design so readers can cross-reference the original field definitions.

![Logical data model and primary and foreign keys](../diagrams/logical-data-model.png)

| Table | Purpose and key relationships |
| --- | --- |
| `TAIKHOAN` | Account, role, and access state. Primary key `MaTK`. |
| `KHUVUC` | Supported geographic area. Primary key `MaKV`. |
| `DIEMNGAP` | Managed flood location. Primary key `MaDN`. References its area via `MaKV`. |
| `BAOCAONGAP` | Field observation and review record. Primary key `MaBC`. References the reporter, location, and optional reviewing and removing administrators. |
| `DOTNGAP` | Flood event and lifecycle timestamps. Primary key `MaDot`. References the location, latest update report when applicable, and optional opening and closing administrators. |
| `KHOABAOCAO` | Reporting lock and its start and end timestamps. Primary key `MaKhoa`. References the affected account. |
| `CANHBAO` | Notification sent for an event. Primary key `MaCB`. References the event and recipient account. |

The schema stores timestamps in UTC and converts them for display. The service must keep report eligibility, event state, and reporting locks consistent when submissions or moderation decisions overlap.

### 3.5 Reporting workflow (UC06)

The resident starts from the mobile reporting screen. A valid session, an active account, and permission to submit reports are required.

1. The resident confirms GPS, attaches a field photo, selects severity, and submits. The app temporarily disables the submit control while awaiting a response.
2. The API validates permissions, input fields, and geographic coverage. It resolves the area and location and records the report with server time and a pending review status.
3. The service evaluates eligible reports for the location. An eligible update may refresh the current event. If there is no active event, the threshold determines whether to open one.
4. The application receives a receipt ID and submission status. A valid report still receives a receipt when the threshold has not been reached.
5. The map excludes expired community events at query time. A background process also records their closure for history.

![Submit a flood report, use case and sequence](../diagrams/sequence-diagram.png)

### 3.6 Moderation workflow (UC07)

An active administrator opens a report in the review queue, checks the location and field evidence, and selects a decision. The API verifies permissions and confirms that the report is still available and has not changed since it was loaded.

1. Approval, rejection, or classification as false records the administrator and review time. A reason is required for rejection or a false classification.
2. The service reevaluates the event when a report is excluded. It updates the event if sufficient evidence remains and closes it if the opening threshold is no longer met.
3. If the report was classified as false, the service evaluates the account's reporting-lock threshold. Repeating the same decision does not count it a second time.
4. The dashboard refreshes the queue and shows any change to the affected event or reporting lock. If another administrator acted first, the dashboard reloads the current record.

![Review a flood report, use case and sequence](../diagrams/moderation-sequence-diagram.png)

### 3.7 Interface design

| Screen | User intent | Design |
| --- | --- | --- |
| F1 · Submit report | Send field evidence while at or near the location. | Confirm GPS, attach a photo, select severity, submit, and receive a receipt or field-specific feedback. |
| F2 · Review report | Decide whether a report is credible. | Filter pending reports, inspect photos and GPS, and approve, reject, or classify a report as false. |
| R1 · Map and alerts | See nearby flood conditions and decide whether to change routes. | Show active events, filter by severity, open a location card, and offer route and report actions. |
| R2 · Analytics and history | Review incident patterns by area and time. | Filter a time window, summarize events and currently active cases, and show the underlying history. |

![Wireframes for submission, moderation, map and analytics](../assets/images/interface-wireframes.png)

## 4. Proposed Technologies and Limitations

| Layer | Proposed technology | Purpose |
| --- | --- | --- |
| Mobile | React Native | Mobile reporting, GPS and photo capture, notifications, and the flood map. |
| Admin web | React.js | Report review, management, and analytics. |
| Backend | Node.js and REST API | Shared business logic, role checks, data validation, and access for both clients. |
| Data | MySQL with spatial support | Store relational and geographic records and support location-based queries. |
| Mapping and external data | Google Maps Platform; OpenWeather as a proposed source | Map presentation, route information, and possible weather context. |

Community coverage depends on participation and the quality of field evidence. The threshold can delay visibility when few residents report an incident. The map represents the evidence available under the current rules, so routing suggestions depend on the completeness and freshness of that evidence. Response-time, capacity, and availability figures are design targets.

## 5. Expected Behavior and Conclusion

| Design scenario | Expected result |
| --- | --- |
| Two valid reports arrive in one area within 30 minutes. | Both are stored. An area with no active event does not gain a community map marker yet. |
| The third valid report arrives exactly at the 30-minute boundary. | It counts, and exactly one community event opens. |
| The third report is rejected after the marker appears. | If only two eligible reports remain in the opening window, the event is closed for insufficient evidence. |
| Two hours pass without a qualifying update. | The event disappears from the current map and remains in history. |
| The fifth newly false report is recorded. | One seven-day reporting lock is created and the resident can see its expiry. |
| A resident attempts to submit a moderation decision. | The API denies the action. Report and map state remain unchanged. |

The design connects field evidence to a traceable moderation workflow and a time-limited representation of flooding on the map. The requirements, data model, and scenarios define what a future implementation would need to demonstrate.

## 6. References

See [technical references](references.md) for the standards and product documentation cited in the original report.
