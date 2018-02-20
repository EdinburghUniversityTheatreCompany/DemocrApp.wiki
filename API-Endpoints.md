* [POST] `/checktoken` - Sends a token to the api to confirm that it is valid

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


## Client auth request format:

**Request**

```json
{
  "auth_request": true,
  "token": "[printed token]",
  "ui-ver": "[version string]" // maybe not necessary
}
```

**Response**

```json
{
  "auth_response": true,
  "result": "success",
  "client-token": "[token]",
  "voters": {
    "voter": {
      "token": "[token]",
      "type": "[primary/proxy]"
    },
    "voter": {
      "token": "[token]",
      "type": "[primary/proxy]"
    }
  },
  "meeting-name": "[eg. AGM 2018]",
  "session-timeout": "[timeout]",
  "client-no": "[number of clients registered with this printed token]"
}
```

## Ballot format:

**Pushed from API**

```json
{
  "ballot": true,
  "ballot_id": "[id]",
  "title": "[ballot title]",
  "desc": "[ballot description]",
  "method": "[ballot method]",
  "options": ["yes", "no", "abstain"],
  "proxies?": true,
  "timeout": "[timeout]"
}
```

**Returned from client**

```json
{
  "ballot_form": true,
  "ballot_id": "[id]",
  "client-token": "[token]",
  "votes": {
    "vote": {
      "voter-token": "[token]",
      "data": "[data structure specific to vote type]"
    }
  },
  "timestamp": "[timestamp]"
}
```

**API response**

```json
{
  "ballot_receipt": true,
  "ballot_id": "[id]",
  "voter-token": ["[token]", "[token]"]
}
```

**__OR__**

**Pushed from API**

```json
{
  "ballot_closed": true,
  "ballot_id": "[id]",
  "reason": "[optional reason string]"
}
```

## Ballot data structures

**Yes/no/abs**

```json
"data": {
  "method": "yesnoabs",
  "option": "[yes/no/abs]"
}
```

**STV**

```json
"data": {
  "method": "stv",
  "options": {
    "item1": 1,
    "item2": 2,
    "item3": 3,
    "unselecteditem": 0
  }
}
```