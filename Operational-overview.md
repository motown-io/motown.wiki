## Registering new Charging Stations

Motown offers different ways of registering your Charging Stations with the system. 

### Bootnotification
In order to register itself with the Motown Central System, a Charging Station just has to send an OCPP bootnotification request. 
After the bootnotification has been received, the new Charging Station has to be manually accepted to complete the registration. This is typically done through an User Interface by sending an AcceptChargingStationCommand, or the Operator API [Register](Operator API#register) command.

### Operator API
Another way of registering new Charging Stations is through the Operator API [Register](Operator API#register) command. This API command will mark the new Charging Station accepted.  