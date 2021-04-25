The intent of this page is to provide pertinent information regarding the use of the Davra PaaS environment.

#### Metrics
| Metric Key | Friendly Name |
|:--:|:--:|
| metric.tank.1.output.pressure | Nitrogen Output Pressure |
| metric.station.1.flow.total | Total Flow|
| metric.ambient.temperature | Internal Temperature |
| event.contact	| Door state (0 = closed, 1 = open) |

#### Requests

The outline of the request to upload data is as follows:
```
[HTTP Request Method] [URL]
{
    Request Headers
}
{
    Request Body
}
```

The example request below will upload 1 data point for all metrics at the current time for the Kegerator device: 
```
POST https://preddiodev.davra.com/microservices/services/device/iotdata
{
    "Authorizaton": <token-obscured-for-security>
    "Content-Type": "application/json"
}
[
    {
        "name": "metric.station.1.flow.total",
        "msg_type": "datum",
        "value": 0
    },
    {
        "name": "metric.tank.1.output.pressure",
        "msg_type": "datum",
        "value": 0
    },
    {
        "name": "metric.ambient.temperature",
        "msg_type": "datum",
        "value": 0
    },
    {
        "name": "event.contact",
        "msg_type": "event",
        "value": 0
    }
]
```

It is possible any number of metrics in the request body. It is also possible to include a Unix timestamp in milliseconds if the datapoint occurred at an earlier time by adding a timestamp property to the payload. An example of this payload is below:
```
[{
    "name": "metric.ambient.temperature",
    "msg_type": "datum",
    "timestamp": 1603979401000
    "value": 15
}]
```