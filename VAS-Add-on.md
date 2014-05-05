# Responsibility

The VAS add-on is responsible for implementing the VAS (Value Added Services) specification. It can be used by third parties to 'add value' by using information about the charging station(s) in the Motown system. Via the VAS interface they can obtain information about the location, type and status of charging stations. The VAS interface also implements a push-mechanism. External parties can subscribe to get updates about the status of charging stations.

# Flow

A third party uses the VAS SOAP interface to subscribe to the VAS service provided by the Motown installation. After subscribing the 'GetChargePointInfo' service can be used to obtain information about the charging stations. After subscribing Motown will also be sending charging station status updates to the 'deliveryAddress' given at subscribing. Motown will keep sending status updates until 'unsubscribe' has been called.

- third pary uses VAS SOAP interface to subscribe
- after subscribing 'GetChargePointInfo' can be called for charging station information
- Motown will send status updates to the 'deliveryAddress' given at subscribing

# Implementing a VAS subscriber

To be able to receive status updates from Motown the [VAS subscriber WSDL](https://github.com/motown-io/motown/blob/develop/vas/v10-soap/src/main/webapp/WEB-INF/wsdl/VasSubscriberService.wsdl) should be implemented. When subscribing to the Motown VAS interface, the address of the subscriber service must be given.

A sample 'subscribeRequest':

```xml
<soap:Envelope xmlns:soap="http://www.w3.org/2003/05/soap-envelope" xmlns:ns="urn://Vas/Cs/2010/12/">
   <soap:Header xmlns:wsa="http://www.w3.org/2005/08/addressing">
      <ns:subscriberIdentity>THIRD_PARTY</ns:subscriberIdentity>
      <wsa:Action>/Subscribe</wsa:Action>
      <wsa:MessageID>uuid:bacb6dbb-0a9b-40d5-822d-3ac4595c103c</wsa:MessageID>
   </soap:Header>
   <soap:Body>
      <ns:subscribeRequest>
         <ns:deliveryAddress>http://third-party.com:8080/VasSubscriptionService</ns:deliveryAddress>
      </ns:subscribeRequest>
   </soap:Body>
</soap:Envelope>
```

# Configuring the add-on

# API