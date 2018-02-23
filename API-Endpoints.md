* [POST] `/auth` - Sends a token to the api to confirm that it is valid

* [WS] `/cast` - Endpoint to open a web socket / Django channel.
  
  Exchange as follows:
  1. **[Client]** Opens connection
  2. **[API]** Acknowledges, posts service name, version
  3. **[C]** Sends token and requests authentication
  4. **[A]** Returns successful, registers client, returns if proxies attached, begins polling every 30 seconds to check client is alive.
  5. **[Manager]** Requests vote is open through management UI
  6. **[A]** Sends cast to **[C]** containing 'ballot cards' each with individual card tokens, timeout, ballot data (name, description, method, options)
  7. **EITHER: [A]** sends cast marking poll as closed **OR [C]** sends completed 'ballot card' data with tokens. **[A]** acknowledges.
  8. **EITHER:** return to 7 **OR [A]** sends cast to mark session as closed, and terminates web socket.


## Client auth request format: `POST /checktoken`

**Request**

data: Printed token

**Response**

```json
{
  "success": true,
  "session-token": "[client session uuid token]",
  "num-clients": "[number of clients registered with same printed token]",
  "active-clients?": "[if any other clients are currently using this token]"
}
```

Following this the client will open a web socket connection, announcing its client
ID as follows:

## Websocket initialisation: `WEBSOCKET`

```json
{
  "type": "auth_request",
  "session-token": "[token]"
}
```

If the client token and printed token match, the API should acknowledge the client:

```json
{
  "type": "auth_response",
  "result": "success",
  "session-token": "[token]",
  "voters": {
    "[token]": {
      "type": "[primary/proxy]"
    },
    "[voter]": {
      "type": "[primary/proxy]"
    }
  },
  "meeting-name": "[eg. AGM 2018]",
  "booted": false,
}
```

or

```json
{
  "type": "auth_response",
  "result": "failure",
  "reason": "[reason]"
}
```

## Ballot format: `WEBSOCKET`

**Pushed from API**

```json
{
  "type": "ballot",
  "ballot_id": "[id]",
  "title": "[ballot title]",
  "desc": "[ballot description]",
  "method": "[ballot method]",
  "options": {
    "[option1_pk]": "[option1_name]",
    "[option2_pk]": "[option2_name]"
  },
  "proxies?": true,
  "timeout": "[timeout]"
}
```

**Returned from client**

```json
{
  "type": "ballot_form",
  "ballot_id": "[id]",
  "session-token": "[token]",
  "votes": {
    "[voter-token]": {
      "[option1_pk]": "[preference_number]"
      //Just don't send stuff with no preference marks (or in a yes no abs case only send selected)
    }
  },
  "timestamp": "[timestamp]"
}
```

**API response**

```json
{
  "type": "ballot_receipt",
  "ballot_id": "[id]",
  "voter-token": ["[token]", "[token]"]
}
```

**__OR__**

**Pushed from API**

```json
{
  "type": "ballot_closed",
  "ballot_id": "[id]",
  "reason": "[optional reason string]"
}
```

## Other `WEBSOCKET` things

**Forced terminate**

```json
{
  "type": "terminate_session",
  "reason": "[reason]"
}
```

In case of:
  - Server shutdown, unrecoverable error
  - Connection with same printed token from another client
  - Token invalidated by manager

**Alive Polling**

Pushed from API

```json
{
  "type": "ping",
  "session-token": "[expected session token]"
}
```

Response from client

```json
{
  "type": "pong",
  "session-match": true
}
```