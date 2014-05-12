
The Motown Platform comes with a number of Add-Ons, which can be configured into the system. In order to create your own eMobility system using Motown you will have to determine which Add-Ons apply to your situation. 

The listing of components below describes each of the available Add-Ons. In case the default Add-Ons do not meet your needs, it is possible to [create your own custom Add-On](Creating a custom Add-On).

## Components

Motown consists of several components. Each of these has their distinct part to play in a Motown system.

![Motown overview][overview-img]

| Component | Role/purpose |
| --- | ---|
| [[Motown Core]] | The basic blocks (core-api) that are to be used in other packages as well as the domain logic (command-handling) around the defined aggregates. |
| [[Operator API Add-on]]* | Provides a JSON endpoint to the system which can be used to trigger several operator related actions (resetting charging stations, unlocking connectors etc). |
| [[Charging Station Configuration Add-on]] | Configures charging stations that are new to the system and provides a JSON endpoint to create and update charging station configurations. |
| [[OCPP/S 1.2 Add-on]]* | Implements OCPP ([Open Charge Point Protocol](http://en.wikipedia.org/wiki/Open_Charge_Point_Protocol)) version 1.2 using SOAP. |
| [[OCPP/S 1.5 Add-on]]* | Implements OCPP (Open Charge Point Protocol) version 1.5 using SOAP. |
| [[OCPP/J 1.5 Add-on]]* | Implements OCPP (Open Charge Point Protocol) version 1.5 using JSON over Web Sockets. |
| [[VAS Add-on]]* | Provides an implementation of the VAS (Value Added Service) interfaces which provides a way to have third parties connect to your Motown instance and display information about the charging stations. |
| [[Identification Authorization Add-on]] | Authorizes identifications (eg. RFID tags) by contacting configured authorization services. Motown provides a service that can connect to [CIR](https://eviolin.ev-services.net/cir/service.asmx). |
(*)=optional

## User Interface
Motown focusses on the backend communication for eMobility Systems, and therefore does not come with a User Interface, user management, or an authentication mechanism. A User Interface on top of Motown will have to be custom created.

The samples folder contains a basic User Interface that connects to the Operator API. 

## Motown APIs

To integrate your own applications into Motown the Motown APIs can be used. A detailed description of the Motown APIs can be found [here](Motown-APIs).

## Security

```
TODO: describe Motown's security model.
Describe what efforts we took to ensure security, what has been taken care of for implementers and what implementers need to take care of themselves.

```

[overview-img]: assets/images/Motown-Overview.png



```
What do implementers need to do to build a system on top of Motown?
Steps?
- Selecting and configuring the needed add-ons (which are mandatory, which are not)
- UI (on top of Operator API, or custom)
    - security
What is done for you, what do you need to do yourself?
- Motown does not offer user management, an authentication mechanism or any infrastructure.


Describe how to define the Maven dependencies once these are available.
```
