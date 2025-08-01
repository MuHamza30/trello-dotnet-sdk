
# Cards

## Structure

`Cards`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Closed` | `string` | Optional | true or false |
| `Desc` | `string` | Optional | a string with a length from 0 to 16384 |
| `Due` | `string` | Optional | A date, or null |
| `FileSource` | `string` | Optional | A file |
| `IdAttachmentCover` | `string` | Optional | Id of the image attachment of this card to use as its cover, or null for no cover |
| `IdBoard` | `string` | Optional | id of the board the card should be moved to |
| `IdCardSource` | `string` | Optional | The id of the card to copy into a new card. |
| `IdLabels` | `string` | Optional | A comma-separated list of objectIds, 24-character hex strings |
| `IdList` | `string` | Optional | id of the list that the card should be added to |
| `IdMembers` | `string` | Optional | A comma-separated list of objectIds, 24-character hex strings |
| `KeepFromSource` | `string` | Optional | Properties of the card to copy over from the source. |
| `Labels` | `string` | Optional | all or a comma-separated list of: blue, green, orange, purple, red or yellow |
| `Name` | `string` | Optional | The name of the new card.  It isn&#39;t required if the name is being copied from provided by a URL, file or card that is being copied. |
| `Pos` | `string` | Optional | A position. top , bottom , or a positive number. |
| `Subscribed` | `string` | Optional | true or false |
| `UrlSource` | `string` | Optional | A URL starting with http:// or https:// or null |

## Example (as JSON)

```json
{
  "closed": "closed4",
  "desc": "desc0",
  "due": "due6",
  "fileSource": "fileSource8",
  "idAttachmentCover": "idAttachmentCover0"
}
```

