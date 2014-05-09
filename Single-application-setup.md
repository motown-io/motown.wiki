# Single application setup
No third party applications like message brokers or database servers are required to run the simple setup.

## Running
- Run with the built in 'Maven Jetty Plugin' by executing the `mvn jetty:run` target.
- Or deploy the packaged `war` file to a Java EE 6 compatible application server (only web profile is needed). See [Java EE Compatibility][java-ee-compatibility] for more information.

## Exploring the sample

### Links

- [Demo UI][simple-demo-ui]

JSON API's (require authentication token):
- [Operator API][simple-operator-api] ([[API documentation|Operator-API]])
- [Charging station Configuration API][simple-config-api] ([[API documentation|Configuration-API]])

Web socket endpoint:
- OCPP/J 1.5, [ws://localhost:8089/websockets][simple-ocppj15]. Example for charging station with identity _CS001_, [ws://localhost:8089/websockets/CS001][simple-ocppj15-example]

SOAP services overview:
- [Service overview][simple-soap-services]

SOAP WSDLs:
- [OCPP/S 1.2][simple-ocpps12-wsdl]
- [OCPP/S 1.5][simple-ocpps15-wsdl]
- [VAS][simple-vas-wsdl]

### Charging station configuration

The configuration add-on, which ensures Motown knows how to configure the physical layout of the charging station (how many EVSEs? how many sockets? what types?), is preloaded with several vendors and models.

Vendor | Model
------ | -------------
MOTOWN | MODEL1
ACME   | CORP1

### Demo UI credentials

Logging in to the Demo UI is possible using any username with the password `passw`. But only username `root` is granted all permissions.
