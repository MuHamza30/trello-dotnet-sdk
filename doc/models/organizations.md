
# Organizations

## Structure

`Organizations`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Desc` | `string` | Optional | a string with a length from 0 to 16384 |
| `DisplayName` | `string` | Optional | A string with a length of at least 1.  Cannot begin or end with a space. |
| `Name` | `string` | Optional | a string with a length from 0 to 16384 |
| `PrefsAssociatedDomain` | `string` | Optional | The google apps domain to link this org to. |
| `PrefsBoardVisibilityRestrictOrg` | `string` | Optional | One of: admin, none or org |
| `PrefsBoardVisibilityRestrictPrivate` | `string` | Optional | One of: admin, none or org |
| `PrefsBoardVisibilityRestrictPublic` | `string` | Optional | One of: admin, none or org |
| `PrefsExternalMembersDisabled` | `string` | Optional | true or false |
| `PrefsGoogleAppsVersion` | `string` | Optional | a number from 1 to 2 |
| `PrefsOrgInviteRestrict` | `string` | Optional | An email address with optional expansion tokens |
| `PrefsPermissionLevel` | `string` | Optional | One of: private or public |
| `Website` | `string` | Optional | A URL starting with http:// or https:// or null |

## Example (as JSON)

```json
{
  "desc": "desc2",
  "displayName": "displayName8",
  "name": "name0",
  "prefs/associatedDomain": "prefs/associatedDomain4",
  "prefs/boardVisibilityRestrict/org": "prefs/boardVisibilityRestrict/org0"
}
```

