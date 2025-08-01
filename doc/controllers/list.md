# List

https://trello.com/docs/api/list/index.html

```csharp
ListController listController = client.ListController;
```

## Class Name

`ListController`

## Methods

* [Add Lists](../../doc/controllers/list.md#add-lists)
* [Get Lists by Id List](../../doc/controllers/list.md#get-lists-by-id-list)
* [Update Lists by Id List](../../doc/controllers/list.md#update-lists-by-id-list)
* [Get Lists Actions by Id List](../../doc/controllers/list.md#get-lists-actions-by-id-list)
* [Add Lists Archive All Cards by Id List](../../doc/controllers/list.md#add-lists-archive-all-cards-by-id-list)
* [Get Lists Board by Id List](../../doc/controllers/list.md#get-lists-board-by-id-list)
* [Get Lists Board by Id List by Field](../../doc/controllers/list.md#get-lists-board-by-id-list-by-field)
* [Get Lists Cards by Id List](../../doc/controllers/list.md#get-lists-cards-by-id-list)
* [Add Lists Cards by Id List](../../doc/controllers/list.md#add-lists-cards-by-id-list)
* [Get Lists Cards by Id List by Filter](../../doc/controllers/list.md#get-lists-cards-by-id-list-by-filter)
* [Update Lists Closed by Id List](../../doc/controllers/list.md#update-lists-closed-by-id-list)
* [Update Lists Id Board by Id List](../../doc/controllers/list.md#update-lists-id-board-by-id-list)
* [Add Lists Move All Cards by Id List](../../doc/controllers/list.md#add-lists-move-all-cards-by-id-list)
* [Update Lists Name by Id List](../../doc/controllers/list.md#update-lists-name-by-id-list)
* [Update Lists Pos by Id List](../../doc/controllers/list.md#update-lists-pos-by-id-list)
* [Update Lists Subscribed by Id List](../../doc/controllers/list.md#update-lists-subscribed-by-id-list)
* [Get Lists by Id List by Field](../../doc/controllers/list.md#get-lists-by-id-list-by-field)


# Add Lists

```csharp
AddListsAsync(
    string key,
    string token,
    Models.Lists body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`Lists`](../../doc/models/lists.md) | Body, Required | Attributes of "Lists" to be added. |

## Response Type

`Task`

## Example Usage

```csharp
string key = "key0";
string token = "token6";
Lists body = new Lists
{
};

try
{
    await listController.AddListsAsync(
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


# Get Lists by Id List

```csharp
GetListsByIdListAsync(
    string idList,
    string key,
    string token,
    string cards = "none",
    string cardFields = "all",
    string board = null,
    string boardFields = "name, desc, descData, closed, idOrganization, pinned, url and prefs",
    string fields = "name, closed, idBoard and pos")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idList` | `string` | Template, Required | idList |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `cards` | `string` | Query, Optional | One of: all, closed, none or open<br><br>**Default**: `"none"` |
| `cardFields` | `string` | Query, Optional | all or a comma-separated list of: badges, checkItemStates, closed, dateLastActivity, desc, descData, due, email, idAttachmentCover, idBoard, idChecklists, idLabels, idList, idMembers, idMembersVoted, idShort, labels, manualCoverAttachment, name, pos, shortLink, shortUrl, subscribed or url<br><br>**Default**: `"all"` |
| `board` | `string` | Query, Optional | true or false |
| `boardFields` | `string` | Query, Optional | all or a comma-separated list of: closed, dateLastActivity, dateLastView, desc, descData, idOrganization, invitations, invited, labelNames, memberships, name, pinned, powerUps, prefs, shortLink, shortUrl, starred, subscribed or url<br><br>**Default**: `"name, desc, descData, closed, idOrganization, pinned, url and prefs"` |
| `fields` | `string` | Query, Optional | all or a comma-separated list of: closed, idBoard, name, pos or subscribed<br><br>**Default**: `"name, closed, idBoard and pos"` |

## Response Type

`Task`

## Example Usage

```csharp
string idList = "idList4";
string key = "key0";
string token = "token6";
string cards = "none";
string cardFields = "all";
string boardFields = "name, desc, descData, closed, idOrganization, pinned, url and prefs";
string fields = "name, closed, idBoard and pos";
try
{
    await listController.GetListsByIdListAsync(
        idList,
        key,
        token,
        cards,
        cardFields,
        null,
        boardFields,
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


# Update Lists by Id List

```csharp
UpdateListsByIdListAsync(
    string idList,
    string key,
    string token,
    Models.Lists body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idList` | `string` | Template, Required | idList |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`Lists`](../../doc/models/lists.md) | Body, Required | Attributes of "Lists" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idList = "idList4";
string key = "key0";
string token = "token6";
Lists body = new Lists
{
};

try
{
    await listController.UpdateListsByIdListAsync(
        idList,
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


# Get Lists Actions by Id List

```csharp
GetListsActionsByIdListAsync(
    string idList,
    string key,
    string token,
    string entities = null,
    string display = null,
    string filter = "all",
    string fields = "all",
    string limit = "50",
    string format = "list",
    string since = null,
    string before = null,
    string page = "0",
    string idModels = null,
    string member = null,
    string memberFields = "avatarHash, fullName, initials and username",
    string memberCreator = null,
    string memberCreatorFields = "avatarHash, fullName, initials and username")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idList` | `string` | Template, Required | idList |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `entities` | `string` | Query, Optional | true or false |
| `display` | `string` | Query, Optional | true or false |
| `filter` | `string` | Query, Optional | all or a comma-separated list of: addAttachmentToCard, addChecklistToCard, addMemberToBoard, addMemberToCard, addMemberToOrganization, addToOrganizationBoard, commentCard, convertToCardFromCheckItem, copyBoard, copyCard, copyCommentCard, createBoard, createCard, createList, createOrganization, deleteAttachmentFromCard, deleteBoardInvitation, deleteCard, deleteOrganizationInvitation, disablePowerUp, emailCard, enablePowerUp, makeAdminOfBoard, makeNormalMemberOfBoard, makeNormalMemberOfOrganization, makeObserverOfBoard, memberJoinedTrello, moveCardFromBoard, moveCardToBoard, moveListFromBoard, moveListToBoard, removeChecklistFromCard, removeFromOrganizationBoard, removeMemberFromCard, unconfirmedBoardInvitation, unconfirmedOrganizationInvitation, updateBoard, updateCard, updateCard:closed, updateCard:desc, updateCard:idList, updateCard:name, updateCheckItemStateOnCard, updateChecklist, updateList, updateList:closed, updateList:name, updateMember or updateOrganization<br><br>**Default**: `"all"` |
| `fields` | `string` | Query, Optional | all or a comma-separated list of: data, date, idMemberCreator or type<br><br>**Default**: `"all"` |
| `limit` | `string` | Query, Optional | a number from 0 to 1000<br><br>**Default**: `"50"` |
| `format` | `string` | Query, Optional | One of: count, list or minimal<br><br>**Default**: `"list"` |
| `since` | `string` | Query, Optional | A date, null or lastView |
| `before` | `string` | Query, Optional | A date, or null |
| `page` | `string` | Query, Optional | Page * limit must be less than 1000<br><br>**Default**: `"0"` |
| `idModels` | `string` | Query, Optional | Only return actions related to these model ids |
| `member` | `string` | Query, Optional | true or false |
| `memberFields` | `string` | Query, Optional | all or a comma-separated list of: avatarHash, bio, bioData, confirmed, fullName, idPremOrgsAdmin, initials, memberType, products, status, url or username<br><br>**Default**: `"avatarHash, fullName, initials and username"` |
| `memberCreator` | `string` | Query, Optional | true or false |
| `memberCreatorFields` | `string` | Query, Optional | all or a comma-separated list of: avatarHash, bio, bioData, confirmed, fullName, idPremOrgsAdmin, initials, memberType, products, status, url or username<br><br>**Default**: `"avatarHash, fullName, initials and username"` |

## Response Type

`Task`

## Example Usage

```csharp
string idList = "idList4";
string key = "key0";
string token = "token6";
string filter = "all";
string fields = "all";
string limit = "50";
string format = "list";
string page = "0";
string memberFields = "avatarHash, fullName, initials and username";
string memberCreatorFields = "avatarHash, fullName, initials and username";
try
{
    await listController.GetListsActionsByIdListAsync(
        idList,
        key,
        token,
        null,
        null,
        filter,
        fields,
        limit,
        format,
        null,
        null,
        page,
        null,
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


# Add Lists Archive All Cards by Id List

```csharp
AddListsArchiveAllCardsByIdListAsync(
    string idList,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idList` | `string` | Template, Required | idList |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idList = "idList4";
string key = "key0";
string token = "token6";
try
{
    await listController.AddListsArchiveAllCardsByIdListAsync(
        idList,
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


# Get Lists Board by Id List

```csharp
GetListsBoardByIdListAsync(
    string idList,
    string key,
    string token,
    string fields = "all")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idList` | `string` | Template, Required | idList |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `fields` | `string` | Query, Optional | all or a comma-separated list of: closed, dateLastActivity, dateLastView, desc, descData, idOrganization, invitations, invited, labelNames, memberships, name, pinned, powerUps, prefs, shortLink, shortUrl, starred, subscribed or url<br><br>**Default**: `"all"` |

## Response Type

`Task`

## Example Usage

```csharp
string idList = "idList4";
string key = "key0";
string token = "token6";
string fields = "all";
try
{
    await listController.GetListsBoardByIdListAsync(
        idList,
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


# Get Lists Board by Id List by Field

```csharp
GetListsBoardByIdListByFieldAsync(
    string idList,
    string field,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idList` | `string` | Template, Required | idList |
| `field` | `string` | Template, Required | field |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idList = "idList4";
string field = "field6";
string key = "key0";
string token = "token6";
try
{
    await listController.GetListsBoardByIdListByFieldAsync(
        idList,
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


# Get Lists Cards by Id List

```csharp
GetListsCardsByIdListAsync(
    string idList,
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
| `idList` | `string` | Template, Required | idList |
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
string idList = "idList4";
string key = "key0";
string token = "token6";
string attachmentFields = "all";
string memberFields = "avatarHash, fullName, initials and username";
string checklists = "none";
string filter = "open";
string fields = "all";
try
{
    await listController.GetListsCardsByIdListAsync(
        idList,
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


# Add Lists Cards by Id List

```csharp
AddListsCardsByIdListAsync(
    string idList,
    string key,
    string token,
    Models.ListsCards body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idList` | `string` | Template, Required | idList |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`ListsCards`](../../doc/models/lists-cards.md) | Body, Required | Attributes of "Lists Cards" to be added. |

## Response Type

`Task`

## Example Usage

```csharp
string idList = "idList4";
string key = "key0";
string token = "token6";
ListsCards body = new ListsCards
{
};

try
{
    await listController.AddListsCardsByIdListAsync(
        idList,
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


# Get Lists Cards by Id List by Filter

:information_source: **Note** This endpoint does not require authentication.

```csharp
GetListsCardsByIdListByFilterAsync(
    string idList,
    string filter,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idList` | `string` | Template, Required | idList |
| `filter` | `string` | Template, Required | filter |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idList = "idList4";
string filter = "filter4";
string key = "key0";
string token = "token6";
try
{
    await listController.GetListsCardsByIdListByFilterAsync(
        idList,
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


# Update Lists Closed by Id List

```csharp
UpdateListsClosedByIdListAsync(
    string idList,
    string key,
    string token,
    Models.ListsClosed body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idList` | `string` | Template, Required | idList |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`ListsClosed`](../../doc/models/lists-closed.md) | Body, Required | Attributes of "Lists Closed" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idList = "idList4";
string key = "key0";
string token = "token6";
ListsClosed body = new ListsClosed
{
};

try
{
    await listController.UpdateListsClosedByIdListAsync(
        idList,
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


# Update Lists Id Board by Id List

```csharp
UpdateListsIdBoardByIdListAsync(
    string idList,
    string key,
    string token,
    Models.ListsIdBoard body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idList` | `string` | Template, Required | idList |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`ListsIdBoard`](../../doc/models/lists-id-board.md) | Body, Required | Attributes of "Lists Id Board" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idList = "idList4";
string key = "key0";
string token = "token6";
ListsIdBoard body = new ListsIdBoard
{
};

try
{
    await listController.UpdateListsIdBoardByIdListAsync(
        idList,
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


# Add Lists Move All Cards by Id List

```csharp
AddListsMoveAllCardsByIdListAsync(
    string idList,
    string key,
    string token,
    Models.ListsMoveAllCards body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idList` | `string` | Template, Required | idList |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`ListsMoveAllCards`](../../doc/models/lists-move-all-cards.md) | Body, Required | Attributes of "Lists Move All Cards" to be added. |

## Response Type

`Task`

## Example Usage

```csharp
string idList = "idList4";
string key = "key0";
string token = "token6";
ListsMoveAllCards body = new ListsMoveAllCards
{
};

try
{
    await listController.AddListsMoveAllCardsByIdListAsync(
        idList,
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


# Update Lists Name by Id List

```csharp
UpdateListsNameByIdListAsync(
    string idList,
    string key,
    string token,
    Models.ListsName body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idList` | `string` | Template, Required | idList |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`ListsName`](../../doc/models/lists-name.md) | Body, Required | Attributes of "Lists Name" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idList = "idList4";
string key = "key0";
string token = "token6";
ListsName body = new ListsName
{
};

try
{
    await listController.UpdateListsNameByIdListAsync(
        idList,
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


# Update Lists Pos by Id List

```csharp
UpdateListsPosByIdListAsync(
    string idList,
    string key,
    string token,
    Models.ListsPos body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idList` | `string` | Template, Required | idList |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`ListsPos`](../../doc/models/lists-pos.md) | Body, Required | Attributes of "Lists Pos" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idList = "idList4";
string key = "key0";
string token = "token6";
ListsPos body = new ListsPos
{
};

try
{
    await listController.UpdateListsPosByIdListAsync(
        idList,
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


# Update Lists Subscribed by Id List

```csharp
UpdateListsSubscribedByIdListAsync(
    string idList,
    string key,
    string token,
    Models.ListsSubscribed body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idList` | `string` | Template, Required | idList |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`ListsSubscribed`](../../doc/models/lists-subscribed.md) | Body, Required | Attributes of "Lists Subscribed" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idList = "idList4";
string key = "key0";
string token = "token6";
ListsSubscribed body = new ListsSubscribed
{
};

try
{
    await listController.UpdateListsSubscribedByIdListAsync(
        idList,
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


# Get Lists by Id List by Field

:information_source: **Note** This endpoint does not require authentication.

```csharp
GetListsByIdListByFieldAsync(
    string idList,
    string field,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idList` | `string` | Template, Required | idList |
| `field` | `string` | Template, Required | field |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idList = "idList4";
string field = "field6";
string key = "key0";
string token = "token6";
try
{
    await listController.GetListsByIdListByFieldAsync(
        idList,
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

