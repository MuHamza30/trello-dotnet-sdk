
# Tokens Webhooks

## Structure

`TokensWebhooks`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CallbackURL` | `string` | Optional | A valid URL that is reachable with a HEAD request |
| `Description` | `string` | Optional | a string with a length from 0 to 16384 |
| `IdModel` | `string` | Optional | id of the model to be monitored |

## Example (as JSON)

```json
{
  "callbackURL": "callbackURL4",
  "description": "description2",
  "idModel": "idModel2"
}
```

