# Obtaining the source code

The Motown source code is on github. To download it, run:

`git clone https://github.com/motown-io/motown.git`

# Building Motown
Maven is used as the build tool for Motown. See the [Maven website][maven] for more information. Install version 3.0.5 or higher and use the default maven commands to build Motown.

To build run `mvn install`.

# Running the samples

Motown is able to run in different setups. We have included two sample setups in the samples directory. A simple, easy setup which consists of the complete Motown platform as a single application and a distributed setup which splits the platform into several independently running applications.

Both sample-setups offer different runtime characteristics but they are not intended to be used in production. Carefully compose Motown to match your system's (non) functional requirements and use the samples as inspiration but don't expect these to be a perfect fit for your requirements.

# Single application setup

## Running

### Maven

No third party applications like message brokers or database servers are required to run the simple setup.

- Run `mvn jetty:run` target.

### Deploy on application server

You can also choose to deploy you packaged `war` file to a Java EE 6 compatible application server (only web profile is needed). See [Java EE Compatibility][java-ee-compatibility] for more information.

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

# Distributed application setup

## Running

You need to run [RabbitMQ][rabbitmq] in order to run the distributed setup.
The remainder of elements is based on local databases and a filesystem event store.

- Install RabbitMQ
- Create a new virtual host "io.motown"
- Create a user "motown" with password "motown" (and give rights to io.motown virtual host). This can be done with the RabbitMQ management plugin (normally running [here][local-rabbitmq])
- Check out the motown-io sources with git
- Build with `mvn install`
- Every runnable component has its own `mvn jetty:run target`.

You need to run:

  * Core domain, found in 'domain/app'
  * OCPP SOAP add on, found in ocpp/soap
  * Operator API, found in operator-api/json

## Exploring the distributed sample

The distributed sample runs the functional endpoints at:

- [Core Domain][distributed-core]
- [OCPP SOAP add on][distributed-ocpps15] - [WSDL][distributed-ocpps15-wsdl]
- [Operator API][distributed-operator-api]

# Next steps

## Scenarios

Now that Motown is up and running the next step would be connecting charging stations. The [scenarios](Scenarios) give an insight in a number of flows, including the adding of charging stations.

## Technical architecture

Before building your own eMobility system on top of Motown it is suggested to take a look at the [technical architecture](Technical-Architecture). This contains an insight in the overall architecture and links to detailed descriptions of the components which together form Motown.

## Implementers guide

The [implementers guide](Implementers-Guide) is a guide for building an eMobility system using Motown.

[maven]: http://maven.apache.org "Maven - Welcome to Apache Maven"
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
[rabbitmq]: http://www.rabbitmq.com/ "RabbitMQ - Messaging that just works"
[local-rabbitmq]: http://localhost:15672
[distributed-core]: http://localhost:8080 "Core"
[distributed-ocpps15]: http://localhost:8083 "OCPP/S 1.5"
[distributed-ocpps15-wsdl]: http://localhost:8083/centralSystemService?wsdl "OCPP/S 1.5 WSDL"
[distributed-operator-api]: http://localhost:8081 "Operator API"