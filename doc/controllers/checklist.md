# Checklist

https://trello.com/docs/api/checklist/index.html

```csharp
ChecklistController checklistController = client.ChecklistController;
```

## Class Name

`ChecklistController`

## Methods

* [Add Checklists](../../doc/controllers/checklist.md#add-checklists)
* [Delete Checklists by Id Checklist](../../doc/controllers/checklist.md#delete-checklists-by-id-checklist)
* [Get Checklists by Id Checklist](../../doc/controllers/checklist.md#get-checklists-by-id-checklist)
* [Update Checklists by Id Checklist](../../doc/controllers/checklist.md#update-checklists-by-id-checklist)
* [Get Checklists Board by Id Checklist](../../doc/controllers/checklist.md#get-checklists-board-by-id-checklist)
* [Get Checklists Board by Id Checklist by Field](../../doc/controllers/checklist.md#get-checklists-board-by-id-checklist-by-field)
* [Get Checklists Cards by Id Checklist](../../doc/controllers/checklist.md#get-checklists-cards-by-id-checklist)
* [Get Checklists Cards by Id Checklist by Filter](../../doc/controllers/checklist.md#get-checklists-cards-by-id-checklist-by-filter)
* [Get Checklists Check Items by Id Checklist](../../doc/controllers/checklist.md#get-checklists-check-items-by-id-checklist)
* [Add Checklists Check Items by Id Checklist](../../doc/controllers/checklist.md#add-checklists-check-items-by-id-checklist)
* [Delete Checklists Check Items by Id Checklist by Id Check Item](../../doc/controllers/checklist.md#delete-checklists-check-items-by-id-checklist-by-id-check-item)
* [Get Checklists Check Items by Id Checklist by Id Check Item](../../doc/controllers/checklist.md#get-checklists-check-items-by-id-checklist-by-id-check-item)
* [Update Checklists Id Card by Id Checklist](../../doc/controllers/checklist.md#update-checklists-id-card-by-id-checklist)
* [Update Checklists Name by Id Checklist](../../doc/controllers/checklist.md#update-checklists-name-by-id-checklist)
* [Update Checklists Pos by Id Checklist](../../doc/controllers/checklist.md#update-checklists-pos-by-id-checklist)
* [Get Checklists by Id Checklist by Field](../../doc/controllers/checklist.md#get-checklists-by-id-checklist-by-field)


# Add Checklists

```csharp
AddChecklistsAsync(
    string key,
    string token,
    Models.Checklists body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`Checklists`](../../doc/models/checklists.md) | Body, Required | Attributes of "Checklists" to be added. |

## Response Type

`Task`

## Example Usage

```csharp
string key = "key0";
string token = "token6";
Checklists body = new Checklists
{
};

try
{
    await checklistController.AddChecklistsAsync(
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


# Delete Checklists by Id Checklist

```csharp
DeleteChecklistsByIdChecklistAsync(
    string idChecklist,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idChecklist` | `string` | Template, Required | idChecklist |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idChecklist = "idChecklist6";
string key = "key0";
string token = "token6";
try
{
    await checklistController.DeleteChecklistsByIdChecklistAsync(
        idChecklist,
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


# Get Checklists by Id Checklist

```csharp
GetChecklistsByIdChecklistAsync(
    string idChecklist,
    string key,
    string token,
    string cards = "none",
    string cardFields = "all",
    string checkItems = "all",
    string checkItemFields = "name, nameData, pos and state",
    string fields = "all")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idChecklist` | `string` | Template, Required | idChecklist |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `cards` | `string` | Query, Optional | One of: all, closed, none, open or visible<br><br>**Default**: `"none"` |
| `cardFields` | `string` | Query, Optional | all or a comma-separated list of: badges, checkItemStates, closed, dateLastActivity, desc, descData, due, email, idAttachmentCover, idBoard, idChecklists, idLabels, idList, idMembers, idMembersVoted, idShort, labels, manualCoverAttachment, name, pos, shortLink, shortUrl, subscribed or url<br><br>**Default**: `"all"` |
| `checkItems` | `string` | Query, Optional | One of: all or none<br><br>**Default**: `"all"` |
| `checkItemFields` | `string` | Query, Optional | all or a comma-separated list of: name, nameData, pos, state or type<br><br>**Default**: `"name, nameData, pos and state"` |
| `fields` | `string` | Query, Optional | all or a comma-separated list of: idBoard, idCard, name or pos<br><br>**Default**: `"all"` |

## Response Type

`Task`

## Example Usage

```csharp
string idChecklist = "idChecklist6";
string key = "key0";
string token = "token6";
string cards = "none";
string cardFields = "all";
string checkItems = "all";
string checkItemFields = "name, nameData, pos and state";
string fields = "all";
try
{
    await checklistController.GetChecklistsByIdChecklistAsync(
        idChecklist,
        key,
        token,
        cards,
        cardFields,
        checkItems,
        checkItemFields,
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


# Update Checklists by Id Checklist

```csharp
UpdateChecklistsByIdChecklistAsync(
    string idChecklist,
    string key,
    string token,
    Models.Checklists body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idChecklist` | `string` | Template, Required | idChecklist |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`Checklists`](../../doc/models/checklists.md) | Body, Required | Attributes of "Checklists" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idChecklist = "idChecklist6";
string key = "key0";
string token = "token6";
Checklists body = new Checklists
{
};

try
{
    await checklistController.UpdateChecklistsByIdChecklistAsync(
        idChecklist,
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


# Get Checklists Board by Id Checklist

```csharp
GetChecklistsBoardByIdChecklistAsync(
    string idChecklist,
    string key,
    string token,
    string fields = "all")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idChecklist` | `string` | Template, Required | idChecklist |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `fields` | `string` | Query, Optional | all or a comma-separated list of: closed, dateLastActivity, dateLastView, desc, descData, idOrganization, invitations, invited, labelNames, memberships, name, pinned, powerUps, prefs, shortLink, shortUrl, starred, subscribed or url<br><br>**Default**: `"all"` |

## Response Type

`Task`

## Example Usage

```csharp
string idChecklist = "idChecklist6";
string key = "key0";
string token = "token6";
string fields = "all";
try
{
    await checklistController.GetChecklistsBoardByIdChecklistAsync(
        idChecklist,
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


# Get Checklists Board by Id Checklist by Field

```csharp
GetChecklistsBoardByIdChecklistByFieldAsync(
    string idChecklist,
    string field,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idChecklist` | `string` | Template, Required | idChecklist |
| `field` | `string` | Template, Required | field |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idChecklist = "idChecklist6";
string field = "field6";
string key = "key0";
string token = "token6";
try
{
    await checklistController.GetChecklistsBoardByIdChecklistByFieldAsync(
        idChecklist,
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


# Get Checklists Cards by Id Checklist

```csharp
GetChecklistsCardsByIdChecklistAsync(
    string idChecklist,
    string key,
    string token,
    string actions = null,
    string attachments = null,
    string attachmentFields = "all",
    string stickers = null,
    string members = null,
    string memberFields = "avatarHash, fullName, initials and username",
    string checkItemStates = null,
    string checklists = "none",
    string limit = null,
    string since = null,
    string before = null,
    string filter = "open",
    string fields = "all")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idChecklist` | `string` | Template, Required | idChecklist |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `actions` | `string` | Query, Optional | all or a comma-separated list of: addAttachmentToCard, addChecklistToCard, addMemberToBoard, addMemberToCard, addMemberToOrganization, addToOrganizationBoard, commentCard, convertToCardFromCheckItem, copyBoard, copyCard, copyCommentCard, createBoard, createCard, createList, createOrganization, deleteAttachmentFromCard, deleteBoardInvitation, deleteCard, deleteOrganizationInvitation, disablePowerUp, emailCard, enablePowerUp, makeAdminOfBoard, makeNormalMemberOfBoard, makeNormalMemberOfOrganization, makeObserverOfBoard, memberJoinedTrello, moveCardFromBoard, moveCardToBoard, moveListFromBoard, moveListToBoard, removeChecklistFromCard, removeFromOrganizationBoard, removeMemberFromCard, unconfirmedBoardInvitation, unconfirmedOrganizationInvitation, updateBoard, updateCard, updateCard:closed, updateCard:desc, updateCard:idList, updateCard:name, updateCheckItemStateOnCard, updateChecklist, updateList, updateList:closed, updateList:name, updateMember or updateOrganization |
| `attachments` | `string` | Query, Optional | A boolean value or &quot;cover&quot; for only card cover attachments |
| `attachmentFields` | `string` | Query, Optional | all or a comma-separated list of: bytes, date, edgeColor, idMember, isUpload, mimeType, name, previews or url<br><br>**Default**: `"all"` |
| `stickers` | `string` | Query, Optional | true or false |
| `members` | `string` | Query, Optional | true or false |
| `memberFields` | `string` | Query, Optional | all or a comma-separated list of: avatarHash, bio, bioData, confirmed, fullName, idPremOrgsAdmin, initials, memberType, products, status, url or username<br><br>**Default**: `"avatarHash, fullName, initials and username"` |
| `checkItemStates` | `string` | Query, Optional | true or false |
| `checklists` | `string` | Query, Optional | One of: all or none<br><br>**Default**: `"none"` |
| `limit` | `string` | Query, Optional | a number from 1 to 1000 |
| `since` | `string` | Query, Optional | A date, or null |
| `before` | `string` | Query, Optional | A date, or null |
| `filter` | `string` | Query, Optional | One of: all, closed, none or open<br><br>**Default**: `"open"` |
| `fields` | `string` | Query, Optional | all or a comma-separated list of: badges, checkItemStates, closed, dateLastActivity, desc, descData, due, email, idAttachmentCover, idBoard, idChecklists, idLabels, idList, idMembers, idMembersVoted, idShort, labels, manualCoverAttachment, name, pos, shortLink, shortUrl, subscribed or url<br><br>**Default**: `"all"` |

## Response Type

`Task`

## Example Usage

```csharp
string idChecklist = "idChecklist6";
string key = "key0";
string token = "token6";
string attachmentFields = "all";
string memberFields = "avatarHash, fullName, initials and username";
string checklists = "none";
string filter = "open";
string fields = "all";
try
{
    await checklistController.GetChecklistsCardsByIdChecklistAsync(
        idChecklist,
        key,
        token,
        null,
        null,
        attachmentFields,
        null,
        null,
        memberFields,
        null,
        checklists,
        null,
        null,
        null,
        filter,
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


# Get Checklists Cards by Id Checklist by Filter

:information_source: **Note** This endpoint does not require authentication.

```csharp
GetChecklistsCardsByIdChecklistByFilterAsync(
    string idChecklist,
    string filter,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idChecklist` | `string` | Template, Required | idChecklist |
| `filter` | `string` | Template, Required | filter |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idChecklist = "idChecklist6";
string filter = "filter4";
string key = "key0";
string token = "token6";
try
{
    await checklistController.GetChecklistsCardsByIdChecklistByFilterAsync(
        idChecklist,
        filter,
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


# Get Checklists Check Items by Id Checklist

```csharp
GetChecklistsCheckItemsByIdChecklistAsync(
    string idChecklist,
    string key,
    string token,
    string filter = "all",
    string fields = "name, nameData, pos and state")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idChecklist` | `string` | Template, Required | idChecklist |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `filter` | `string` | Query, Optional | One of: all or none<br><br>**Default**: `"all"` |
| `fields` | `string` | Query, Optional | all or a comma-separated list of: name, nameData, pos, state or type<br><br>**Default**: `"name, nameData, pos and state"` |

## Response Type

`Task`

## Example Usage

```csharp
string idChecklist = "idChecklist6";
string key = "key0";
string token = "token6";
string filter = "all";
string fields = "name, nameData, pos and state";
try
{
    await checklistController.GetChecklistsCheckItemsByIdChecklistAsync(
        idChecklist,
        key,
        token,
        filter,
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


# Add Checklists Check Items by Id Checklist

```csharp
AddChecklistsCheckItemsByIdChecklistAsync(
    string idChecklist,
    string key,
    string token,
    Models.ChecklistsCheckItems body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idChecklist` | `string` | Template, Required | idChecklist |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`ChecklistsCheckItems`](../../doc/models/checklists-check-items.md) | Body, Required | Attributes of "Checklists Check Items" to be added. |

## Response Type

`Task`

## Example Usage

```csharp
string idChecklist = "idChecklist6";
string key = "key0";
string token = "token6";
ChecklistsCheckItems body = new ChecklistsCheckItems
{
};

try
{
    await checklistController.AddChecklistsCheckItemsByIdChecklistAsync(
        idChecklist,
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


# Delete Checklists Check Items by Id Checklist by Id Check Item

```csharp
DeleteChecklistsCheckItemsByIdChecklistByIdCheckItemAsync(
    string idChecklist,
    string idCheckItem,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idChecklist` | `string` | Template, Required | idChecklist |
| `idCheckItem` | `string` | Template, Required | idCheckItem |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idChecklist = "idChecklist6";
string idCheckItem = "idCheckItem8";
string key = "key0";
string token = "token6";
try
{
    await checklistController.DeleteChecklistsCheckItemsByIdChecklistByIdCheckItemAsync(
        idChecklist,
        idCheckItem,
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


# Get Checklists Check Items by Id Checklist by Id Check Item

```csharp
GetChecklistsCheckItemsByIdChecklistByIdCheckItemAsync(
    string idChecklist,
    string idCheckItem,
    string key,
    string token,
    string fields = "name, nameData, pos and state")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idChecklist` | `string` | Template, Required | idChecklist |
| `idCheckItem` | `string` | Template, Required | idCheckItem |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `fields` | `string` | Query, Optional | all or a comma-separated list of: name, nameData, pos, state or type<br><br>**Default**: `"name, nameData, pos and state"` |

## Response Type

`Task`

## Example Usage

```csharp
string idChecklist = "idChecklist6";
string idCheckItem = "idCheckItem8";
string key = "key0";
string token = "token6";
string fields = "name, nameData, pos and state";
try
{
    await checklistController.GetChecklistsCheckItemsByIdChecklistByIdCheckItemAsync(
        idChecklist,
        idCheckItem,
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


# Update Checklists Id Card by Id Checklist

```csharp
UpdateChecklistsIdCardByIdChecklistAsync(
    string idChecklist,
    string key,
    string token,
    Models.ChecklistsIdCard body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idChecklist` | `string` | Template, Required | idChecklist |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`ChecklistsIdCard`](../../doc/models/checklists-id-card.md) | Body, Required | Attributes of "Checklists Id Card" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idChecklist = "idChecklist6";
string key = "key0";
string token = "token6";
ChecklistsIdCard body = new ChecklistsIdCard
{
};

try
{
    await checklistController.UpdateChecklistsIdCardByIdChecklistAsync(
        idChecklist,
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


# Update Checklists Name by Id Checklist

```csharp
UpdateChecklistsNameByIdChecklistAsync(
    string idChecklist,
    string key,
    string token,
    Models.ChecklistsName body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idChecklist` | `string` | Template, Required | idChecklist |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`ChecklistsName`](../../doc/models/checklists-name.md) | Body, Required | Attributes of "Checklists Name" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idChecklist = "idChecklist6";
string key = "key0";
string token = "token6";
ChecklistsName body = new ChecklistsName
{
};

try
{
    await checklistController.UpdateChecklistsNameByIdChecklistAsync(
        idChecklist,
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


# Update Checklists Pos by Id Checklist

```csharp
UpdateChecklistsPosByIdChecklistAsync(
    string idChecklist,
    string key,
    string token,
    Models.ChecklistsPos body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idChecklist` | `string` | Template, Required | idChecklist |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`ChecklistsPos`](../../doc/models/checklists-pos.md) | Body, Required | Attributes of "Checklists Pos" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idChecklist = "idChecklist6";
string key = "key0";
string token = "token6";
ChecklistsPos body = new ChecklistsPos
{
};

try
{
    await checklistController.UpdateChecklistsPosByIdChecklistAsync(
        idChecklist,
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


# Get Checklists by Id Checklist by Field

:information_source: **Note** This endpoint does not require authentication.

```csharp
GetChecklistsByIdChecklistByFieldAsync(
    string idChecklist,
    string field,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idChecklist` | `string` | Template, Required | idChecklist |
| `field` | `string` | Template, Required | field |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idChecklist = "idChecklist6";
string field = "field6";
string key = "key0";
string token = "token6";
try
{
    await checklistController.GetChecklistsByIdChecklistByFieldAsync(
        idChecklist,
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

