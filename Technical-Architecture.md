## Architectural Approach

Motown's architectural requirements, as described on the [[Overview|Overview#architectural-requirements]] page, lead to the following architectural approach.

* An asynchronous, event driven platform for scalability.
* Event sourcing will be used to keep track of history.
* Domain-driven design will be used to capture the domain logic.
* Add-ons integrate using an event structure so third parties can develop both open and closed add-ons.
* The platform can be composed for its runtime (from lightweight to heavy load).
* The system will be based on open source components so third party developers can easily contribute to the system or its add-ons.

![Hexagonal architecture][hexagonal-img]

This architectural approach leads to a number of design decisions. The first of these is applying [Alistair Cockburn’s “hexagonal architecture”, also known as “ports and adapters”][cockburn-hexagonal]. In short, the hexagonal architecture prescribes developing the core of your application without a dependency on your UI, database, or other inputs and outputs. This separation between inputs, outputs and the behavior or logic of your application allows for a composable system, which allows extension from third party add-ons. This is achieved as follows:

* Composability is enabled by giving implementations of the system the freedom to choose its own persistence and communication solutions. For instance, event sourcing could be enabled using persistence solutions ranging from simple file system storage to large clustered databases. 
* Add-ons are enabled because the core of the application is agnostic to its inputs and outputs. These inputs and outputs can be provided by first party Motown add-ons but could also be provided by third party add-ons (open or closed).











Motown's technical architecture is based on a set of principles. The most important principles being:

* CQRS
* Event Sourcing
* Domain Driven Design

These concepts and more are explained in [these slides](assets/slides/20140312MotownTechnicalArchitecture.pdf). Be sure to follow the links in the slides as these contain invaluable background information on the aforementioned concepts.

```
TODO describe architecture and principles used (link to explanations?)
```

## Components

Motown consists of several components. Each of these has their distinct part to play in a Motown system.

* [[Motown Core]]
* [[Operator API Add-on]]
* [[Charging Station Configuration Add-on]]
* [[OCPP/S 1.2 Add-on]]
* [[OCPP/S 1.5 Add-on]]
* [[OCPP/J 1.5 Add-on]]
* [[VAS Add-on]]
* [[Identification Authorization Add-on]]
* etc.

```
TODO: give a short summary of the components in the list above.
Create pages and give a more complete description of the components on the pages themselves.
```

## Scenarios

```
TODO it would be useful to describe some common scenarios and how these 'flow' through the different components.
TODO we might need to put this on a different page
TODO boot/register/configuration scenario
TODO authorize and start transaction
TODO something initiated from the Operator API
```

## Security

```
TODO: describe Motown's security model.
Describe what efforts we took to ensure security, what has been taken care of for implementers and what implementers need to take care of themselves.

```

## 

[cockburn-hexagonal]: http://alistair.cockburn.us/Hexagonal+architecture "Alistair Cockburn's hexagonal architecture"
[hexagonal-img]: assets/images/ports-and-adapters.png "Alistair Cockburn's hexagonal architecture, or "ports and adapters" from http://www.dossier-andreas.net/software_architecture/ports_and_adapters.html"