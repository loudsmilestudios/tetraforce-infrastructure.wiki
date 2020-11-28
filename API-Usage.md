# TetraForce Rest API

Production Endpoint: `api.tetraforce.io`

## POST /create_server

### Parameters

#### server

The lobby name to give any newly created server.

### Example Response

```json
{
    "message": "LOBBY_NAME",
    "success": true
}
```

## GET /get_servers

### Parameters

#### server

The lobby name of the server to get lobby information from.

### Example Response

```yaml
{
    "message": "Success",
    "success": true,
    "data": [
        {
            "name": "LOBBY_NAME",
            "ip": "LOBBY_IP",
            "port": LOBBY_PORT
        }
    ]
}
```

## POST /stop_server

### Parameters

#### server \*\*Required\*\*

The lobby name of the server to stop.

### Example Response

```yaml
{
    "message": "Tasks have successfully stopped!",
    "success": true
}
```