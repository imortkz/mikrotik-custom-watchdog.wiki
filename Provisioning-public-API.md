# General Information

All endpoints support HTTPS requests, and produce a response in the JSON format. All endpoints supports CORS and may be used in web browser if needed.
The use of HTTPS is required. If a request is submitted using unencrypted HTTP, no answer will be received.

Some endpoints allows both GET and POST methods, it will be documented in specific section

Each endpoint has a test version, and a production version. Test versions of clients
must use test endpoint URLs, only, and production clients must use production endpoint URLs, only.

## Response Envelope

All JSON responses have the structure:
```
{
    "meta": {
        "status": *number*,
        "message": *string*,
        "id": None,
        "version": 0
    },
    "response": *varies*
}
```

## Field description:
* `meta.status`: on success the value will be under 400 . Failures due to invalid input will have a value in the range 400 - 499 (inclusive). Failures due to an internal error (server-side error) will have a value of 500 or greater.
* `meta.message`: contains a text description of the status.
* `meta.id`: is currently unused, and contains the value None.
* `meta.version`: is currently unused, and contains the value 0 .
* `response`: the value of this field varies depending on the request, and will be described for each endpoint.

## Authorization

Requires AWS API Gateway API key provided in `x-api-key` header.

If no valid API key provided, AWS API Gateway will return a response with 403 (Forbidden) status:

```
{
    "message": "Forbidden"
}
```

# Supported Endpoints

[Get available routers list and change router provisioning mode](Provisioning-public-API#get-available-routers-list-and-change-router-provisioning-mode)

[Get router provisioning events](Provisioning-public-API#get-router-provisioning-events)

## Get available routers list and change router provisioning mode

| Name   | Value |
| ------------- | ------------- |
| Development Endpoint    | https://as9hotgrwl.execute-api.us-east-1.amazonaws.com/test/provisioning/router  |
| Supported HTTP methods  | GET, POST  |

Allows a client application to retrieve the list of available routers which supports managed provisioning mode.
This endpoint supports GET method requests.

### `GET` Parameters: none

### Output:

This endpoint returns a JSON object with the following structure:

```
{
    "meta": {
        "status": 200,
        "message": "",
        "id": None,
        "version": 0
    },
    "response": [
        {
            "serial": "CHR",
            "lastSeen": 1580212802,
            "publicIp": "?",
            "name": "wMeshChild - SEBCO Lab 1 - LabDemo",
            "parent": "7DE60713F8A6"
        },
        {
            "serial": "7DE60713F8A6",
            "lastSeen": 1580212428,
            "publicIp": "185.246.162.173",
            "name": "MeshParent - SEBCO Lab 1 - LabDemo",
            "kiosk": "08:00:27:F2:FA:42"
        }
    ]
}
```

On success, the value of the response field will be an array containing zero or more router objects. Each
wlan object has the fields:

* `serial` - string - a router unique serial number, which used as a key for almost all actions with the router.
* `lastseen` - integer - UTC timestamp of router last update event received. Each router send update request to the cloud once in a hour.
* `publicIP` - string - public IP of the router, may be unrecognized then it's value will be '?'.
* `name` - string - router identity, which has following template: <role> - <siteName> - <location>. Example: `wMeshChild - 25 Sutton Place South - Common Room`. Roles should belongs to the limited list: MeshParent, MeshChild, wMeshChild, MeshMaster, MeshSlave.
* `kiosk` - string - router kiosk MAC address in format "XX:XX:XX:XX:XX:XX". Only appears if router role if MeshParent.
* `parent` - string - parent router serial number. Only appears if it's a child router.

### `POST` Parameters:

`POST` request will move router in/out of the provisioning mode, when router configures a default SSID and reconfigure each wireless client connected to it.

**Note:** this method is mocked and will not send any command to the router yet.

Should be sent as JSON body payload.
* `sn` - string - router unique serial number
* `mode` - string - <enable|disable>

### Output:

This endpoint returns a JSON object with the following structure, if `mode` is `enable`:

```
{
    "meta": {
        "status": 200,
        "message": "provisioning enabled",
        "id": None,
        "version": 0
    },
    "response": {}
}
```

## Get router provisioning events

| Name   | Value |
| ------------- | ------------- |
| Development Endpoint    | https://as9hotgrwl.execute-api.us-east-1.amazonaws.com/test/provisioning/router/status  |
| Supported HTTP methods  | GET |

This endpoint supports GET method requests.
Allows a client application to retrieve the events of the router when provisioning is on the go.

**Note:** not implemented yet, will return a static example response at this moment.

### `GET` Parameters: 

Required:
* `sn` - string - router unique serial number

Optional:
* `length` - integer - total number of events to load, default value is 10

### Output:

This endpoint returns a JSON object with the following structure:

```
{
    "meta": {
        "status": 200,
        "message": "",
        "id": None,
        "version": 0
    },
    "response": [
        {
            "serial": "CHR",
            "ts": 1580212802,
            "event": "enabled",
            "details": {
                "desc": "received enable provisioning request"
            }            
        },
        {
            "serial": "CHR",
            "ts": 1580212804,
            "event": "ready",
            "details": {
                "desc": "default SSID configured"
            }            
        },
        {
            "serial": "CHR",
            "ts": 1580212847,
            "event": "connected",
            "details": {
                "mac": "XX:XX:XX:XX:XX:XX",
                "signal": "-67",
                "desc": "Client connected"
            }            
        },
        {
            "serial": "CHR",
            "ts": 1580212814,
            "event": "patched",
            "details": {
                "mac": "XX:XX:XX:XX:XX:XX",
                "desc": "result: success"
            }            
        },
        {
            "serial": "CHR",
            "ts": 1580212814,
            "event": "success",
            "details": {
                "mac": "XX:XX:XX:XX:XX:XX",
                "signal": "-67",
                "desc": "connected to the <productive_ssid>"
            }            
        },
    ]
}
```

**Note:** Response details may change in future.

On success, the value of the response field will be an array containing zero or more router objects. Each
wlan object has the fields:

* `serial` - string - a router unique serial number, which used as a key for almost all actions with the router.
* `ts` - integer - UTC timestamp of the event.
* `event` - string - event name <enable|disable|connected|patched|success|failure>.
* `details` - object - specific details about event.