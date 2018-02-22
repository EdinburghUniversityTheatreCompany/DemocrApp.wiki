All these actions must be performed by an authenticated user with the 'meeting.can_create' permission (permission system likely to change in future)

## Meeting details

GET ROOT_URL/'meeting_id'

**response**

```json
{
  "name": "[meeting.name]",
  "token_sets": {
     "[token_set.id]": "[tokens-set.authtoken_set.count()]",
     "[token_set.id]": "[tokens-set.authtoken_set.count()]",
   },
  "votes": {
     "[vote.id]": {
        "name": "[vote.id]",
        "description": "[vote.description]",
        "method": "[vote.method]",
        "state": "[vote.state]",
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

## Create Vote

created votes will start in the ready state

POST to  ROOT_URL/'meeting_id'/new_vote
```json
{
"name": "[new_vote_name]",
"description": "[new_vote_description]",
"method": "[new_vote_method]",
}
```

** response **

```json
{
"type": "success",
"vote_id": "[new_vote.id]",
}
OR
{
"error": "bad method code"
}
```
## Open Vote

Get  ROOT_URL/'meeting_id'/'vote_id'/open_vote

** response **

```json
{
"type": "success",
}
```

## Break Tie

(please consult a designated stalemate associate)

Get ROOT_URL/'meeting_id'/'vote_id'/break_tie

**response**

if vote needs tie breaker
```json
{
"type": "tied_options",
"options": {
  "[tied_option_id]": {
    "name": "[tied_option_name}"
    }
  }
}
```

otherwise

```json
{"type": "designated stalemate associate un needed"}
```

Post ROOT_URL/'meeting_id'/'vote_id'/break_tie

```json
{
"winner_id": "[winner.id]"
}
```

**response**

```json
{'type': 'success'}
or
{'error': 'winner_id was not an option'}
```