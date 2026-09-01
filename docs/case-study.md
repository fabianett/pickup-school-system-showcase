# Case Study: From Manual Dismissal to a Digital Pickup Workflow

## Project origin

I developed the idea for Pickup School System after observing a real school-dismissal process. Staff relied on vehicle signs and walkie-talkies to identify families, communicate student names, coordinate two traffic lanes and several pickup stations, and prepare children for release.

The process worked, but it placed a heavy communication load on staff. It also exposed opportunities to improve queue visibility, prepare siblings together, reduce repeated radio traffic, and document when a pickup was completed.

## My responsibilities

I am the sole developer and business analyst for this project. My work includes:

- Identifying the operational problem and relevant stakeholders
- Documenting the current process, use cases, exceptions, and MVP boundaries
- Designing the domain model and data relationships
- Implementing the application incrementally in C# and ASP.NET Core MVC
- Configuring Entity Framework Core and database migrations
- Writing automated tests
- Managing issues, branches, documentation, and project progress in GitHub

## Requirements reasoning

The system must support the realities of dismissal rather than assuming a perfectly ordered line.

- A family can have multiple students.
- Students may come from different classrooms or grades.
- Vehicles can move between lanes or stations, so location information must reflect the actual workflow.
- A digital check-in is not sufficient proof that a child can be released.
- Staff must physically verify the expected vehicle and pickup authorization.
- A person without the required physical credential must be handled through the school's exception process.
- Transportation and aftercare vehicles may pick up multiple students and require a related but distinct workflow.

## Scope decisions

The first portfolio and director demo is deliberately limited to the smallest complete operational story:

1. A parent checks in.
2. The family enters a virtual queue.
3. Staff see which student or siblings should be prepared.
4. Staff see the expected vehicle and pickup location.
5. Staff perform the physical verification required by school policy.
6. The pickup is marked complete.

GPS and geofencing are possible future enhancements, not dependencies for the first useful version.

## Development approach

I am building the system through small, testable domain increments. The documented foundation currently includes family and student modeling, their one-to-many relationship, pickup-student status concepts, Entity Framework Core configuration and migrations, and automated tests.

This approach lets me confirm the data model before building the full user workflow. It also creates traceability between the observed business problem, the requirements, the domain objects, the database, and the tests.

## UI concept validation

I also developed a set of clearly labeled concept mockups to test how the documented workflow could be communicated to parents, dismissal-zone staff, and carline staff. These mockups are not represented as completed application screens. They help validate information hierarchy, status language, sibling grouping, expected-vehicle visibility, physical-pass verification, exception handling, large touch targets, and outdoor readability before the complete interface is implemented.

## Verification completed

- Successful application and test-project builds in the latest documented development cycle
- Automated tests for core model behavior
- A test scenario covering one family with four siblings
- EF Core test support using SQLite
- Database migrations for implemented domain changes

## Security and privacy decisions

- The production source code remains in a private GitHub repository.
- This showcase contains no database, secrets, configuration values, or internal implementation.
- Screenshots and video demonstrations will use fictional data only.
- Digital coordination does not replace physical authorization checks.
- Access roles and school-data privacy remain part of the system design.

## Skills demonstrated

The project connects three areas of my entry-level career focus:

| Career area | Evidence from this project |
|---|---|
| Business Analyst | Process observation, stakeholder workflow, requirements, use cases, exceptions, MVP prioritization |
| Software Developer | C#, ASP.NET Core MVC, EF Core, relational modeling, migrations, xUnit, Git/GitHub |
| IT / Networking | Access and security thinking, operational reliability, identity foundation, privacy-aware system design |

## Current status

The technical foundation and project documentation are in active development. The next milestone is to make the complete director-demo workflow operational and then add sanitized screenshots and a short narrated video to this public showcase.
