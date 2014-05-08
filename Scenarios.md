To get an impression how all modules/add-ons work together a few flows have been visualized.

## Unconfigured charging station boots

When a charging station (re)boots it sends out a "BootNotification". In the flow below, the charging station is a SOAP OCPP 1.5 charging station that sends out a "BootNotification" to Motown. The OCPP module checks if it knows the charging station, here it does and it sends out a "BootChargingStationCommand". The core receives that command via the command bus (not visualized). The core checks if the charging station has been configured before. It has not so it sends out a "UnconfiguredChargingStationBootedEvent". The next flow describes an add-on that listens for that specific event.

![Flow of a unconfigured charging station bootnotification][bootnotification-unconfigured-charging-station-img]

The charging station configuration add-on listens for "UnconfiguredChargingStationBootedEvent". The add-on checks its local database to see if the vendor and model mentioned in the event are known. Here the combination is known and the add-on creates a "ConfigureChargingStationCommand" with the configuration and sends it. The Motown core receives that command, updates its information about that charging station and sends out an event to indicate the charging station has been configured.

Other add-ons will listen for that event and update their own representation of that charging station.

![Flow of configuring a charging station][configure-charging-station-img]

```
TODO boot/register/configuration scenario
TODO authorize and start transaction
TODO something initiated from the Operator API
```

[bootnotification-unconfigured-charging-station-img]: assets/flows/bootnotification-unconfigured-charging-station.png
[configure-charging-station-img]: assets/flows/configure-charging-station.png
