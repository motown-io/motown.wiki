# Versioning

API versioning is done using vendor media MIME types. These are used in the `Accept` and `Content-Type` HTTP headers.

The Operator API version 1 MIME type is `application/vnd.io.motown.operator-api-v1+json`.

# Resources

| URL | HTTP method | Description | Links |
| ---- | ------------- | ----- | ---- |
| /operator-api/charging-stations/ | GET | Retrieves all charging stations, including the ones that are not accepted or configured | [Sample](#chargingStation) |
| /operator-api/transactions/ | GET | Retrieves all transactions | [Sample](#transaction) |

## ChargingStation

### Example

```json
[
   {
      "id":"MOTOWN001",
      "protocol":"OCPPS15",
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
      "chargingStationId":"MOTOWN003",
      "evseId":"1",
      "idTag":"12345AF",
      "meterStart":1,
      "started":"2014-04-14T12:00:52:000Z",
      "meterValues":[
         {
            "timestamp":"2014-04-14T12:00:52:000Z",
            "wattHour":1
         },
         {
            "timestamp":"2014-04-14T12:01:52:000Z",
            "wattHour":10
         }
      ]
   },
   {
      "id":"MOTOWN003_OCPPS15_2",
      "chargingStationId":"MOTOWN004",
      "evseId":"1",
      "idTag":"54321AF",
      "meterStart":1,
      "meterStop":400,
      "started":"2014-04-14T12:00:52:000Z",
      "stopped":"2014-04-14T11:58:59:000Z",
      "meterValues":[
         {
            "timestamp":"2014-04-14T12:00:52:000Z",
            "wattHour":1
         },
         {
            "timestamp":"2014-04-14T12:01:52:000Z",
            "wattHour":10
         },
         {
            "timestamp":"2014-04-14T12:02:52:000Z",
            "wattHour":20
         },
         {
            "timestamp":"2014-04-14T12:03:52:000Z",
            "wattHour":30
         },
         {
            "timestamp":"2014-04-14T12:04:52:000Z",
            "wattHour":40
         },
         {
            "timestamp":"2014-04-14T12:05:52:000Z",
            "wattHour":50
         }
      ]
   }
]
```
## Commands
| URL | HTTP method | Description | Links |
| ---- | ------------- | ----- | ---- |
| /operator-api/charging-stations/<chargingStationId>/commands | POST | Executes the given command on the charging station with the given chargingStationId that is enclosed in the URL | [Sample commands](#commands) |

### AddChargingStationOpeningTimes
Adds opening times to a Charging Station. See [SetChargingStationOpeningTimes](#SetChargingStationOpeningTimes) to replace the entire set of opening times.
```json
[
  "AddChargingStationOpeningTimes", 
  {
    "openingTimes": [
      {
        "day": "friday", 
        "timeStart": "12:00", 
        "timeStop": "15:00"
      }, 
      {
        "day": "friday", 
        "timeStart": "20:00", 
        "timeStop": "22:00"
      }
    ]
  }
]
```

### ChangeConfiguration
```json
[
  [
  "ChangeConfiguration", 
  {
    "key": "key", 
    "value": "value"
  }
]
```

### DataTransfer
```json
[
  "DataTransfer", 
  {
    "data": "data", 
    "messageId": "messageId", 
    "vendorId": "vendorId"
  }
]
```

### GrantPermission
```json
[
  "GrantPermission", 
  {
    "commandClass": "io.motown.domain.api.chargingstation.AddChargingStationOpeningTimesCommand", 
    "userIdentity": "testUser"
  }
]
```

### ImproveChargingStationLocation
```json
[
  "ImproveChargingStationLocation", 
  {
    "accessibility": "Paying", 
    "address": {
      "addressLine1": "Markt 8", 
      "addressLine2": "", 
      "city": "Amsterdam", 
      "country": "The Netherlands", 
      "postalCode": "5751 BE", 
      "region": ""
    }, 
    "coordinates": {
      "latitude": 51.464055, 
      "longitude": 5.794529
    }
  }
]
```

### MoveChargingStation
```json
[
  "MoveChargingStation", 
  {
    "accessibility": "Private", 
    "address": {
      "addressLine1": "Groeneweg 2", 
      "addressLine2": "", 
      "city": "Amsterdam", 
      "country": "The Netherlands", 
      "postalCode": "", 
      "region": ""
    }, 
    "coordinates": {
      "latitude": 51.463976, 
      "longitude": 5.793803
    }
  }
]
```

### PlaceChargingStation
```json
[
  "PlaceChargingStation", 
  {
    "accessibility": "public", 
    "address": {
      "addressLine1": "Markt 8", 
      "addressLine2": "", 
      "city": "Amsterdam", 
      "country": "The Netherlands", 
      "postalCode": "5751 BE", 
      "region": ""
    }, 
    "coordinates": {
      "latitude": 51.464055, 
      "longitude": 5.794529
    }
  }
]
```

### Register
```json
[
  "Register",
  {
    "configuration": {
      "evses": [
        {
          "evseId": 1,
          "connectors": [
            {
              "maxAmp": 32,
              "phase": 3,
              "voltage": 240,
              "chargingProtocol": "MODE3",
              "current": "AC",
              "connectorType": "TESLA"
            }
          ]
        },
        {
          "evseId": 2,
          "connectors": [
            {
              "maxAmp": 32,
              "phase": 3,
              "voltage": 240,
              "chargingProtocol": "MODE3",
              "current": "AC",
              "connectorType": "TESLA"
            }
          ]
        }
      ],
      "settings": {
        "key": "value",
        "key2": "value2"
      }
    }
  }
]
```

### RequestAuthorizationListVersion
```json
[
  "RequestAuthorizationListVersion", 
  {}
]
```

### RequestCancelReservation
```json
[
  "RequestCancelReservation", 
  {
    "reservationId": "res1234"
  }
]

```

### ChangeAvailability
```json
[
  "ChangeAvailability", 
  {
    "availability": "inoperative", 
    "evseId": 1
  }
]
```

### RequestClearCache
```json
[
  "ClearCache", 
  {}
]
```

### RequestDiagnostics
```json
[
  "RequestDiagnostics", 
  {
    "targetLocation": "ftp://somewhere.com"
  }
]
```

### RequestGetConfiguration
```json
[
  "RequestGetConfiguration", 
  {}
]
```

### RequestReserveNow
```json
[
  "RequestReserveNow", 
  {
    "evseId": 1, 
    "expiryDate": "2014-03-21T09:30:00Z", 
    "identifyingToken": "token1"
  }
]
```

### ResetChargingStation
```json
[
  "ResetChargingStation", 
  {
    "type": "hard"
  }
]
```

### RequestStartTransaction
```json
[
  "RequestStartTransaction",
  {
    "evseId": 1,
    "identifyingToken": {
      "token": "TOKEN"
    }
  }
]
```

### RequestStopTransaction
```json
[
  "RequestStopTransaction", 
  {
    "id": "transId1234"
  }
]
```

### RevokePermission
```json
[
  "RevokePermission", 
  {
    "commandClass": "io.motown.domain.api.chargingstation.AddChargingStationOpeningTimesCommand", 
    "userIdentity": "testUser"
  }
]
```

### SendAuthorizationList
```json
[
  "SendAuthorizationList", 
  {
    "items": [
      {
        "status": "ACCEPTED", 
        "token": "token1"
      }, 
      {
        "status": "BLOCKED", 
        "token": "token2"
      }, 
      {
        "status": "EXPIRED", 
        "token": "token3"
      }
    ], 
    "listVersion": 1, 
    "updateType": "FULL"
  }
]
```

### SetChargingStationOpeningTimes
```json
[
  "SetChargingStationOpeningTimes", 
  {
    "openingTimes": [
      {
        "day": "monday", 
        "timeStart": "12:00", 
        "timeStop": "15:00"
      }, 
      {
        "day": "monday", 
        "timeStart": "20:00", 
        "timeStop": "22:00"
      }
    ]
  }
]
```

### UnlockEvse
```json
[
  "UnlockEvse", 
  {
    "evseId": 1, 
    "identifyingToken": {
      "token": "TOKEN"
    }
  }
]
```

### UpdateChargingStationReservable
```json
[
  "UpdateChargingStationReservable", 
  {
    "reservable": false
  }
]
```

### UpdateFirmware
```json
[
  "UpdateFirmware", 
  {
    "location": "http://somewhere.com", 
    "retrieveDate": "2014-06-01T09:30:00Z",
    "numRetries": 3,
    "retryInterval": 60
  }
]
```