All these actions must be performed by an authenticated user with the 'meeting.can_create' permission (permission system likely to change in future)

## Meeting details

GET ROOT_URL/'meeting_id'

**response**

```json
{
  "name": "[meeting.name]"
  "token_sets": {
     "[token_set.id]": "[tokens-set.authtoken_set.count()]"
     "[token_set.id]": "[tokens-set.authtoken_set.count()]"
   },
  "votes": {
     "[vote.id]": {
        "name": "[vote.id]"
        "description": "[vote.description]"
        "method": "[vote.method]"
        "state": "[vote.state]"
      },
   },
}
```
### method codes

YES_NO_ABS = "YNA"

STV = "STV"

### state codes

READY = 'RE'

LIVE = 'LI'

COUNTING = "CO"

NEEDS_TIE_BREAKER = "TI"

CLOSED = "CL"