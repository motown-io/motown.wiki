# Resources

## ChargingStation

### Example

```json
[
   {
      "id":"MOTOWN001",
      "protocol":"OCPPS15",
      "updated":"2014-04-14T09:48:46:000Z",
      "created":"2014-04-14T09:44:30:000Z",
      "lastTimeBooted":"2014-04-14T09:44:31:000Z",
      "lastContact":"2014-04-14T09:44:31:000Z",
      "accepted":true,
      "reservable":false,
      "latitude":51.464055,
      "longitude":5.794529,
      "addressLine1":"Helmondseweg 2",
      "addressLine2":"",
      "postalCode":"",
      "city":"Deurne",
      "region":"",
      "country":"The Netherlands",
      "accessibility":"PUBLIC",
      "availability":"OPERATIVE",
      "status":"AVAILABLE",
      "attributes":{
         "anAttribute":true,
         "anotherAttribute":"This is a string!"
      },
      "configurationItems":{
         "HeartBeatInterval":900,
         "ResetRetries":3
      },
      "evses":[
         {
            "id":"1",
            "status":"AVAILABLE",
            "availability":"OPERATIVE",
            "connectors":[
               {
                  "maxAmp":11,
                  "phase":3,
                  "voltage":1,
                  "chargingProtocol":"MODE3",
                  "current":"AC",
                  "type":"C_TYPE_2"
               },
               {
                  "maxAmp":11,
                  "phase":3,
                  "voltage":1,
                  "chargingProtocol":"MODE3",
                  "current":"AC",
                  "type":"TESLA"
               }
            ]
         },
         {
            "id":"2",
            "status":"OCCUPIED",
            "availability":"OPERATIVE",
            "connectors":[
               {
                  "maxAmp":11,
                  "phase":3,
                  "voltage":1,
                  "chargingProtocol":"MODE3",
                  "current":"AC",
                  "type":"C_TYPE_2"
               },
               {
                  "maxAmp":11,
                  "phase":3,
                  "voltage":1,
                  "chargingProtocol":"MODE3",
                  "current":"AC",
                  "type":"TESLA"
               }
            ]
         }
      ],
      "openingTimes":[
         {
            "day":"MONDAY",
            "timeStart":"09:00",
            "timeStop":"17:00"
         },
         {
            "day":"TUESDAY",
            "timeStart":"09:00",
            "timeStop":"17:00"
         }
      ]
   }
]
```

## Transaction

### Example

```json
[
   {
      "id":"MOTOWN003_OCPPS15_1",
      "updated":"2014-04-14T12:00:52:000Z",
      "created":"2014-04-14T11:58:59:000Z",
      "chargingStationId":"MOTOWN003",
      "evseId":"1",
      "idTag":"12345AF",
      "meterStart":1,
      "started":"2014-04-14T12:00:52:000Z"
   },
   {
      "id":"MOTOWN003_OCPPS15_2",
      "updated":"2014-04-14T12:00:52:000Z",
      "created":"2014-04-14T11:58:59:000Z",
      "chargingStationId":"MOTOWN004",
      "evseId":"1",
      "idTag":"54321AF",
      "meterStart":1,
      "meterStop":400,
      "started":"2014-04-14T12:00:52:000Z",
      "stopped":"2014-04-14T11:58:59:000Z"
   }
]
```
## Commands