
# Cards Checklists

## Structure

`CardsChecklists`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IdChecklistSource` | `string` | Optional | The id of the source checklist to copy into a new checklist. |
| `Name` | `string` | Optional | a string with a length from 0 to 16384 |
| `MValue` | `string` | Optional | The id of the checklist to add to the card, or null to create a new one. |

## Example (as JSON)

```json
{
  "idChecklistSource": "idChecklistSource4",
  "name": "name6",
  "value": "value8"
}
```

