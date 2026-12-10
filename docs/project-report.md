# Smart Urban Flood Notification System

**December 2026 portfolio edition · Information Systems Analysis and Design · Saigon Technology University**

An academic design project by **Mai Xuan Hieu** and **Vo Van Hoai**. This edition combines the earlier English portfolio with the final Vietnamese course design. It describes a proposed system and uses illustrative data and interface mockups.

## 1. Problem and scope

During a flood, reports can differ in location, age, and reliability. A resident needs to know whether a point is still relevant before using it to make a travel decision. An administrator needs the original evidence and a record of review decisions. The design joins those needs in one workflow: a resident submits a report, the system decides whether the location qualifies for map display, and an administrator can review the evidence and change the outcome.

Residents can view the current flood map, submit evidence, receive proximity alerts during an active GPS session, and consider available routes. Administrators can review reports, manage flood points and accounts, and inspect historical statistics. The detailed design focuses on **FR03: submit a flood report** and **FR06: review a flood report**.

The review of comparable systems uses UDI Maps for the presentation of flood information and Waze for community hazard reporting. Flood forecasting, personal trust scores, and background alerts are outside the current design. [UDI Maps](https://play.google.com/store/apps/details?hl=vi&id=com.udc.phuongdinh.map) · [Waze Help](https://support.google.com/waze/answer/13809605)

## 2. Architecture and access

The proposed mobile client uses React Native. The admin dashboard uses React. Both call a Node.js/Express backend over HTTPS. MySQL holds structured records, the image store holds report photos, and an external map and routing service supplies map and route information. The backend enforces permissions, validates evidence, and evaluates the rules that determine map visibility.

| Actor | Functions |
| --- | --- |
| Resident or driver | FR01 Sign in; FR02 View active flood points; FR03 Submit or update a report; FR04 Receive in-session proximity alerts; FR05 Request route options |
| Administrator | FR01 Sign in; FR06 Review reports; FR07 Manage flood points; FR08 View statistics; FR09 Manage accounts |

Current GPS for alerts and route requests is processed during the session. GPS and photos submitted as evidence are retained for authorized access. An account lock affects access to the account. A reporting suspension applies only to the ability to submit reports.

## 3. Data and rules

| Table | Responsibility |
| --- | --- |
| TAI_KHOAN | Account identity, sign-in name, password hash, role, and account status |
| KHU_VUC | Geographic areas for assigning points and grouping statistics |
| DIEM_NGAP | One flood episode at a representative position, with source, status, severity, and publication and update timestamps |
| BAO_CAO_NGAP | Report, author, episode, GPS, image reference, severity, reception time, and unique submission request ID |
| XU_LY_BAO_CAO | Review decisions, administrator, timestamp, and reason |
| KHOA_BAO_CAO | Start and end of each reporting suspension |

An area can have many episodes. An episode can have many reports, and each report belongs to one episode and one author. Reviews and reporting suspensions are stored separately from the reports or accounts they concern.

| Rule | Design decision |
| --- | --- |
| Publication | Group a report with an eligible episode within 100 m of its representative position. A community episode appears after reports from at least three distinct accounts in an inclusive 30-minute window. Valid pending reports and accepted reports can count. Rejected, false, and hidden reports are excluded. |
| Loss of evidence and expiry | Recalculate the publication window if evidence becomes ineligible. If fewer than three accounts qualify, return the episode to awaiting confirmation and evaluate the current window. An active community episode expires exactly two hours after the last qualifying update. History is retained. An administrator controls closure of manually created episodes. |
| Proximity and routing | The app can alert within 500 m of a visible flood point during a GPS session, once per point per session. For route evaluation, 50 m around a candidate route is a separate proposed comparison distance. Route suggestions reflect recorded flood conditions and the routes returned by the service. |
| Reporting suspension | Five distinct reports judged false in the current cycle trigger a seven-day reporting suspension. A new cycle begins at expiry. Soft removal retains review history and a valid false-report finding. |

## 4. Submission and moderation

**FR03 · Submit a flood report.** The resident supplies GPS coordinates, a field photo, and a severity level. The app assigns a request ID to the submission and reuses it for retries of the same payload. The backend authenticates the caller and looks up the request for that account. A successful replay returns the existing report. For a new request, the backend checks reporting rights and evidence, stages the image, and records the report and episode update. A uniqueness constraint supports returning one report even when two attempts overlap. A lost response leaves the submission unconfirmed in the UI until a retry or a successful response resolves it.

**FR06 · Review a report.** The administrator reviews the evidence and selects accept, reject, false report, or soft removal. The review request includes the latest review version the administrator saw. If another administrator has already changed it, the service returns a conflict and the interface reloads the current state. On success, the service records the decision and reassesses whether the episode can remain visible. A false-report decision may also trigger a reporting suspension. The result shows the report outcome, the episode state, and reporting eligibility separately.

## 5. Interface case study

The updated four-screen flow pairs each input with its result: **F1 report form → R1 submission result** and **F2 evidence review → R2 moderation result**. The pictured IDs, GPS coordinates, dates, and field image are illustrative.

In the example, report BC-1042 temporarily qualifies as evidence from the third account, so episode DN-031 appears while the report awaits review. The administrator later establishes that the report is false. With only two accounts still eligible and no other qualifying window, DN-031 is hidden and new alerts stop. The example also reaches the account’s fifth false report, so reporting is suspended for seven days.

## 6. Evaluation plan and limitations

| Scenario | Expected outcome |
| --- | --- |
| Three reports from one account | Keep three report records; the episode remains below the publication threshold. |
| Third distinct report exactly 30 minutes after the first | The first still counts. One second later it falls outside that window. |
| Response is lost after a successful save | A replay using the request ID returns the same report. |
| Two administrators submit from the same version | One decision is recorded for that version; the other request receives a conflict. |
| The last update is exactly two hours old | Mark the community episode expired and preserve its history. |
| The seventh day of a reporting suspension ends | The reporting suspension ceases at its recorded end time. Account access still depends on account status. |

The comparison distances are design parameters. GPS proximity can group reports from parallel streets, so location and photo review remain important. The proposed performance exercise uses 40 concurrent map requests and 10 submissions, tracks map-load p95 against a three-second target, and checks successful submissions against stored records. These scenarios and targets are part of the design; they have not been measured on a deployed application.

## Earlier portfolio edition

The [November 2026 English report](project-report-en.pdf) and [Vietnamese course-report snapshot](project-report-original-vi.pdf) document the earlier design. The [earlier source and figures at commit 597c9a1](https://github.com/mxhieu05/smart-urban-flood-notification/tree/597c9a1) preserve its separate location/event model and its original interface flow.
