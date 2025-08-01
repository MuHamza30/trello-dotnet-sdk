# Search

https://trello.com/docs/api/search/index.html

```csharp
SearchController searchController = client.SearchController;
```

## Class Name

`SearchController`

## Methods

* [Get Search](../../doc/controllers/search.md#get-search)
* [Get Search Members](../../doc/controllers/search.md#get-search-members)


# Get Search

:information_source: **Note** This endpoint does not require authentication.

```csharp
GetSearchAsync(
    string query,
    string idOrganizations,
    string key,
    string token,
    string idBoards = "mine",
    string idCards = null,
    string modelTypes = "all",
    string boardFields = "name and idOrganization",
    string boardsLimit = "10",
    string cardFields = "all",
    string cardsLimit = "10",
    string cardsPage = "0",
    string cardBoard = null,
    string cardList = null,
    string cardMembers = null,
    string cardStickers = null,
    string cardAttachments = null,
    string organizationFields = "name and displayName",
    string organizationsLimit = "10",
    string memberFields = "avatarHash, fullName, initials, username and confirmed",
    string membersLimit = "10",
    string mPartial = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `query` | `string` | Query, Required | a string with a length from 1 to 16384 |
| `idOrganizations` | `string` | Query, Required | A comma-separated list of objectIds, 24-character hex strings |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `idBoards` | `string` | Query, Optional | A comma-separated list of objectIds, 24-character hex strings<br><br>**Default**: `"mine"` |
| `idCards` | `string` | Query, Optional | A comma-separated list of objectIds, 24-character hex strings |
| `modelTypes` | `string` | Query, Optional | all or a comma-separated list of: actions, boards, cards, members or organizations<br><br>**Default**: `"all"` |
| `boardFields` | `string` | Query, Optional | all or a comma-separated list of: closed, dateLastActivity, dateLastView, desc, descData, idOrganization, invitations, invited, labelNames, memberships, name, pinned, powerUps, prefs, shortLink, shortUrl, starred, subscribed or url<br><br>**Default**: `"name and idOrganization"` |
| `boardsLimit` | `string` | Query, Optional | a number from 1 to 1000<br><br>**Default**: `"10"` |
| `cardFields` | `string` | Query, Optional | all or a comma-separated list of: badges, checkItemStates, closed, dateLastActivity, desc, descData, due, email, idAttachmentCover, idBoard, idChecklists, idLabels, idList, idMembers, idMembersVoted, idShort, labels, manualCoverAttachment, name, pos, shortLink, shortUrl, subscribed or url<br><br>**Default**: `"all"` |
| `cardsLimit` | `string` | Query, Optional | a number from 1 to 1000<br><br>**Default**: `"10"` |
| `cardsPage` | `string` | Query, Optional | a number from 0 to 100<br><br>**Default**: `"0"` |
| `cardBoard` | `string` | Query, Optional | true or false |
| `cardList` | `string` | Query, Optional | true or false |
| `cardMembers` | `string` | Query, Optional | true or false |
| `cardStickers` | `string` | Query, Optional | true or false |
| `cardAttachments` | `string` | Query, Optional | A boolean value or &quot;cover&quot; for only card cover attachments |
| `organizationFields` | `string` | Query, Optional | all or a comma-separated list of: billableMemberCount, desc, descData, displayName, idBoards, invitations, invited, logoHash, memberships, name, powerUps, prefs, premiumFeatures, products, url or website<br><br>**Default**: `"name and displayName"` |
| `organizationsLimit` | `string` | Query, Optional | a number from 1 to 1000<br><br>**Default**: `"10"` |
| `memberFields` | `string` | Query, Optional | all or a comma-separated list of: avatarHash, bio, bioData, confirmed, fullName, idPremOrgsAdmin, initials, memberType, products, status, url or username<br><br>**Default**: `"avatarHash, fullName, initials, username and confirmed"` |
| `membersLimit` | `string` | Query, Optional | a number from 1 to 1000<br><br>**Default**: `"10"` |
| `mPartial` | `string` | Query, Optional | true or false |

## Response Type

`Task`

## Example Usage

```csharp
string query = "query0";
string idOrganizations = "idOrganizations4";
string key = "key0";
string token = "token6";
string idBoards = "mine";
string modelTypes = "all";
string boardFields = "name and idOrganization";
string boardsLimit = "10";
string cardFields = "all";
string cardsLimit = "10";
string cardsPage = "0";
string organizationFields = "name and displayName";
string organizationsLimit = "10";
string memberFields = "avatarHash, fullName, initials, username and confirmed";
string membersLimit = "10";
try
{
    await searchController.GetSearchAsync(
        query,
        idOrganizations,
        key,
        token,
        idBoards,
        null,
        modelTypes,
        boardFields,
        boardsLimit,
        cardFields,
        cardsLimit,
        cardsPage,
        null,
        null,
        null,
        null,
        null,
        organizationFields,
        organizationsLimit,
        memberFields,
        membersLimit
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


# Get Search Members

:information_source: **Note** This endpoint does not require authentication.

```csharp
GetSearchMembersAsync(
    string query,
    string key,
    string token,
    string limit = "8",
    string idBoard = null,
    string idOrganization = null,
    string onlyOrgMembers = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `query` | `string` | Query, Required | a string with a length from 1 to 16384 |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `limit` | `string` | Query, Optional | a number from 1 to 20<br><br>**Default**: `"8"` |
| `idBoard` | `string` | Query, Optional | An id, or null |
| `idOrganization` | `string` | Query, Optional | An id, or null |
| `onlyOrgMembers` | `string` | Query, Optional | A boolean |

## Response Type

`Task`

## Example Usage

```csharp
string query = "query0";
string key = "key0";
string token = "token6";
string limit = "8";
try
{
    await searchController.GetSearchMembersAsync(
        query,
        key,
        token,
        limit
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

