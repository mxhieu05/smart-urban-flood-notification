# Smart Urban Flood Notification System

A systems analysis and design project for community flood reporting in Ho Chi Minh City. It explores how field reports become map information, how moderators correct the record, and how residents receive alerts or consider alternate routes.

**[Read the complete English design report (PDF, 30 pages)](docs/project-report-en.pdf)**

![Illustrative street network with highlighted flood points](assets/cover.png)

## How the design works

1. **Submit evidence.** A resident sends a GPS location, a field photo, and a severity level. The app keeps the same request ID when retrying a submission with unchanged data.
2. **Decide what appears on the map.** Reports are grouped within 100 m of a representative point. A community point can be published when at least three distinct accounts have eligible reports in an inclusive 30-minute window. It expires two hours after the last eligible report.
3. **Review and correct reports.** An administrator reviews the photo, location, and history. When a report is ruled ineligible, the system reassesses whether the point still qualifies. The moderation history preserves the reason for the decision.
4. **Use the current information.** The map, in-session proximity alerts, and route suggestions use currently published flood points. Route suggestions depend on available map and flood data.

## Explore the project

| Material | What it covers |
| --- | --- |
| [Full English report](docs/project-report-en.pdf) | Eight chapters covering the problem, requirements, related systems, proposed solution, data design, reporting, moderation, and interface design. |
| [System diagrams and editable StarUML model](diagrams/README.md) | Architecture, use cases, conceptual and logical data models, and reporting and moderation sequences. |
| [Interface mockups](assets/README.md) | Four English screens that follow a single simulated report from submission to review. |

## Project scope

The proposed architecture combines a React Native mobile app, a React administration dashboard, a Node.js and Express API, and MySQL. The deliverables are design documentation, UML models, and interface prototypes. The test cases describe expected results for a future implementation.

- **Project authors** Mai Xuân Hiếu and Võ Văn Hoài
- **Faculty supervisor** Lê Thị Mỹ Dung
- **Institution** Saigon Technology University (STU), Faculty of Information Technology, 2026
