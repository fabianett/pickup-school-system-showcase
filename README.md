# PickUp School System

> A school-dismissal workflow project designed to make student pickup safer, clearer, and more efficient.

**Project status:** Active development  
**My role:** Sole developer and business analyst  
**Source code:** Maintained in a private repository; available for review upon request

## Overview

PickUp School System began with a real operational problem: school staff were coordinating dismissal through handwritten vehicle signs, walkie-talkies, multiple pickup lanes, and manual student verification. The process depended heavily on verbal communication and became harder during traffic congestion or extreme weather.

I identified the workflow, documented its requirements, modeled the domain, and began building a full-stack application to support a safer digital pickup process.

## UI concept mockups

The following visuals are **concept mockups, not screenshots of the live application**. I developed them to communicate requirements, role-specific information, status visibility, physical-verification safeguards, and outdoor usability before implementing the complete UI. All names, codes, vehicles, and scenarios shown are fictional demonstration data.

### Parent pickup status concept

![Parent pickup status concept mockup](screenshots/01-parent-pickup-status-mockup.png)

### Staff dismissal dashboard concept

![Staff dismissal dashboard concept mockup](screenshots/03-staff-dismissal-dashboard-mockup.png)

### Carline verification concept

![Carline action view concept mockup](screenshots/05-carline-action-view-mockup.png)

[View the complete five-image concept gallery](screenshots/README.md)

## The problem

- Staff must identify arriving families while managing multiple lanes and pickup stations.
- Siblings may be in different grades or classrooms but leave with the same authorized vehicle.
- Students should be prepared before the vehicle reaches the pickup station.
- Staff still need a clear physical-verification step before releasing a child.
- Exceptions—such as a missing pickup card—must be redirected to the school office rather than bypassing security.

## Proposed workflow

```mermaid
flowchart TD
    A["Parent checks in"] --> B["Family enters virtual queue"]
    B --> C["Staff prepare student or siblings"]
    C --> D["Expected vehicle and pickup location shown"]
    D --> E["Staff physically verify pickup"]
    E --> F["Pickup marked complete"]
```

The digital workflow supports coordination; it does not replace the school's physical identity and authorization checks.

## What I have built so far

- Modeled `Family`, `Student`, and pickup-participation concepts and relationships.
- Implemented the one-to-many relationship between a family and its students.
- Added Entity Framework Core configuration and database migrations.
- Added pickup-student status modeling for the dismissal workflow.
- Created automated tests, including a family scenario with four siblings.
- Added SQLite-backed EF Core test support.
- Developed UI concept mockups to validate workflow requirements and communicate the intended experience before full interface implementation.
- Maintained a structured backlog and project documentation covering requirements, architecture, domain rules, setup, testing, issues, and progress.
- Verified successful application and test-project builds in the latest documented development cycle.

## MVP demo scope

The current development goal is a focused director demo built around one complete story:

**Parent check-in → virtual queue → student readiness → expected vehicle → physical verification → completed pickup**

Features outside this story are intentionally deferred so the first demo remains usable and easy to evaluate. GPS or geofencing may be explored later, but it is not required for the core solution.

## Technical foundation

| Area | Technology / approach |
|---|---|
| Application | C#, ASP.NET Core MVC, Razor |
| Data | Entity Framework Core, SQL Server |
| Authentication foundation | ASP.NET Core Identity |
| Testing | xUnit, SQLite EF Core test support |
| Version control | Git and GitHub feature-branch workflow |
| Documentation | Requirements, use cases, architecture, domain model, testing, backlog, and progress log |

```mermaid
flowchart TD
    UI["MVC / Razor interface"] --> APP["Application and domain logic"]
    APP --> EF["Entity Framework Core"]
    EF --> DB["SQL Server"]
    TESTS["xUnit tests"] --> APP
    ID["ASP.NET Core Identity"] --> APP
```

## What this project demonstrates

### Business analysis

- Observation of a real operational workflow
- Problem definition and requirements analysis
- Use cases, exception handling, process improvement, and scope control
- Translation of stakeholder needs into an incremental MVP

### Software development

- Domain modeling and relational data design
- ASP.NET Core MVC and Entity Framework Core
- Database migrations and automated testing
- Git/GitHub workflow and technical documentation

### IT and systems thinking

- Role-based access and security considerations
- Reliable operational workflows and fallback procedures
- Separation between digital coordination and physical verification
- Attention to privacy and the handling of school-related data

## Repository contents

This public repository is a portfolio case study. It intentionally contains no application source code, secrets, database files, internal setup details, or real student information.

- [`docs/case-study.md`](docs/case-study.md) — project reasoning and development approach
- [`docs/demo-plan.md`](docs/demo-plan.md) — safe portfolio demo outline
- [`screenshots/README.md`](screenshots/README.md) — complete UI concept mockup gallery
- [`NOTICE.md`](NOTICE.md) — copyright and usage notice

## Demo and code review

The current gallery contains clearly labeled, sanitized **concept mockups**. A short demo video and real application screenshots will be added only after the director-demo workflow becomes operational. Those future implementation screenshots will be identified separately so they cannot be confused with design concepts. All demonstration records will use fictional families, students, vehicles, and school information.

The implementation repository is private. Source-code review may be provided individually during a hiring process.

## Contact

**Fabianett Salas Ibarra**  
Entry-level Business Analyst · Software Developer · IT / Networking Professional

[LinkedIn](https://www.linkedin.com/in/fabianett-salas-ibarra/) · [Portfolio](https://gamma.app/docs/Fabianett-Salas-Ibarra-308spn7mgr9063j)
