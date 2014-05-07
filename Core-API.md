# Functional Overview
The Motown Core is the heart of the system which keeps track of the state of the aggregates. As the Core has been built on the Axon Framework, the Core-API allows add-ons to communicate with the Core through Commands and Events. 

The available commands and events are located in the package `io.motown.domain.api.chargingstation` located in the core-api project.

## Sending Commands to the Core
In order to send commands to the Core, an Axon CommandBus and CommandGatewayFactory are necessary.
Sample configuration:
```xml
    <axon:command-bus id="commandBus">
        <axon:handlerInterceptors>
            <bean class="io.motown.domain.utils.axon.CorrelationCommandHandlerInterceptor"/>
            <bean class="org.axonframework.commandhandling.interceptors.LoggingInterceptor"/>
        </axon:handlerInterceptors>
    </axon:command-bus>

    <bean id="domainCommandGateway" class="org.axonframework.commandhandling.gateway.CommandGatewayFactoryBean">
        <property name="commandBus" ref="commandBus"/>
        <!-- Interface which defines the specific commands to be sent -->
        <property name="gatewayInterface" value="io.motown.ocpp.viewmodel.domain.DomainCommandGateway"/>
    </bean>
```
Next the defined CommandGatewayFactory can be used to send the commands.

## Listening to Events that are being published

```
TODO
```