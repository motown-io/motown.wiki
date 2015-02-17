## Mobi Europe plugin for Motown

Mobi Europe is based on a System of Systems (SoS) approach establishing open interfaces between the different initiatives and allowing for the exchange of information, setting the basis for a pan-European network of services associated to electro-mobility, whilst respecting national and local differences. The project will interconnect service agents, final users and regulators. The project looks at it from the collaborative point of view – all stakeholders are both information users and information providers.

More information on [the official webpage](http://www.mobieurope.eu)
___

The Motown implementation of the Mobi Europe module features two modules that can be used separately: a Source module and a Destination module. The Source module provides interaction with the user whom performs a transaction, while the Destination module communicates with the back office system that controls the service. 

A basic diagram of the communication flow:

    [User] <-- (1) --> [Source] <-- (2) --> [Destination] <-- (3) --> [Motown] <-- (4) --> [Charging station]

- 1: Request from user app to the Source rest endpoint
- 2: Soap communication between Source and Destination
- 3: Internal communication between Destination and Motown (Command/Event based)
- 4: Ocpp communication between Motown and Charging station

## Source module

## Destination module