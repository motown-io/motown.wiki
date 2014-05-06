## Security setup
```
TODO: describe (initial) security setup/config/settings that have to be done
```

## Registering new Charging Stations

New Charging Stations have to be **accepted** and **configured** before they are fully operational. Until that, any bootnotification requests from the Charging Station will be rejected.

### Accepting
To avoid unknown/unwanted Charging Stations in the system, a manual acceptance is required to complete the registration. Use the operator API it's [AcceptChargingStation](Operator-API#acceptchargingstation) to do so. 

### Configuring
Based on the 'chargePointVendor' and 'chargePointModel', an automatic configuration attempt will be made for any unconfigured Charging Station that boots. This requires the configuration to be present in the [Configuration Add on](Charging-Station-Configuration-Add-on#configuration-flow).

Any missing vendor-model configuration can be added through the [Configuration-API](Configuration API#create-charging-station-type).