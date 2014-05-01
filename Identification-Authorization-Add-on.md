# Responsibility

The identification authorization add-on authorizes identifications (eg. RFID tags) that are used to start transactions on charging stations (among other actions). The add-on cannot be used for authentication (user & password checking).

# Authorization flow

Whenever authorization of an identification is required, the Motown core will send out a AuthorizationRequestedEvent. The identification authorization add-on listens for that event and checks its services to see if the identification mentioned in the event is authorized. The add-on can be configured to use multiple authorization services. The add-on will loop through all configured authorization services up until one service responds that the identification is valid, the add-on will send out a GrantAuthorizationCommand and no other authorization service will be checked. If none of the configured services responds that the identification is valid, the add-on will send out a DenyAuthorizationCommand.

At this moment an implementation for [CIR](https://eviolin.ev-services.net/cir/service.asmx) is available.
TODO check if order can be set using a linked set or something.

Summary of the flow:

- charging station sends a request to Motown to authorize an identification
- the Motown core sends out a AuthorizationRequestedEvent
- the identification authorization add-on listens for this event
- the add-on checks the authorization services it have been configured with
- as soon as one service responds that the identification is valid the add-on sends out a GrantAuthorizationCommand
- if no service responds that the identification is valid the add-on sends out a DenyAuthorizationCommand
- the Motown core responds to the received command by sending out a AuthorizationResultEvent with the appropriate AuthorizationResultStatus

# Configuring the add-on

## Command gateway and event listener

To be able to send out commands and receive events the command

As with all configuration samples, Spring is not required but it makes configuration a lot easier. A sample configuration of JPA in this add-on:


```xml
<bean id="commandGateway" class="org.axonframework.commandhandling.gateway.CommandGatewayFactoryBean">
    <property name="commandBus" ref="commandBus"/>
    <property name="gatewayInterface" value="io.motown.identificationauthorization.app.AuthorizationCommandGateway"/>
</bean>

<!-- make sure Axon picks up the EventHandler -->
<axon:annotation-config/>

<bean class="io.motown.identificationauthorization.app.AuthorizationEventListener">
    <property name="commandGateway" ref="commandGateway" />
    <property name="identificationAuthorizationService" ref="identificationAuthorizationService" />
    <property name="addOnIdentity" value="1" />
</bean>
```

## Identification authorization service

```xml
<bean id="identificationAuthorizationService" class="io.motown.identificationauthorization.app.IdentificationAuthorizationService">
    <property name="providers">
        <!-- set of authorization providers which will be queried by the service -->
        <set>
            <bean id="cirAuthentication" class="io.motown.identificationauthorization.cirplugin.CirAuthentication">
                <property name="username" value="cirUserName" />
                <property name="password" value="cirPassword" />
                <property name="endpoint" value="cirEndpoint" />
            </bean>
        </set>
    </property>
</bean>
```
