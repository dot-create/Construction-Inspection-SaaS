# Site Inspection SaaS — Construction Inspection & Project Management

**A full-stack SaaS platform for construction inspections, safety coordination, and project management.**

Site Inspection SaaS is an anonymized professional case study of a client-owned platform used by construction and safety-coordination teams to plan, execute, and report on-site inspections. It combines a modern web application with a dedicated mobile API for field inspectors.

**My contribution:** Laravel REST API development and Angular application features as part of a professional engineering team.  
**Languages:** Dutch · English · French  
**Status:** Production platform with ongoing development, as described in the project brief.

[Inspection workflow](#inspection-lifecycle) · [Core modules](#core-modules) · [Architecture](#system-architecture) · [Engineering highlights](#engineering-highlights) · [Technology stack](#technology-stack) · [Design principles](#design-principles)

---

## The problem and solution

Construction inspection teams need to coordinate clients, contractors, projects, site visits, evidence, corrective actions and reports across multiple ongoing assignments. Managing these activities across disconnected documents and spreadsheets makes it difficult to maintain a consistent inspection history and deliver reports efficiently.

The platform centralizes these workflows, from client onboarding and inspection scheduling to field data collection, automated scoring and signed PDF report delivery.

## Inspection lifecycle

![Complete inspection lifecycle: client onboarding, project planning, field inspections, safety scoring, and PDF delivery](assets/inspection-workflow.svg)

1. **Client onboarding:** Administrators register client companies and contractors, manage contacts and their contractual relationships.
2. **Project setup and planning:** Create projects, assign inspectors, configure inspection frequency (one-off, recurring or ad hoc), and select an applicable scoring system.
3. **Field inspection:** Inspectors record deviations, severity, photographs, measurements and follow-up actions through the inspection workflow.
4. **Automatic scoring:** Calculate the overall inspection score from configurable deviation severity rules. Previous inspections can serve as templates for recurring work.
5. **Report generation and distribution:** Generate a branded, signed PDF containing scores, observations, photographs and follow-up contacts. Deliver the report to authorized recipients and retain an internal email archive.

Project and inspection histories remain searchable, filterable and exportable to Excel.

## Core modules

| Module | Functionality |
| --- | --- |
| **Dashboard** | Summary cards, project charts, inspector and client statistics. |
| **Projects** | Active and closed projects, inspector assignments, inspection history, attached documents and activity logs. |
| **Inspections** | Create, edit and clone inspections; record deviations, severity, photos and follow-up actions; calculate scores and send reports. |
| **Contacts, clients and contractors** | CRUD operations, Excel imports, deduplication, search, filtering and pagination. |
| **Contracts** | Contract lifecycle, inspector assignments and file attachments. |
| **Planning** | Weekly calendar by inspector, map-based project views and open inspections. |
| **Users and roles** | User invitation workflows and role-based permissions across modules. |
| **Settings** | Configurable email templates, documents, checklists, scoring rules, specializations and localization. |
| **Profile** | Personal preferences, language selection and two-factor authentication. |
| **Mobile API** | Dedicated API surface for the companion Flutter application used by field inspectors. |

## System architecture

![Conceptual system architecture showing the Angular frontend, Flutter field app, Laravel API, application services, data persistence and communication infrastructure](assets/system-architecture.svg)

The platform is organized as a monorepo with two coordinated web applications: a Laravel backend and an Angular frontend. The Flutter companion app communicates through a scoped REST API. Coordinating backend and frontend changes helps keep application contracts, schema changes and releases aligned.

### Backend — Laravel REST API

- Feature-oriented single-action controllers handle endpoint responsibilities.
- Eloquent models represent domain entities and define consistent list and detail response shapes.
- Shared response conventions and validation support predictable API integration.
- Database-backed sessions, caching and queues support application workflows.
- Document generation, spreadsheet processing and email delivery are integrated backend capabilities.

### Frontend — Angular SPA

- Standalone Angular components, signals-first component state, and OnPush change detection.
- Core services, interceptors, layouts and reusable UI primitives shared across feature areas.
- RxJS observables for service-level asynchronous operations.
- Responsive interfaces for dashboards, forms, planning, lists and detail views.

### Mobile integration

A dedicated mobile API supports the companion Flutter app. Field inspectors can work with assigned projects and inspections while access is scoped to their responsibilities. The mobile integration reuses the application's core inspection and project management logic.

## Engineering highlights

### Role-based access control

A centralized module-permission model maps roles to abilities such as viewing, editing and removing records. Authorization is enforced by the API, rather than relying on frontend visibility controls. The Angular application receives permission information from the authenticated profile and uses it to present appropriate interface actions.

### Excel import pipeline

The spreadsheet workflow supports downloadable templates with dropdowns, flexible header alias matching, case-insensitive deduplication and validation of business identifiers. Database-level coordination protects generated record numbering during concurrent imports. Bulk import and export reduce repetitive manual record entry.

### PDF inspection reports

Reports consolidate project details, inspection findings, impact-based scoring, deviation photographs, follow-up contacts and inspector signatures. Report delivery includes authorized recipients and internal archiving, supporting traceability of previous inspections.

### Automatic scoring

Deviations carry severity classifications such as minimum, medium and critical. Configurable scoring rules calculate an overall inspection score, with client-specific configurations and the ability to reuse previous inspection templates.

### Trilingual application

Dutch, English and French user-facing content is managed through a lightweight localization layer. Language preferences persist through the user profile, and translation content can be maintained through settings.

### Field-ready mobile API

A dedicated API integration supports project assignments, inspection recording and field data access for the Flutter companion application. Server-side authorization scopes operations to the relevant inspector's assigned work.

### Resilient list navigation

Page number and page size are maintained in the URL. Refreshing or returning to a list therefore restores its pagination state. Progressive disclosure keeps list pages focused on essential information while detail screens expose related documents, assignments and history.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Backend | Laravel 12 · PHP 8.2+ · Eloquent · Laravel Sanctum |
| Frontend | Angular 21 · TypeScript · Angular signals · RxJS · standalone components · OnPush |
| UI and styling | Tailwind CSS 4 · Angular Material · reusable design primitives |
| Mobile integration | Flutter companion app · REST API |
| Documents and spreadsheets | DomPDF · PhpSpreadsheet |
| Data | Relational databases; SQLite for development, MySQL or PostgreSQL support |
| Maps, charts and editing | Leaflet · Chart.js · Quill |
| Authentication | Token-based authentication · time-based two-factor authentication |
| Infrastructure | Database-backed sessions, cache and queues · SMTP email · frontend deployment configuration |
| Testing tooling | PHPUnit 11 · Vitest |

## Security and access control

The application uses token-based authentication, optional time-based two-factor authentication, secure onboarding and password recovery workflows, server-side permission enforcement, and authentication rate limiting. The portfolio intentionally omits endpoint paths, credentials, production access details and security configurations.

## Design principles

- **Server as source of truth.** Permission and authorization decisions are enforced by the server; the frontend consumes the resulting user context.
- **Single-action controllers.** Individual endpoint responsibilities remain focused and easier to maintain.
- **Thin controllers, rich domain models.** Domain entities own their data representation while controllers remain focused on HTTP concerns.
- **Standalone components, signals first.** Reactive component state and shared services avoid unnecessary framework complexity.
- **Progressive disclosure.** List views support efficient scanning, with richer detail views for related records, attachments and history.
- **Coordinated development.** Backend and frontend applications evolve together so feature updates and API contracts remain aligned.

## Project status and credits

This is an ongoing professional team project. Further development includes expanded planning and mobile workflows, alongside refinements driven by inspector and stakeholder feedback.

My contribution focuses on Laravel API development and Angular application features. The platform's capabilities are described from the project brief; this showcase does not claim sole authorship, independently verified production metrics, or measured test results.

**Confidentiality:** The portfolio title is descriptive, not the original product or company name. The live platform URL, private repository names, source code, production data, internal paths and sensitive configuration are intentionally excluded. The diagrams are original, generalized illustrations of the workflow and architecture, not client screenshots.

---

[Back to my GitHub profile](https://github.com/dot-create)
