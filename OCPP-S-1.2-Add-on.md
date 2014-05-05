# Responsibility
The OCPP S 1.2 Add-on handles the communication to and from Charging Stations that support the Open ChargePoint Protocol v1.2.

This Add on is setup according to the same principles as the [OCPP S 1.5 Add on](OCPP S 1.5 Add on).
As the predecessor of OCPP v1.5 it provides a little less functionality (strikethrough is not supported in OCPP v1.2):

**_Initiated by the Charging Station:_** Authorize, Boot Notification, ~~Data Transfer~~, Diagnostics Status 
Notification, Firmware Status Notification, Heartbeat, Meter Values, Start Transaction, Status 
Notification and Stop Transaction.
 
**_Initiated by Motown:_** ~~Cancel Reservation~~, Change Availability, Change Configuration, Clear 
Cache, ~~Data Transfer~~, ~~Get Configuration~~, Get Diagnostics, ~~Get Local List Version~~, Remote Start 
Transaction, Remote Stop Transaction, Reserve Now, Reset, ~~Send Local List~~, Unlock Connector and 
Update Firmware. 

The Charging Station communication will get 'linked' to this specific add-on upon receipt of the Charging Station's BootNotification. Allowing Motown to support different versions of the OCPP protocol in parallel.

Configuration and usage of this Add on is similar to the v1.5 Add on, so for more information see [OCPP S 1.5 Add on](OCPP S 1.5 Add on).

