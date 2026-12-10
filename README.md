# Smart Urban Flood Notification System

An academic **Information Systems Analysis and Design** project from Saigon Technology University. The proposed system helps residents report urban flooding with GPS and a photo, and gives administrators a way to review the evidence and decide what remains visible on the map.

## Current design portfolio · December 2026

- [Read the English portfolio report (PDF)](docs/portfolio-report-2026-12.pdf) for the architecture, data model, workflows, test scenarios, and four interface mockups.
- [Read the design in Markdown](docs/project-report.md) for the detailed rules and expected behavior.
- [Open or download the StarUML project](diagrams/urban-flood-design-2026-12.mdj) for the editable architecture, UML, and data diagrams.

### How the workflow works

1. A resident submits GPS coordinates, severity, and a field photo. Retrying the same request after a lost response returns the existing report if it has already been saved.
2. An episode can appear on the map after qualifying reports from three distinct accounts within 30 minutes. It expires two hours after its last qualifying update.
3. An administrator reviews the evidence. If a decision invalidates a report, the system recalculates eligibility. The dashboard shows the report outcome, episode visibility, and account’s reporting privileges separately.

The project is a systems design proposal. Its interface screens use illustrative data. The evaluation section describes expected outcomes and a proposed performance exercise.

## November 2026 snapshot

The earlier [English report](docs/project-report-en.pdf), [Vietnamese course-report snapshot](docs/project-report-original-vi.pdf), [diagram PNGs](diagrams/), and [wireframes](assets/images/interface-wireframes.png) remain available. They document the earlier model, which separated a flood location from its events. The December design uses an episode with a representative location and adds request deduplication and a separate review history.

**Project team:** Mai Xuan Hieu and Vo Van Hoai  
**Repository maintainer:** Mai Xuan Hieu
