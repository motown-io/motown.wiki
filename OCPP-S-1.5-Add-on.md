# Responsibility
The OCPP S 1.5 Add-on handles the communication to and from Charging Stations that support the Open ChargePoint Protocol v1.5.

**Initiated by the charge point:** Authorize, Boot Notification, Data Transfer, Diagnostics Status 
Notification, Firmware Status Notification, Heartbeat, Meter Values, Start Transaction, Status 
Notification and Stop Transaction.
 
**Initiated by Motown:** Cancel Reservation, Change Availability, Change Configuration, Clear 
Cache, Data Transfer, Get Configuration, Get Diagnostics, Get Local List Version, Remote Start 
Transaction, Remote Stop Transaction, Reserve Now, Reset, Send Local List, Unlock Connector and 
Update Firmware. 

The Charging Station communication will get 'linked' to this specific add-on upon receipt of the Charging Station's BootNotification. Allowing Motown to support different versions of the OCPP protocol in parallel.

# Technology
The OCPP standard is implemented using the Simple Object Access Protocol(SOAP), specifically SOAP v1.2. 

# Configuration


Spring context xml
```xml
<bean id="centralSystemServiceOcpp15" class="io.motown.ocpp.v15.soap.centralsystem.MotownCentralSystemService">
        <property name="domainService" ref="ocppDomainService"/>
        <property name="continuationTimeout" value="${io.motown.ocpp.v15.soap.cxf.continuation.timeout}"/>
        <property name="heartbeatIntervalFallback" value="${io.motown.ocpp.viewmodel.heartbeat.interval}"/>
        <property name="soapHeaderReader">
            <bean class="io.motown.ocpp.soaputils.header.SoapHeaderReader"/>
        </property>
        <property name="addOnId" value="1"/>
    </bean>

    <jaxws:endpoint implementor="#centralSystemServiceOcpp15"
                    address="/centralSystemServiceOcpp15">
        <jaxws:inInterceptors>
            <ref bean="replyToInterceptor"/>
        </jaxws:inInterceptors>
    </jaxws:endpoint>

    <bean id="chargingStationOcpp15ProxyFactory"
          class="io.motown.ocpp.v15.soap.chargepoint.ChargingStationProxyFactory"/>

    <bean id="ocpp15SoapClient" class="io.motown.ocpp.v15.soap.chargepoint.ChargingStationOcpp15SoapClient">
        <property name="domainService" ref="ocppDomainService"/>
        <property name="chargingStationProxyFactory" ref="chargingStationOcpp15ProxyFactory"/>
        <property name="identifyingTokenConverterService">
            <bean class="io.motown.ocpp.v15.soap.chargepoint.IdentifyingTokenConverterService"/>
        </property>
    </bean>

    <bean class="io.motown.ocpp.v15.soap.centralsystem.schema.ObjectFactory"/>

    <bean id="ocppDomainService" class="io.motown.ocpp.viewmodel.domain.DomainService">
        <property name="chargingStationRepository" ref="chargingStationRepositoryOcppWebServices"/>
        <property name="commandGateway" ref="domainCommandGateway"/>
        <property name="eventWaitingGateway" ref="eventWaitingGateway"/>
        <property name="entityManagerFactory" ref="entityManagerFactoryOcppWebServices"/>
        <property name="heartbeatInterval" value="${io.motown.ocpp.viewmodel.heartbeat.interval}"/>
        <property name="reservationIdentifierRepository" ref="reservationIdentifierRepositoryOcppWebServices"/>
        <property name="transactionRepository" ref="transactionRepositoryOcppWebServices"/>
        <property name="userIdentitiesWithAllPermissions" ref="userIdentitiesWithAllPermissions"/>
    </bean>

    <bean id="domainCommandGateway" class="org.axonframework.commandhandling.gateway.CommandGatewayFactoryBean">
        <property name="commandBus" ref="commandBus"/>
        <property name="gatewayInterface" value="io.motown.ocpp.viewmodel.domain.DomainCommandGateway"/>
    </bean>

    <bean id="configurationCommandGateway" class="org.axonframework.commandhandling.gateway.CommandGatewayFactoryBean">
        <property name="commandBus" ref="commandBus"/>
        <property name="gatewayInterface" value="io.motown.ocpp.viewmodel.configuration.ConfigurationCommandGateway"/>
    </bean>

    <bean id="chargingStationRepositoryOcppWebServices"
          class="io.motown.ocpp.viewmodel.persistence.repositories.ChargingStationRepository">
        <property name="entityManagerFactory" ref="entityManagerFactoryOcppWebServices"/>
    </bean>

    <bean id="reservationIdentifierRepositoryOcppWebServices"
          class="io.motown.ocpp.viewmodel.persistence.repositories.ReservationIdentifierRepository">
        <property name="entityManagerFactory" ref="entityManagerFactoryOcppWebServices"/>
    </bean>

    <bean id="transactionRepositoryOcppWebServices"
          class="io.motown.ocpp.viewmodel.persistence.repositories.TransactionRepository">
        <property name="entityManagerFactory" ref="entityManagerFactoryOcppWebServices"/>
    </bean>

    <bean id="ocppWebServicesTransactionManager" class="org.springframework.orm.jpa.JpaTransactionManager">
        <property name="entityManagerFactory" ref="entityManagerFactoryOcppWebServices"/>
    </bean>

    <jdbc:embedded-database id="ocppWebservicesDataSource" type="HSQL"/>

    <bean id="eventWaitingGateway" class="io.motown.domain.utils.axon.EventWaitingGateway">
        <property name="commandBus" ref="commandBus"/>
        <property name="eventBus" ref="eventBus"/>
    </bean>

    <bean id="entityManagerFactoryOcppWebServices"
          class="org.springframework.orm.jpa.LocalContainerEntityManagerFactoryBean">
        <property name="dataSource" ref="ocppWebservicesDataSource"/>
        <property name="packagesToScan" value="io.motown.ocpp.viewmodel.persistence.entities"/>
        <property name="jpaVendorAdapter">
            <bean class="org.springframework.orm.jpa.vendor.HibernateJpaVendorAdapter">
                <property name="database" value="HSQL"/>
                <property name="generateDdl" value="true"/>
            </bean>
        </property>
    </bean>
```

Sample web.xml configuration
```xml
    <servlet>
        <servlet-name>CXFServlet</servlet-name>
        <servlet-class>org.apache.cxf.transport.servlet.CXFServlet</servlet-class>
        <load-on-startup>1</load-on-startup>
        <async-supported>true</async-supported>
    </servlet>

    <servlet-mapping>
        <servlet-name>CXFServlet</servlet-name>
        <url-pattern>/services/*</url-pattern>
    </servlet-mapping>
```

According to the mapping and configuration above, the endpoint of the service will be  http://<server>/services/centralSystemServiceOcpp15. The WSDL can be obtained from http://<server>/services/centralSystemServiceOcpp15?wsdl.