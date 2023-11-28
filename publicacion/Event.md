The set of message attributes is described in the message

```json
{
	"idcompany":"v16.example.com",
	"token": "asdfasdfasdfasdf",
	"actionid": "1",
	"detection_time": "2020-02-24T07:17:27Z",
	"lon": -3.5 ,
	"lat": 40.5,
	"device_event_type": 1,
	"device_event_type_value": 1,
	"information_quality": 1,
	"heading": 100,
	"station_type": 1,
	"speed": 0,
	"use": 1
}
```
Atribute| Desc
|--|--|
idcompany | Common Name from client certificate
actionid | Unique identifier of the event anonymizing the source device, from activation to deactivation
token | Token generated for client platform during authentication
detection_time|  Timestamp of the instant in which the event occurs, in format ISO  8601 YYYY-MM-DDTHH:MM:SSZ
lon | Geographic longitude of the event in WGS84 coordinates
Lat | Geographic latitude of the event in WGS84 coordinates
device_event_type |Event type 1 – Vehicle stopped
device_event_type_value | Event type value. 1 – activation; 2 – activated; 3 - deactivation
information_quality|  HDOP value
heading|  Vehicle orientation in degrees from North to East
speed|  Speed, in our case 0, since the vehicle must be at rest
use|  Use corresponding to the mode of transport

## Get "idempresa"

- Method: GET

- URL: {baseUrl}/v1/**idcompany**

- Body:

```json
{
    "info_code": 0,
    "info_desc": "",
    "data": [
        {
            "idEmpresa": 38
        }
    ]
}
```

#### Requisitos

- In order to maintain the quality of the messages, the following requirements shall apply to the content of the messages

- The order, quantity and frequency of the messages are set out below:
  1. **Activation** type events, a single message
  1. **Activated** type events, as many messages as the activity of the beacon lasts, with a frequency of 100 seconds between messages
  1. **Deactivation** type events, a single message.

- La posición proporcionada por el GPS no debe tener un error mayor a 5 metros

- Se requiere una antigüedad máxima de 30 segundos con respecto a la hora UTC
* 