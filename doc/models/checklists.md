
# Checklists

## Structure

`Checklists`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IdBoard` | `string` | Optional | id of the board that the checklist should be added to |
| `IdCard` | `string` | Optional | id of the card that the checklist should be added to |
| `IdChecklistSource` | `string` | Optional | The id of the source checklist to copy into a new checklist. |
| `Name` | `string` | Optional | a string with a length from 0 to 16384 |
| `Pos` | `string` | Optional | A position. top , bottom , or a positive number. |

## Example (as JSON)

```json
{
  "idBoard": "idBoard8",
  "idCard": "idCard0",
  "idChecklistSource": "idChecklistSource6",
  "name": "name4",
  "pos": "pos4"
}
```

