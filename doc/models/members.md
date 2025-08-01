
# Members

## Structure

`Members`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AvatarSource` | `string` | Optional | One of: gravatar, none or upload |
| `Bio` | `string` | Optional | a string with a length from 0 to 16384 |
| `FullName` | `string` | Optional | A string with a length of at least 1.  Cannot begin or end with a space. |
| `Initials` | `string` | Optional | A string with a length from 1 to 4.  Cannot begin or end with a space |
| `PrefsColorBlind` | `string` | Optional | true or false |
| `PrefsLocale` | `string` | Optional | a string with a length from 0 to 255 |
| `PrefsMinutesBetweenSummaries` | `string` | Optional | -1 (disabled), 1 or 60 |
| `Username` | `string` | Optional | A string with a length of at least 3.  Only lowercase letters, underscores, and numbers are allowed.  Must be unique. |

## Example (as JSON)

```json
{
  "avatarSource": "avatarSource4",
  "bio": "bio4",
  "fullName": "fullName8",
  "initials": "initials2",
  "prefs/colorBlind": "prefs/colorBlind8"
}
```

