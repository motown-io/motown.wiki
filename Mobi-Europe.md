## Mobi Europe plugin for Motown

Mobi Europe is based on a System of Systems (SoS) approach establishing open interfaces between the different initiatives and allowing for the exchange of information, setting the basis for a pan-European network of services associated to electro-mobility, whilst respecting national and local differences. The project will interconnect service agents, final users and regulators. The project looks at it from the collaborative point of view – all stakeholders are both information users and information providers.

More information on [the official webpage](http://www.mobieurope.eu)
___

The Motown implementation of the Mobi Europe module features two modules that can be used separately: a Source module and a Destination module. The Source module provides interaction with the user whom performs a transaction, while the Destination module communicates with the back office system that controls the service. 

A basic diagram of the communication flow:

    [User] <- 1 -> [Source] <- 2 -> [Destination] <- 3 -> [Motown] <- 4 -> [Charging station]

- 1: Request from user app to the Source rest endpoint
- 2: Soap communication between Source and Destination
- 3: Internal communication between Destination and Motown (Command/Event based)
- 4: Ocpp communication between Motown and Charging station

## Source module

The source module will accept a request from the user app for any Mobi Europe operation. These requests can either be:
- authorize
- requestStartTransaction
- requestStopTransaction
- getLocalServicesList (optional)
- getLocalServiceStatus (optional)

_The authorize operation is dependent on the app sending it the pmsIdentifier of the charging station (identifier for the back office which controls this charging station)._

The task of the Source module is authenticate whether or not the user is allowed to use the charging station (The Destination module will trust the Source module and do no further checking of the provided user credentials). Once the user is validated and the Destination module which the charging station is connected to is known, the Source module will send a SOAP request to it.

## Destination module