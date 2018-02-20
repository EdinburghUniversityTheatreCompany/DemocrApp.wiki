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
  "type": "auth_request",
  "token": "[printed token]",
  "ui-ver": "[version string]" // maybe not necessary
}
```

**Response**

```json
{
  "type": "auth_response",
  "result": "success",
  "client-token": "[token]",
  "voters": {
    "[token]": {
      "type": "[primary/proxy]"
    },
    "[voter]": {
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
  "client-token": "[token]",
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