# PickUp School System

**Creator, Product Owner & Business Analyst** · Working prototype with fictional data

I got the idea for PickUp School System while waiting in the pickup line at my children’s school. Staff walked from car to car to read physical pickup tags and used walkie-talkies to call students inside. Sometimes staff inside did not hear the call. Watching people walk between rows of cars in the rain or under the intense Florida sun made me ask whether the school could start preparing the right students earlier.

I conceived, designed, and developed PickUp School System. As Product Owner and Business Analyst, I identified the operational problem, defined the MVP and business rules, and mapped the user flows for guardians and school staff. I used AI assistance during parts of the design and development of the working application.

[Read the case study](docs/case-study.md) · [View prototype screenshots and signage concepts](screenshots/README.md)

## How pickup works

The workflow starts at a designated **Pickup Check-In Point**, groups siblings under a single pickup, and gives staff a shared view of student readiness.

| Stage | Decision the workflow supports |
|---|---|
| **School Office** | Which students is this guardian's account allowed to access? |
| **Pickup Check-In Point** | Has the family arrived and checked in while stopped? |
| **Dismissal Zone** | Which students in this family are ready? |
| **Car Line** | Does the physical tag match, and are the expected students in the vehicle? |

The prototype walkthrough follows a fictional family with two siblings from check-in to completed pickup. The family checks in without vehicle details, staff see **1 of 2 ready** and then **2 of 2 ready**, and the family leaves the active queue after pickup is recorded.

![Dismissal Zone prototype showing one of two siblings ready](screenshots/prototype/03-dismissal-zone.webp)

## School authorization and release

The school determines who is authorized to pick up each student, verifies identity when required, and makes the final release decision. The app coordinates arrivals, shows readiness, and records staff confirmations. Staff compare the physical car tag with the family’s pickup record at the vehicle. A missing or mismatched tag sends the driver to the school office for identity verification and confirmation of pickup authorization under the school’s procedures.

## Implementation and source code

I developed the application with **C# and ASP.NET Core MVC on .NET 10**. The interface uses **Razor, HTML, CSS, and JavaScript**. I used **Entity Framework Core and SQL Server** for persistence, **ASP.NET Core Identity** for sign-in and role permissions, and **xUnit with SQLite** for relational test scenarios.

**Contact me to request a review of the source code or a walkthrough of the application.** I maintain the source code in my private repository.

## Repository

- [Case study](docs/case-study.md)
- [Prototype walkthrough plan](docs/demo-plan.md)
- [Screenshot and concept gallery](screenshots/README.md)
- [Usage notice](NOTICE.md)

The public showcase uses fictional demonstration records.

## Contact

**Fabianett Salas Ibarra** · Business Systems Analysis, Workflow Design & QA

[LinkedIn](https://www.linkedin.com/in/fabianett-salas-ibarra/) · [Portfolio](https://gamma.app/docs/Fabianett-Salas-Ibarra-308spn7mgr9063j)
