# PickUp School System

## Designing a school dismissal workflow around the physical car tag

**My role** · Creator, Product Owner & Business Analyst  
**Project status** · Working prototype demonstrated with fictional families and students

I conceived, designed, and developed PickUp School System. I owned the product decisions, from identifying the operational problem to defining the MVP, specifying the business rules, designing the user flows, and building and testing the application.

## What I observed

I got the idea for PickUp School System while waiting in the pickup line at my children’s school. Staff walked from car to car to read the physical pickup tags, then used walkie-talkies to call students inside. Sometimes the staff inside didn’t hear the call. It worried me to watch people walk between rows of cars in the rain or under the intense Florida sun, doing that same work for each vehicle.

That made me ask a specific question. **Could the school know which students to start preparing before someone had to walk up to the car?** I designed a check-in at a designated point in the pickup line to give staff that earlier signal. At the vehicle, staff would still check the physical car tag before releasing the students.

## How I designed the workflow

I defined a **Pickup Check-In Point** within the school’s car line. The school would choose where to place the sign based on its traffic layout. When the driver reaches that point and is stopped, the guardian can check in. The sign gives families a specific place and moment to act, and the check-in gives staff a signal to start preparing the students.

![Proposed Pickup Check-In Point sign asking guardians to check in when stopped](../screenshots/concepts/pickup-check-in-point-sign.webp)

*Signage concept for a designated check-in point.*

| Step | What happens |
|---|---|
| **School Office** | Using the school’s initial authorization, staff select the students a guardian may access and create an invitation. After activation and sign-in, the guardian sees the students linked to that account. |
| **Pickup Check-In Point** | The guardian checks in while stopped. Vehicle details are optional. The family enters the virtual queue as a single pickup. |
| **Dismissal Zone** | Staff mark each expected student as ready at the checkout point. Siblings stay grouped under one family, so staff can see when one child is ready and another is still waiting. |
| **Car Line** | Staff compare the physical car tag with the family’s pickup record. They complete the pickup after confirming that the expected students are in the vehicle. The family then leaves the active queue. |

## Business rules and exceptions

For the MVP, I prioritized one complete pickup journey and two exceptions staff could encounter in the car line: a family arriving without digital check-in and a missing or mismatched tag. I defined what each role needed to know and do at those handoffs.

- **One active pickup per family.** A repeat check-in uses the existing pickup. Readiness is tracked separately for each student. Car Line can complete the pickup when the expected students are ready and staff make the required confirmations.
- **Vehicle details are optional.** A make, model, or color can help staff identify a car. The code on the guardian’s screen is for reference. At the vehicle, staff check the physical tag.
- **Staff can handle an arrival without digital check-in.** If a driver arrives with the physical tag and cannot check in, Car Line staff can look up the family and register the arrival. Dismissal Zone can see that the vehicle is already there and prioritize preparing the students.
- **Missing or mismatched tags go to the school office.** The driver follows the school’s existing verification procedure.
- **Access follows each role’s responsibilities.** Guardian access is scoped to the students linked to the account. School Office, Dismissal Zone, and Car Line have separate staff permissions.

![Fictional physical car tag with the family pickup code M02](../screenshots/concepts/family-pickup-tag-m02.webp)

*Example dashboard tag using the same fictional code, M02, as the prototype.*

![Car Line prototype showing two students ready and the required staff confirmations](../screenshots/prototype/04-car-line-verification.webp)

*Car Line screen for the same family. Staff confirm the tag match and that the expected students are in the vehicle.*

## Who makes the release decision

The school determines who is authorized to pick up each student, verifies identity when required, and makes the final release decision. The app coordinates arrivals, shows readiness, and records staff confirmations. Staff compare the physical car tag with the family’s pickup record at the vehicle. A missing or mismatched tag sends the driver to the school office for identity verification and confirmation of pickup authorization under the school’s procedures. The guardian account’s access is scoped to the students the school linked to it. The digital check-in records arrival, and the code on the guardian’s screen is for reference.

## What I demonstrated

I used a fictional family with two siblings to walk through the prototype. The guardian checked in without entering vehicle details. Dismissal staff marked one sibling ready, and Car Line showed **1 of 2 ready**. Once the second sibling was ready, Car Line showed **2 of 2 ready** and presented the final confirmations. After staff confirmed the tag match and that both students were in the vehicle, the pickup was recorded as complete and the family left the active queue.

The walkthrough demonstrates how the proposed process works across the guardian and staff screens. Changes to real dismissal times or staff workload would need to be evaluated in a school pilot.

[View the complete prototype walkthrough in screenshots](../screenshots/README.md#working-prototype)

## My contribution

I observed the existing process, identified the coordination problem, and translated it into a workflow with clear responsibilities, business rules, and exception paths. I documented what each role needed to see and used the prototype to check the handoffs from arrival through release. I used AI assistance during parts of the design and development, including exploring interface concepts and working through implementation. I defined the requirements and made the product decisions documented in this case study.

## Technology and code review

I developed the application with **C# and ASP.NET Core MVC on .NET 10**. The interface uses **Razor, HTML, CSS, and JavaScript**. I used **Entity Framework Core and SQL Server** for persistence, **ASP.NET Core Identity** for sign-in and role permissions, and **xUnit with SQLite** for relational test scenarios.

**Contact me to request a review of the source code or a walkthrough of the application.** I maintain the source code in my private repository. [LinkedIn](https://www.linkedin.com/in/fabianett-salas-ibarra/)
