## Architectural Approach

Motown's architectural requirements, as described on the [[Overview|Overview#architectural-requirements]] page, lead to the following architectural approach.

* An asynchronous, event driven platform for scalability.
* Event sourcing will be used to keep track of history.
* Domain-driven design will be used to capture the domain logic.
* Add-ons integrate using an event structure so third parties can develop both open and closed add-ons.
* The platform can be composed for its runtime (from lightweight to heavy load).
* The system will be based on open source components so third party developers can easily contribute to the system or its add-ons.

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