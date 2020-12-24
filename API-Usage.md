# TetraForce Rest API

Production Endpoint: `api.tetraforce.io`

---

## Server API

### POST /create_server

#### Parameters

##### server

The lobby name to give any newly created server.

#### Example Response

```yaml
{
    "message": "LOBBY_NAME",
    "success": true
}
```

### GET /get_servers

#### Parameters

##### server

The lobby name of the server to get lobby information from.

#### Example Response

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

### POST /stop_server

#### Parameters

##### server \*\*Required\*\*

The lobby name of the server to stop.

#### Example Response

```yaml
{
    "message": "Tasks have successfully stopped!",
    "success": true
}
```

---

## Auth API

### GET /auth/profile

#### Headers

##### Authorization \*\*Required\*\*

JWT Token used to authenticate and identify user.

#### Example Response

```yaml
{
    "name": "USERNAME",
    "attributes": {
        "sub": "USER-UNIQUE-ID",
        "email_verified": "true",
        "email": "EXAMPLE@EXAMPLE"
    }
}
```

### POST /auth/login

#### Parameters

##### username \*\*Required\*\*

User's chosen username during registration.

##### password \*\*Required\*\*

User's chosen password during registration.

#### Example Response

```yaml
{
    "message": {
        "AuthenticationResult": {
            "AccessToken": "",
            "ExpiresIn": 3600,
            "TokenType": "Bearer",
            "RefreshToken": "",
            "IdToken": ""
        }
    },
    "success": true
}
```

### POST /auth/register

#### Parameters

##### username \*\*Required\*\*

Username to associate with newly created account.

##### password \*\*Required\*\*

Password to associate with newly created account.

##### email \*\*Required\*\*

Email to associate with newly created account. This email will need to be confirmed.

### POST /auth/reset

#### Parameters
