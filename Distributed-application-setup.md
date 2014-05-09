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
- [Operator API][distributed-operator-api], which also contains the basic User Interface.
- [Core Domain][distributed-core]
- [OCPP SOAP add on][distributed-ocpps15] - [WSDL][distributed-ocpps15-wsdl]


[rabbitmq]: http://www.rabbitmq.com/ "RabbitMQ - Messaging that just works"
[local-rabbitmq]: http://localhost:15672
[distributed-core]: http://localhost:8080 "Core"
[distributed-ocpps15]: http://localhost:8083 "OCPP/S 1.5"
[distributed-ocpps15-wsdl]: http://localhost:8083/centralSystemService?wsdl "OCPP/S 1.5 WSDL"
[distributed-operator-api]: http://localhost:8086 "Operator API"