# Responsibility

The VAS add-on is responsible for implementing the VAS (Value Added Services) specification. It can be used by third parties to 'add value' by using information about the charging station(s) in the Motown system. Via the VAS interface they can obtain information about the location, type and status of charging stations. The VAS interface also implements a push-mechanism. External parties can subscribe to get updates about the status of charging stations.

# Flow

A third party uses the VAS SOAP interface to subscribe to the VAS service provided by the Motown installation. After subscribing the 'GetChargePointInfo' service can be used to obtain information about the charging stations. After subscribing Motown will also be sending charging station status updates to the 'deliveryAddress' given at subscribing. Motown will keep sending status updates until 'unsubscribe' has been called.

- third pary uses VAS SOAP interface to subscribe
- after subscribing 'GetChargePointInfo' can be called for charging station information
- Motown will send status updates to the 'deliveryAddress' given at subscribing

# Implementing a VAS subscriber



# Configuring the add-on

# API