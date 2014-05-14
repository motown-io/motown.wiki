![Scope of Motown's subsystems mapped on high level application architecture][cqrs-scope-img]

Motown can be extended with custom Add-Ons. These communicate with the Core through Axon commands and events in a CQRS way (See [[Technical Architecture]]). 

The [[Core API]] provides the commands that can be given to the Core, and the events that can be listened for.

[cqrs-scope-img]: assets/images/cqrs-scope.png "Motown's subsystem scopes mapped on the CQRS architectural overview"