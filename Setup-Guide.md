Motown is able to run in several different setups. We've included several setups in the samples directory. A simple, easy setup which consists of the complete Motown platform as a single application and a distributed setup which splits the platform into several independently running applications.

Both setups offer different runtime characteristics but they're not intended to be used in production. Carefully compose Motown to match your system's (non) functional requirements and use the samples as inspiration but don't expect these to be a perfect fit for your requirements.

# Building Motown

## Maven

Maven is used as the build tool for Motown. See the [Maven website][maven] for more information. Install version 3.0.5 or higher and use the default maven commands to build Motown.

# Simple setup

## Running

No third party applications like message brokers or database servers are required to run the simple setup.

- Build with `mvn install`.
- Run `mvn jetty:run` target.

## Testing

- [Demo UI][simple-demo-ui]
- [Root of Operator API][root-operator-api]

# Distributed setup

## Running

You need to run [RabbitMQ][rabbitmq] in order to run the distributed setup.
The remainder of elements is based on local databases and a filesystem event store.

- Install RabbitMQ
- Create a new virtual host "io.motown"
-  Create a user "motown" with password "motown" (and give rights to io.motown virtual host). This can be done with the RabbitMQ management plugin (normally running [here][local-rabbitmq])
- Check out the motown-io sources with git
- Build with `mvn install`
- Every runnable component has its own `mvn jetty:run target`.

You need to run:

  * Core domain, found in 'domain/app'
  * OCPP SOAP add on, found in ocpp/soap
  * Operator API, found in operator-api/json

## Testing

The distributed sample runs the functional endpoints at:

- [Core Domain][distributed-core]
- [OCPP SOAP add on][distributed-ocpps15] - [WSDL][distributed-ocpps15-wsdl]
- [Operator API][distributed-operator-api]

[maven]: http://maven.apache.org "Maven - Welcome to Apache Maven"
[simple-demo-ui]: http://localhost:8089/demo.html
[root-operator-api]: http://localhost:8089/rest/operator-api/
[rabbitmq]: http://www.rabbitmq.com/ "RabbitMQ - Messaging that just works"
[local-rabbitmq]: http://localhost:15672
[distributed-core]: http://localhost:8080 "Core"
[distributed-ocpps15]: http://localhost:8083 "OCPP/S 1.5"
[distributed-ocpps15-wsdl]: http://localhost:8083/centralSystemService?wsdl "OCPP/S 1.5 WSDL"
[distributed-operator-api]: http://localhost:8081 "Operator API"