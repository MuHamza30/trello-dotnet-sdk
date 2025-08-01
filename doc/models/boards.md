
# Boards

## Structure

`Boards`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Closed` | `string` | Optional | true or false |
| `Desc` | `string` | Optional | a string with a length from 0 to 16384 |
| `IdBoardSource` | `string` | Optional | The id of the board to copy into the new board |
| `IdOrganization` | `string` | Optional | The id or name of the organization to add the board to. |
| `KeepFromSource` | `string` | Optional | Components of the source board to copy. |
| `LabelNamesBlue` | `string` | Optional | a string with a length from 0 to 16384 |
| `LabelNamesGreen` | `string` | Optional | a string with a length from 0 to 16384 |
| `LabelNamesOrange` | `string` | Optional | a string with a length from 0 to 16384 |
| `LabelNamesPurple` | `string` | Optional | a string with a length from 0 to 16384 |
| `LabelNamesRed` | `string` | Optional | a string with a length from 0 to 16384 |
| `LabelNamesYellow` | `string` | Optional | a string with a length from 0 to 16384 |
| `Name` | `string` | Optional | a string with a length from 1 to 16384 |
| `PowerUps` | `string` | Optional | all or a comma-separated list of: calendar, cardAging, recap or voting |
| `PrefsBackground` | `string` | Optional | A standard background name, or the id of a custom background |
| `PrefsCalendarFeedEnabled` | `string` | Optional | true or false |
| `PrefsCardAging` | `string` | Optional | One of: pirate or regular |
| `PrefsCardCovers` | `string` | Optional | true or false |
| `PrefsComments` | `string` | Optional | One of: disabled, members, observers, org or public |
| `PrefsInvitations` | `string` | Optional | One of: admins or members |
| `PrefsPermissionLevel` | `string` | Optional | One of: org, private or public |
| `PrefsSelfJoin` | `string` | Optional | true or false |
| `PrefsVoting` | `string` | Optional | One of: disabled, members, observers, org or public |
| `Subscribed` | `string` | Optional | true or false |

## Example (as JSON)

```json
{
  "closed": "closed2",
  "desc": "desc2",
  "idBoardSource": "idBoardSource2",
  "idOrganization": "idOrganization8",
  "keepFromSource": "keepFromSource6"
}
```

