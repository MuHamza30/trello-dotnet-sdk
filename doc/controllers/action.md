# Action

https://trello.com/docs/api/action/index.html

```csharp
ActionController actionController = client.ActionController;
```

## Class Name

`ActionController`

## Methods

* [Delete Actions by Id Action](../../doc/controllers/action.md#delete-actions-by-id-action)
* [Get Actions by Id Action](../../doc/controllers/action.md#get-actions-by-id-action)
* [Update Actions by Id Action](../../doc/controllers/action.md#update-actions-by-id-action)
* [Get Actions Board by Id Action](../../doc/controllers/action.md#get-actions-board-by-id-action)
* [Get Actions Board by Id Action by Field](../../doc/controllers/action.md#get-actions-board-by-id-action-by-field)
* [Get Actions Card by Id Action](../../doc/controllers/action.md#get-actions-card-by-id-action)
* [Get Actions Card by Id Action by Field](../../doc/controllers/action.md#get-actions-card-by-id-action-by-field)
* [Get Actions Display by Id Action](../../doc/controllers/action.md#get-actions-display-by-id-action)
* [Get Actions Entities by Id Action](../../doc/controllers/action.md#get-actions-entities-by-id-action)
* [Get Actions List by Id Action](../../doc/controllers/action.md#get-actions-list-by-id-action)
* [Get Actions List by Id Action by Field](../../doc/controllers/action.md#get-actions-list-by-id-action-by-field)
* [Get Actions Member by Id Action](../../doc/controllers/action.md#get-actions-member-by-id-action)
* [Get Actions Member by Id Action by Field](../../doc/controllers/action.md#get-actions-member-by-id-action-by-field)
* [Get Actions Member Creator by Id Action](../../doc/controllers/action.md#get-actions-member-creator-by-id-action)
* [Get Actions Member Creator by Id Action by Field](../../doc/controllers/action.md#get-actions-member-creator-by-id-action-by-field)
* [Get Actions Organization by Id Action](../../doc/controllers/action.md#get-actions-organization-by-id-action)
* [Get Actions Organization by Id Action by Field](../../doc/controllers/action.md#get-actions-organization-by-id-action-by-field)
* [Update Actions Text by Id Action](../../doc/controllers/action.md#update-actions-text-by-id-action)
* [Get Actions by Id Action by Field](../../doc/controllers/action.md#get-actions-by-id-action-by-field)


# Delete Actions by Id Action

```csharp
DeleteActionsByIdActionAsync(
    string idAction,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idAction` | `string` | Template, Required | idAction |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idAction = "idAction6";
string key = "key0";
string token = "token6";
try
{
    await actionController.DeleteActionsByIdActionAsync(
        idAction,
        key,
        token
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Server rejection | `ApiException` |


# Get Actions by Id Action

```csharp
GetActionsByIdActionAsync(
    string idAction,
    string key,
    string token,
    string display = null,
    string entities = null,
    string fields = "all",
    string member = null,
    string memberFields = "avatarHash, fullName, initials and username",
    string memberCreator = null,
    string memberCreatorFields = "avatarHash, fullName, initials and username")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idAction` | `string` | Template, Required | idAction |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `display` | `string` | Query, Optional | true or false |
| `entities` | `string` | Query, Optional | true or false |
| `fields` | `string` | Query, Optional | all or a comma-separated list of: data, date, idMemberCreator or type<br><br>**Default**: `"all"` |
| `member` | `string` | Query, Optional | true or false |
| `memberFields` | `string` | Query, Optional | all or a comma-separated list of: avatarHash, bio, bioData, confirmed, fullName, idPremOrgsAdmin, initials, memberType, products, status, url or username<br><br>**Default**: `"avatarHash, fullName, initials and username"` |
| `memberCreator` | `string` | Query, Optional | true or false |
| `memberCreatorFields` | `string` | Query, Optional | all or a comma-separated list of: avatarHash, bio, bioData, confirmed, fullName, idPremOrgsAdmin, initials, memberType, products, status, url or username<br><br>**Default**: `"avatarHash, fullName, initials and username"` |

## Response Type

`Task`

## Example Usage

```csharp
string idAction = "idAction6";
string key = "key0";
string token = "token6";
string fields = "all";
string memberFields = "avatarHash, fullName, initials and username";
string memberCreatorFields = "avatarHash, fullName, initials and username";
try
{
    await actionController.GetActionsByIdActionAsync(
        idAction,
        key,
        token,
        null,
        null,
        fields,
        null,
        memberFields,
        null,
        memberCreatorFields
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Server rejection | `ApiException` |


# Update Actions by Id Action

```csharp
UpdateActionsByIdActionAsync(
    string idAction,
    string key,
    string token,
    Models.Actions body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idAction` | `string` | Template, Required | idAction |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`Actions`](../../doc/models/actions.md) | Body, Required | Attributes of "Actions" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idAction = "idAction6";
string key = "key0";
string token = "token6";
Actions body = new Actions
{
};

try
{
    await actionController.UpdateActionsByIdActionAsync(
        idAction,
        key,
        token,
        body
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Server rejection | `ApiException` |


# Get Actions Board by Id Action

```csharp
GetActionsBoardByIdActionAsync(
    string idAction,
    string key,
    string token,
    string fields = "all")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idAction` | `string` | Template, Required | idAction |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `fields` | `string` | Query, Optional | all or a comma-separated list of: closed, dateLastActivity, dateLastView, desc, descData, idOrganization, invitations, invited, labelNames, memberships, name, pinned, powerUps, prefs, shortLink, shortUrl, starred, subscribed or url<br><br>**Default**: `"all"` |

## Response Type

`Task`

## Example Usage

```csharp
string idAction = "idAction6";
string key = "key0";
string token = "token6";
string fields = "all";
try
{
    await actionController.GetActionsBoardByIdActionAsync(
        idAction,
        key,
        token,
        fields
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Server rejection | `ApiException` |


# Get Actions Board by Id Action by Field

```csharp
GetActionsBoardByIdActionByFieldAsync(
    string idAction,
    string field,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idAction` | `string` | Template, Required | idAction |
| `field` | `string` | Template, Required | field |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idAction = "idAction6";
string field = "field6";
string key = "key0";
string token = "token6";
try
{
    await actionController.GetActionsBoardByIdActionByFieldAsync(
        idAction,
        field,
        key,
        token
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Server rejection | `ApiException` |


# Get Actions Card by Id Action

```csharp
GetActionsCardByIdActionAsync(
    string idAction,
    string key,
    string token,
    string fields = "all")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idAction` | `string` | Template, Required | idAction |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `fields` | `string` | Query, Optional | all or a comma-separated list of: badges, checkItemStates, closed, dateLastActivity, desc, descData, due, email, idAttachmentCover, idBoard, idChecklists, idLabels, idList, idMembers, idMembersVoted, idShort, labels, manualCoverAttachment, name, pos, shortLink, shortUrl, subscribed or url<br><br>**Default**: `"all"` |

## Response Type

`Task`

## Example Usage

```csharp
string idAction = "idAction6";
string key = "key0";
string token = "token6";
string fields = "all";
try
{
    await actionController.GetActionsCardByIdActionAsync(
        idAction,
        key,
        token,
        fields
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Server rejection | `ApiException` |


# Get Actions Card by Id Action by Field

```csharp
GetActionsCardByIdActionByFieldAsync(
    string idAction,
    string field,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idAction` | `string` | Template, Required | idAction |
| `field` | `string` | Template, Required | field |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idAction = "idAction6";
string field = "field6";
string key = "key0";
string token = "token6";
try
{
    await actionController.GetActionsCardByIdActionByFieldAsync(
        idAction,
        field,
        key,
        token
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Server rejection | `ApiException` |


# Get Actions Display by Id Action

```csharp
GetActionsDisplayByIdActionAsync(
    string idAction,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idAction` | `string` | Template, Required | idAction |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idAction = "idAction6";
string key = "key0";
string token = "token6";
try
{
    await actionController.GetActionsDisplayByIdActionAsync(
        idAction,
        key,
        token
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Server rejection | `ApiException` |


# Get Actions Entities by Id Action

```csharp
GetActionsEntitiesByIdActionAsync(
    string idAction,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idAction` | `string` | Template, Required | idAction |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idAction = "idAction6";
string key = "key0";
string token = "token6";
try
{
    await actionController.GetActionsEntitiesByIdActionAsync(
        idAction,
        key,
        token
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Server rejection | `ApiException` |


# Get Actions List by Id Action

```csharp
GetActionsListByIdActionAsync(
    string idAction,
    string key,
    string token,
    string fields = "all")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idAction` | `string` | Template, Required | idAction |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `fields` | `string` | Query, Optional | all or a comma-separated list of: closed, idBoard, name, pos or subscribed<br><br>**Default**: `"all"` |

## Response Type

`Task`

## Example Usage

```csharp
string idAction = "idAction6";
string key = "key0";
string token = "token6";
string fields = "all";
try
{
    await actionController.GetActionsListByIdActionAsync(
        idAction,
        key,
        token,
        fields
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Server rejection | `ApiException` |


# Get Actions List by Id Action by Field

```csharp
GetActionsListByIdActionByFieldAsync(
    string idAction,
    string field,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idAction` | `string` | Template, Required | idAction |
| `field` | `string` | Template, Required | field |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idAction = "idAction6";
string field = "field6";
string key = "key0";
string token = "token6";
try
{
    await actionController.GetActionsListByIdActionByFieldAsync(
        idAction,
        field,
        key,
        token
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Server rejection | `ApiException` |


# Get Actions Member by Id Action

```csharp
GetActionsMemberByIdActionAsync(
    string idAction,
    string key,
    string token,
    string fields = "all")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idAction` | `string` | Template, Required | idAction |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `fields` | `string` | Query, Optional | all or a comma-separated list of: avatarHash, avatarSource, bio, bioData, confirmed, email, fullName, gravatarHash, idBoards, idBoardsPinned, idOrganizations, idPremOrgsAdmin, initials, loginTypes, memberType, oneTimeMessagesDismissed, prefs, premiumFeatures, products, status, status, trophies, uploadedAvatarHash, url or username<br><br>**Default**: `"all"` |

## Response Type

`Task`

## Example Usage

```csharp
string idAction = "idAction6";
string key = "key0";
string token = "token6";
string fields = "all";
try
{
    await actionController.GetActionsMemberByIdActionAsync(
        idAction,
        key,
        token,
        fields
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Server rejection | `ApiException` |


# Get Actions Member by Id Action by Field

```csharp
GetActionsMemberByIdActionByFieldAsync(
    string idAction,
    string field,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idAction` | `string` | Template, Required | idAction |
| `field` | `string` | Template, Required | field |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idAction = "idAction6";
string field = "field6";
string key = "key0";
string token = "token6";
try
{
    await actionController.GetActionsMemberByIdActionByFieldAsync(
        idAction,
        field,
        key,
        token
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Server rejection | `ApiException` |


# Get Actions Member Creator by Id Action

```csharp
GetActionsMemberCreatorByIdActionAsync(
    string idAction,
    string key,
    string token,
    string fields = "all")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idAction` | `string` | Template, Required | idAction |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `fields` | `string` | Query, Optional | all or a comma-separated list of: avatarHash, avatarSource, bio, bioData, confirmed, email, fullName, gravatarHash, idBoards, idBoardsPinned, idOrganizations, idPremOrgsAdmin, initials, loginTypes, memberType, oneTimeMessagesDismissed, prefs, premiumFeatures, products, status, status, trophies, uploadedAvatarHash, url or username<br><br>**Default**: `"all"` |

## Response Type

`Task`

## Example Usage

```csharp
string idAction = "idAction6";
string key = "key0";
string token = "token6";
string fields = "all";
try
{
    await actionController.GetActionsMemberCreatorByIdActionAsync(
        idAction,
        key,
        token,
        fields
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Server rejection | `ApiException` |


# Get Actions Member Creator by Id Action by Field

```csharp
GetActionsMemberCreatorByIdActionByFieldAsync(
    string idAction,
    string field,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idAction` | `string` | Template, Required | idAction |
| `field` | `string` | Template, Required | field |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idAction = "idAction6";
string field = "field6";
string key = "key0";
string token = "token6";
try
{
    await actionController.GetActionsMemberCreatorByIdActionByFieldAsync(
        idAction,
        field,
        key,
        token
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Server rejection | `ApiException` |


# Get Actions Organization by Id Action

```csharp
GetActionsOrganizationByIdActionAsync(
    string idAction,
    string key,
    string token,
    string fields = "all")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idAction` | `string` | Template, Required | idAction |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `fields` | `string` | Query, Optional | all or a comma-separated list of: billableMemberCount, desc, descData, displayName, idBoards, invitations, invited, logoHash, memberships, name, powerUps, prefs, premiumFeatures, products, url or website<br><br>**Default**: `"all"` |

## Response Type

`Task`

## Example Usage

```csharp
string idAction = "idAction6";
string key = "key0";
string token = "token6";
string fields = "all";
try
{
    await actionController.GetActionsOrganizationByIdActionAsync(
        idAction,
        key,
        token,
        fields
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Server rejection | `ApiException` |


# Get Actions Organization by Id Action by Field

```csharp
GetActionsOrganizationByIdActionByFieldAsync(
    string idAction,
    string field,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idAction` | `string` | Template, Required | idAction |
| `field` | `string` | Template, Required | field |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idAction = "idAction6";
string field = "field6";
string key = "key0";
string token = "token6";
try
{
    await actionController.GetActionsOrganizationByIdActionByFieldAsync(
        idAction,
        field,
        key,
        token
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Server rejection | `ApiException` |


# Update Actions Text by Id Action

```csharp
UpdateActionsTextByIdActionAsync(
    string idAction,
    string key,
    string token,
    Models.ActionsText body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idAction` | `string` | Template, Required | idAction |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`ActionsText`](../../doc/models/actions-text.md) | Body, Required | Attributes of "Actions Text" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idAction = "idAction6";
string key = "key0";
string token = "token6";
ActionsText body = new ActionsText
{
};

try
{
    await actionController.UpdateActionsTextByIdActionAsync(
        idAction,
        key,
        token,
        body
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Server rejection | `ApiException` |


# Get Actions by Id Action by Field

:information_source: **Note** This endpoint does not require authentication.

```csharp
GetActionsByIdActionByFieldAsync(
    string idAction,
    string field,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idAction` | `string` | Template, Required | idAction |
| `field` | `string` | Template, Required | field |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idAction = "idAction6";
string field = "field6";
string key = "key0";
string token = "token6";
try
{
    await actionController.GetActionsByIdActionByFieldAsync(
        idAction,
        field,
        key,
        token
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Server rejection | `ApiException` |

