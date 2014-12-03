No third party applications like message brokers or database servers are required to run the single application setup.

Note: this Motown sample doesn't work on Java 8. [See this issue for the current status.](https://github.com/motown-io/motown/issues/44)

## Running the sample
- Run with the built in 'Maven Jetty Plugin' by executing the `mvn jetty:run` target.
- Or deploy the packaged `war` file to a Java EE 6 compatible application server (only web profile is needed). See [Java EE Compatibility][java-ee-compatibility] for more information.

## Exploring the sample

The [Demo UI][simple-demo-ui] provides a simple User Interface to trigger actions on Charging Stations. Once the sample is running on your local machine you can click [this link][simple-demo-ui] to open the Demo UI in your browser.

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

[simple-demo-ui]: http://localhost:8089/
[java-ee-compatibility]: http://www.oracle.com/technetwork/java/javaee/overview/compatibility-jsp-136984.html "Java EE Compatibility"
[simple-operator-api]: http://localhost:8089/rest/operator-api/
[simple-config-api]: http://localhost:8089/rest/config/
[simple-ocpps12]: http://localhost:8089/services/centralSystemServiceOcpp12
[simple-ocpps12-wsdl]: http://localhost:8089/services/centralSystemServiceOcpp12?wsdl
[simple-ocpps15]: http://localhost:8089/services/centralSystemServiceOcpp15
[simple-ocpps15-wsdl]: http://localhost:8089/services/centralSystemServiceOcpp15?wsdl
[simple-ocppj15]: ws://localhost:8089/websockets
[simple-ocppj15-example]: ws://localhost:8089/websockets/CS001
[simple-soap-services]: http://localhost:8089/services/
[simple-vas]: http://localhost:8089/services/vasPublisherService
[simple-vas-wsdl]: http://localhost:8089/services/vasPublisherService?wsdl