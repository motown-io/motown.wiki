# Responsibility

The charging station configuration add-on is responsible for configuring charging stations that haven't been configured yet.

# Configuration flow

When a charging station, which has not been configured in Motown yet, sends a boot notification, the Motown core sends out a UnconfiguredChargingStationBootedEvent. The charging station configuration add-on listens for that event and looks in its local storage if it can find the configuration for the vendor and model mentioned in that event. The configuration consists of a set of evses, which itself consists of a set of connectors. If the configuration is found the configuration add-on sends out a ConfigureChargingStationCommand which contains the configuration information. If the configuration is not found no action is taken. The configuration add-on will respond the next time the charging station will send a boot notification to Motown.

Creating a configuration for a vendor and model can be done using the [API](Charging-Station-Configuration-Add-on#API).

Summary of the flow:

- (unknown) charging station sends a boot notification to Motown
- if the charging station is unknown or unconfigured Motown core sends out a UnconfiguredChargingStationBootedEvent
- charging station configuration add-on listens for that event
- the add-on checks its local storage if it knows the configuration for the vendor and model combination
- if so: the add-on sends out a ConfigureChargingStationCommand
- if not: the add-on takes no action and will pick up the next UnconfiguredChargingStationBootedEvent where the cycle repeats

# Configuring the add-on

# API

A description of the API can be found [here](Configuration-API).