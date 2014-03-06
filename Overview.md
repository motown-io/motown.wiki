Motown's mission is to create an open source, industry-supported charge point management solution, facilitating the development of value added services for EV end-users.

The founders of Motown strongly believe that this is the right moment to start open source initiatives for a relatively new but fast-growing market – electric vehicles. By standardizing communication between charge points and the outside world right now, we aim to ‘grow the pie’ and increase the viability of added value services in the future. This will benefit all stakeholders in the EV-market, from charge point vendors to mobility service providers and ultimately EV drivers.

Motown is an [Apache 2.0 licensed project][license].

[license]: https://github.com/motown-io/motown/blob/develop/LICENSE

## Context

![Motown's context](assets/images/context.png)

The above image shows the context in which Motown aims to operate.

- __Infrastructure layer__, which consists of the hardware required to run a charging station infrastructure (e.g. electric vehicles, charging stations).
- __Shared services__, which consists of the software and services required to manage the components of the infrastructure layer.
- __Application layer__, which consists of the applications (on top of the shared services) that enable the current market roles. Examples of this are charge point management systems, mobile apps and clearing houses.
- __Market roles__, which consists of the roles which are currently being fulfilled by the Motown stakeholders. Examples of these are organizations which operate charging stations and/or provide charging services.

Motown aims to connect applications in the application layer with the components in the infrastructure layer. The applications in the application layer are developed to enable the organizations which fulfill market roles to add their value to the EV market. The applications which already exist all had to solve similar problems like how to communicate with charging stations using [OCPP][oca] (or related protocols) and how to integrate with commonly used clearing houses. Motown aims to ease the development of these applications in the future and the maintenance of the current ones by sharing the effort.

__Motown does not compete with existing EV solutions like charging station management systems. It aims to be a common platform to solve the problems everyone in the EV market has encountered because of the shared services in the market. Therefore, Motown will not have a web UI which can be used to manage charging stations (besides some demos and examples which explain how to build your own UI or adapt your existing one).__


## Open Source

Motown is an open source project for several reasons.

- __Ensure a shared effort.__ All the organizations which have built and will build software to communicate with charging stations will have to solve the same problems. Let's fix those problems together so everyone can focus on the their added value to the market.
- __Create a reference platform for manufacturers, operators, providers, and app builders.__ Interfaces which are implemented by more than one organization often suffer from interpretation differences between implementers. These differences are usually subtle but lead to increased costs for compliance and testing. Motown aims to offer standardized, open, reference implementations for these interfaces by lowering the cost of implementation and therefore increasing their adoption.
- __Fully transparent in its function.__ To achieve the above, transparency is of the utmost importance.

[oca]: http://www.openchargealliance.org/ "Open Charge Alliance"
