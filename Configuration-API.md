# Versioning

API versioning is done using vendor media MIME types. These are used in the `Accept` and `Content-Type` HTTP headers.

The Operator API version 1 MIME type is `application/vnd.io.motown.charging-station-configuration-api-v1+json`.

# Resources

## ChargingStationType

| URL | HTTP method | Description | Links |
| ---- | ------------- | ----- | ---- |
| /config/chargingstationtypes | GET | List all charging station types with attached objects | [Sample](Configuration-API#list-all-charging-station-types) |
| /config/chargingstationtypes | POST | Create charging station type | [Sample](Configuration-API#create-charging-station-type) |
| /config/chargingstationtypes/{id} | GET | Get charging station type, with attached objects, by id | [Sample](Configuration-API#get-charging-station-type-by-id) |
| /config/chargingstationtypes/{id} | PUT | Update charging station type by id | [Sample](Configuration-API#update-charging-station-type-by-id) |
| /config/chargingstationtypes/{id} | DELETE | Delete charging station type by id | [Sample](Configuration-API#delete-charging-station-type-by-id) |

## Connector

| URL | HTTP method | Description | Links |
| ---- | ------------- | ----- | ---- |
| /config/connectors/{id} | GET | Get connector by id | [Sample](Configuration-API#get-connector-by-id) |
| /config/connectors/{id} | PUT | Update connector by id | [Sample](Configuration-API#update-connector-by-id) |
| /config/connectors/{id} | DELETE | Delete connector by id | [Sample](Configuration-API#delete-connector-by-id) |

## Evse

| URL | HTTP method | Description | Links |
| ---- | ------------- | ----- | ---- |
| /config/evses/{id} | GET | Get Evse by id | [Sample](Configuration-API#get-evse-by-id) |
| /config/evses/{id} | PUT | Update Evse by id | [Sample](Configuration-API#update-evse-by-id) |
| /config/evses/{id} | DELETE | Delete Evse by id | [Sample](Configuration-API#delete-evse-by-id) |

## Manufacturer

| URL | HTTP method | Description | Links |
| ---- | ------------- | ----- | ---- |
| /config/manufacturers | GET | List all manufacturers | [Sample](Configuration-API#list-all-manufacturers) |
| /config/manufacturers | POST | Create manufacturer | [Sample](Configuration-API#create-manufacturer) |
| /config/manufacturers/{id} | GET | Get manufacturer by id | [Sample](Configuration-API#get-manufacturer-by-id) |
| /config/manufacturers/{id} | PUT | Update manufacturer by id | [Sample](Configuration-API#update-manufacturer-by-id) |
| /config/manufacturers/{id} | DELETE | Delete manufacturer id | [Sample](Configuration-API#delete-manufacturer-by-id) |

## Examples

### List all charging station types

```json
[
   {
      "id":1,
      "manufacturer":{
         "id":1,
         "code":"MOTOWN"
      },
      "code":"MODEL1",
      "evses":[
         {
            "id":1,
            "identifier":1,
            "connectors":[
               {
                  "id":2,
                  "maxAmp":16,
                  "phase":3,
                  "voltage":480,
                  "chargingProtocol":"MODE3",
                  "current":"AC",
                  "connectorType":"S_TYPE_2"
               },
               {
                  "id":1,
                  "maxAmp":16,
                  "phase":3,
                  "voltage":480,
                  "chargingProtocol":"MODE3",
                  "current":"AC",
                  "connectorType":"C_TYPE_2"
               }
            ]
         },
         {
            "id":2,
            "identifier":2,
            "connectors":[
               {
                  "id":4,
                  "maxAmp":16,
                  "phase":3,
                  "voltage":240,
                  "chargingProtocol":"MODE3",
                  "current":"AC",
                  "connectorType":"C_G105"
               }
            ]
         }
      ]
   },
   {
      "id":2,
      "manufacturer":{
         "id":2,
         "code":"ACME"
      },
      "code":"CORP1",
      "evses":[
         {
            "id":4,
            "identifier":2,
            "connectors":[
               {
                  "id":11,
                  "maxAmp":16,
                  "phase":3,
                  "voltage":240,
                  "chargingProtocol":"MODE3",
                  "current":"AC",
                  "connectorType":"TESLA"
               },
               {
                  "id":12,
                  "maxAmp":16,
                  "phase":3,
                  "voltage":240,
                  "chargingProtocol":"MODE3",
                  "current":"AC",
                  "connectorType":"CEE_7_7"
               },
               {
                  "id":10,
                  "maxAmp":16,
                  "phase":3,
                  "voltage":240,
                  "chargingProtocol":"MODE3",
                  "current":"AC",
                  "connectorType":"C_G105"
               }
            ]
         }
      ]
   }
]
```

### Get charging station type by id


### Create charging station type


### Update charging station type by id


### Delete charging station type by id


### Get connector by id


### Update connector by id


### Delete connector by id


### Get evse by id


### Update evse by id


### Delete evse by id


### List all manufacturers


### Get manufacturer by id


### Create manufacturer


### Update manufacturer by id


### Delete manufacturer by id
