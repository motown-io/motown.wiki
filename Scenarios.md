To get an impression how all modules/add-ons work together a few flows have been visualized.

## Unconfigured charging station boots

When a charging station (re)boots it sends out a "BootNotification". In the flow below, the charging station is a SOAP OCPP 1.5 charging station that sends out a "BootNotification" to Motown. The OCPP module checks if it knows the charging station, here it does and it sends out a "BootChargingStationCommand". The core receives that command via the command bus (not visualized). The core checks if the charging station has been configured before. It has not so it sends out a "UnconfiguredChargingStationBootedEvent". The next flow describes an add-on that listens for that specific event.

![Flow of a unconfigured charging station bootnotification][bootnotification-unconfigured-charging-station-img]

The charging station configuration add-on listens for "UnconfiguredChargingStationBootedEvent".

```
TODO boot/register/configuration scenario
TODO authorize and start transaction
TODO something initiated from the Operator API
```

[bootnotification-unconfigured-charging-station-img]: assets/flows/bootnotification-unconfigured-charging-station.png
