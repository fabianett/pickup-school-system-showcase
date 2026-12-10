# PickUp School System

**Business Analysis & Workflow Design** · Working prototype with fictional data

I got the idea for PickUp School System while waiting in the pickup line at my children’s school. Staff walked from car to car to read physical pickup tags and used walkie-talkies to call students inside. Sometimes staff inside did not hear the call. Watching people walk between rows of cars in the rain or under the intense Florida sun made me ask whether the school could start preparing the right students earlier.

I designed a workflow that begins at a designated **Pickup Check-In Point**, groups siblings in one family pickup, and preserves the school's **physical car-tag check** at the vehicle. I defined the business rules, staff responsibilities, and exception paths, and contributed to implementation and testing.

[Read the case study](docs/case-study.md) · [View prototype screenshots and signage concepts](screenshots/README.md)

## How pickup works

| Stage | Decision the workflow supports |
|---|---|
| **School Office** | Which students is this guardian's account allowed to access? |
| **Pickup Check-In Point** | Has the family arrived and checked in while stopped? |
| **Dismissal Zone** | Which students in this family are ready? |
| **Car Line** | Does the physical tag match, and are the expected students in the vehicle? |

The prototype walkthrough follows a fictional family with two siblings from check-in to completed pickup. The family checks in without vehicle details, staff see **1 of 2 ready** and then **2 of 2 ready**, and the family leaves the active queue after pickup is recorded.

![Dismissal Zone prototype showing one of two siblings ready](screenshots/prototype/03-dismissal-zone.webp)

## Repository

- [Case study](docs/case-study.md)
- [Prototype walkthrough plan](docs/demo-plan.md)
- [Screenshot and concept gallery](screenshots/README.md)
- [Usage notice](NOTICE.md)

The implementation is maintained in a private repository. The public showcase uses fictional demonstration records.

## Contact

**Fabianett Salas Ibarra** · Business Systems Analysis, Workflow Design & QA

[LinkedIn](https://www.linkedin.com/in/fabianett-salas-ibarra/) · [Portfolio](https://gamma.app/docs/Fabianett-Salas-Ibarra-308spn7mgr9063j)
