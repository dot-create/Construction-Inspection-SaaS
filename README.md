# Site Inspection SaaS

**An anonymized professional case study — construction inspection and project management.**

A full-stack web platform supporting construction and safety inspection teams. It connects office staff and field inspectors, streamlines scheduling and documentation, and helps teams produce structured inspection reports.

**My contribution:** Laravel API development and Angular application features as part of an engineering team.

This is a documentation-only portfolio showcase. The project name is descriptive, not the client's product name. Client identity, URLs, locations, user records, proprietary code, and confidential implementation details are intentionally omitted.

[Workflow](#inspection-lifecycle) · [Core capabilities](#core-capabilities) · [Architecture](#system-architecture) · [Engineering highlights](#engineering-highlights)

## Inspection lifecycle

![Illustrative inspection lifecycle: onboarding, scheduling, recording deviations, scoring and reporting](assets/inspection-workflow.svg)

1. **Onboard** — organize clients, contractors and contacts.
2. **Plan** — define projects, schedule inspections and assign inspectors.
3. **Inspect** — record observations, severity, images and follow-up actions.
4. **Score** — calculate inspection scores from configurable rules.
5. **Report** — generate structured PDF reports and deliver them to authorized stakeholders.

## Core capabilities

| Area | Functionality |
| --- | --- |
| Dashboard | Project summaries and operational statistics. |
| Project management | Assignments, records, attachments and inspection history. |
| Inspection management | Field observations, evidence, scoring and reports. |
| Planning | Inspection schedules and inspector assignments. |
| Data management | Search, filtering, import and export. |
| Access control | Role-based access and scoped field-inspector workflows. |
| Localization | Multilingual user interface. |

## System architecture

![Conceptual architecture of web client, mobile integration, API, services and data storage](assets/system-architecture.svg)

This high-level illustration explains the general architecture of the application without reproducing private internals or claiming to document its exact deployment.

## Engineering highlights

- **API design:** structured REST endpoints, consistent response formats and modular responsibilities.
- **Frontend engineering:** standalone Angular components, reactive state, reusable UI and persistent navigation state.
- **Data workflows:** structured spreadsheet import and export with validation.
- **Reporting:** configurable scoring and generation of PDF inspection reports.
- **Access control:** server-side authorization and scoped application features.
- **Field workflows:** API support for a companion mobile application.

## Technology stack

Laravel · PHP · Angular · TypeScript · REST APIs · relational database · spreadsheet and PDF generation · Flutter integration.

## Credits and scope

Professional team project. My contribution focused on Laravel APIs and Angular features. The illustrations are generalized explanatory graphics, not actual client screens. No proprietary assets or source code are included.

[Back to my GitHub profile](https://github.com/dot-create)
