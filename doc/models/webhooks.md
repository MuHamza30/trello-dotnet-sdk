
# Webhooks

## Structure

`Webhooks`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Active` | `string` | Optional | true or false |
| `CallbackURL` | `string` | Optional | A valid URL that is reachable with a HEAD request |
| `Description` | `string` | Optional | a string with a length from 0 to 16384 |
| `IdModel` | `string` | Optional | id of the model that should be hooked |

## Example (as JSON)

```json
{
  "active": "active6",
  "callbackURL": "callbackURL8",
  "description": "description4",
  "idModel": "idModel6"
}
```

