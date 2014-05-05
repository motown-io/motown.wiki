# Responsibility
The OCPP S 1.5 Add-on handles the communication to and from Charging Stations that support the Open ChargePoint Protocol v1.5.

**Initiated by the charge point:** Authorize, Boot Notification, Data Transfer, Diagnostics Status 
Notification, Firmware Status Notification, Heartbeat, Meter Values, Start Transaction, Status 
Notification and Stop Transaction.
 
**Initiated by Motown:** Cancel Reservation, Change Availability, Change Configuration, Clear 
Cache, Data Transfer, Get Configuration, Get Diagnostics, Get Local List Version, Remote Start 
Transaction, Remote Stop Transaction, Reserve Now, Reset, Send Local List, Unlock Connector and 
Update Firmware. 

The Charging Station communication will get linked to this add-on upon receipt of the Charging Station's BootNotification. 

# Technology
The OCPP standard is implemented using the Simple Object Access Protocol(SOAP), specifically SOAP v1.2. 

