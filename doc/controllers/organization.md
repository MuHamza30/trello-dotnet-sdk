# Organization

https://trello.com/docs/api/organization/index.html

```csharp
OrganizationController organizationController = client.OrganizationController;
```

## Class Name

`OrganizationController`

## Methods

* [Add Organizations](../../doc/controllers/organization.md#add-organizations)
* [Delete Organizations by Id Org](../../doc/controllers/organization.md#delete-organizations-by-id-org)
* [Get Organizations by Id Org](../../doc/controllers/organization.md#get-organizations-by-id-org)
* [Update Organizations by Id Org](../../doc/controllers/organization.md#update-organizations-by-id-org)
* [Get Organizations Actions by Id Org](../../doc/controllers/organization.md#get-organizations-actions-by-id-org)
* [Get Organizations Boards by Id Org](../../doc/controllers/organization.md#get-organizations-boards-by-id-org)
* [Get Organizations Boards by Id Org by Filter](../../doc/controllers/organization.md#get-organizations-boards-by-id-org-by-filter)
* [Get Organizations Deltas by Id Org](../../doc/controllers/organization.md#get-organizations-deltas-by-id-org)
* [Update Organizations Desc by Id Org](../../doc/controllers/organization.md#update-organizations-desc-by-id-org)
* [Update Organizations Display Name by Id Org](../../doc/controllers/organization.md#update-organizations-display-name-by-id-org)
* [Delete Organizations Logo by Id Org](../../doc/controllers/organization.md#delete-organizations-logo-by-id-org)
* [Add Organizations Logo by Id Org](../../doc/controllers/organization.md#add-organizations-logo-by-id-org)
* [Get Organizations Members by Id Org](../../doc/controllers/organization.md#get-organizations-members-by-id-org)
* [Update Organizations Members by Id Org](../../doc/controllers/organization.md#update-organizations-members-by-id-org)
* [Get Organizations Members by Id Org by Filter](../../doc/controllers/organization.md#get-organizations-members-by-id-org-by-filter)
* [Delete Organizations Members by Id Org by Id Member](../../doc/controllers/organization.md#delete-organizations-members-by-id-org-by-id-member)
* [Update Organizations Members by Id Org by Id Member](../../doc/controllers/organization.md#update-organizations-members-by-id-org-by-id-member)
* [Delete Organizations Members All by Id Org by Id Member](../../doc/controllers/organization.md#delete-organizations-members-all-by-id-org-by-id-member)
* [Get Organizations Members Cards by Id Org by Id Member](../../doc/controllers/organization.md#get-organizations-members-cards-by-id-org-by-id-member)
* [Update Organizations Members Deactivated by Id Org by Id Member](../../doc/controllers/organization.md#update-organizations-members-deactivated-by-id-org-by-id-member)
* [Get Organizations Members Invited by Id Org](../../doc/controllers/organization.md#get-organizations-members-invited-by-id-org)
* [Get Organizations Members Invited by Id Org by Field](../../doc/controllers/organization.md#get-organizations-members-invited-by-id-org-by-field)
* [Get Organizations Memberships by Id Org](../../doc/controllers/organization.md#get-organizations-memberships-by-id-org)
* [Get Organizations Memberships by Id Org by Id Membership](../../doc/controllers/organization.md#get-organizations-memberships-by-id-org-by-id-membership)
* [Update Organizations Memberships by Id Org by Id Membership](../../doc/controllers/organization.md#update-organizations-memberships-by-id-org-by-id-membership)
* [Update Organizations Name by Id Org](../../doc/controllers/organization.md#update-organizations-name-by-id-org)
* [Delete Organizations Prefs Associated Domain by Id Org](../../doc/controllers/organization.md#delete-organizations-prefs-associated-domain-by-id-org)
* [Update Organizations Prefs Associated Domain by Id Org](../../doc/controllers/organization.md#update-organizations-prefs-associated-domain-by-id-org)
* [Update Organizations Prefs Board Visibility Restrict Org by Id Org](../../doc/controllers/organization.md#update-organizations-prefs-board-visibility-restrict-org-by-id-org)
* [Update Organizations Prefs Board Visibility Restrict Private by Id Org](../../doc/controllers/organization.md#update-organizations-prefs-board-visibility-restrict-private-by-id-org)
* [Update Organizations Prefs Board Visibility Restrict Public by Id Org](../../doc/controllers/organization.md#update-organizations-prefs-board-visibility-restrict-public-by-id-org)
* [Update Organizations Prefs External Members Disabled by Id Org](../../doc/controllers/organization.md#update-organizations-prefs-external-members-disabled-by-id-org)
* [Update Organizations Prefs Google Apps Version by Id Org](../../doc/controllers/organization.md#update-organizations-prefs-google-apps-version-by-id-org)
* [Delete Organizations Prefs Org Invite Restrict by Id Org](../../doc/controllers/organization.md#delete-organizations-prefs-org-invite-restrict-by-id-org)
* [Update Organizations Prefs Org Invite Restrict by Id Org](../../doc/controllers/organization.md#update-organizations-prefs-org-invite-restrict-by-id-org)
* [Update Organizations Prefs Permission Level by Id Org](../../doc/controllers/organization.md#update-organizations-prefs-permission-level-by-id-org)
* [Update Organizations Website by Id Org](../../doc/controllers/organization.md#update-organizations-website-by-id-org)
* [Get Organizations by Id Org by Field](../../doc/controllers/organization.md#get-organizations-by-id-org-by-field)


# Add Organizations

```csharp
AddOrganizationsAsync(
    string key,
    string token,
    Models.Organizations body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`Organizations`](../../doc/models/organizations.md) | Body, Required | Attributes of "Organizations" to be added. |

## Response Type

`Task`

## Example Usage

```csharp
string key = "key0";
string token = "token6";
Organizations body = new Organizations
{
};

try
{
    await organizationController.AddOrganizationsAsync(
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


# Delete Organizations by Id Org

```csharp
DeleteOrganizationsByIdOrgAsync(
    string idOrg,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idOrg = "idOrg0";
string key = "key0";
string token = "token6";
try
{
    await organizationController.DeleteOrganizationsByIdOrgAsync(
        idOrg,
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


# Get Organizations by Id Org

```csharp
GetOrganizationsByIdOrgAsync(
    string idOrg,
    string key,
    string token,
    string actions = null,
    string actionsEntities = null,
    string actionsDisplay = null,
    string actionsLimit = "50",
    string actionFields = "all",
    string memberships = "none",
    string membershipsMember = null,
    string membershipsMemberFields = "fullName and username",
    string members = "none",
    string memberFields = "avatarHash, fullName, initials, username and confirmed",
    string memberActivity = null,
    string membersInvited = "none",
    string membersInvitedFields = "avatarHash, initials, fullName and username",
    string boards = "none",
    string boardFields = "all",
    string boardActions = null,
    string boardActionsEntities = null,
    string boardActionsDisplay = null,
    string boardActionsFormat = "list",
    string boardActionsSince = null,
    string boardActionsLimit = "50",
    string boardActionFields = "all",
    string boardLists = "none",
    string paidAccount = null,
    string fields = "name, displayName, desc, descData, url, website, logoHash, products and powerUps")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `actions` | `string` | Query, Optional | all or a comma-separated list of: addAttachmentToCard, addChecklistToCard, addMemberToBoard, addMemberToCard, addMemberToOrganization, addToOrganizationBoard, commentCard, convertToCardFromCheckItem, copyBoard, copyCard, copyCommentCard, createBoard, createCard, createList, createOrganization, deleteAttachmentFromCard, deleteBoardInvitation, deleteCard, deleteOrganizationInvitation, disablePowerUp, emailCard, enablePowerUp, makeAdminOfBoard, makeNormalMemberOfBoard, makeNormalMemberOfOrganization, makeObserverOfBoard, memberJoinedTrello, moveCardFromBoard, moveCardToBoard, moveListFromBoard, moveListToBoard, removeChecklistFromCard, removeFromOrganizationBoard, removeMemberFromCard, unconfirmedBoardInvitation, unconfirmedOrganizationInvitation, updateBoard, updateCard, updateCard:closed, updateCard:desc, updateCard:idList, updateCard:name, updateCheckItemStateOnCard, updateChecklist, updateList, updateList:closed, updateList:name, updateMember or updateOrganization |
| `actionsEntities` | `string` | Query, Optional | true or false |
| `actionsDisplay` | `string` | Query, Optional | true or false |
| `actionsLimit` | `string` | Query, Optional | a number from 0 to 1000<br><br>**Default**: `"50"` |
| `actionFields` | `string` | Query, Optional | all or a comma-separated list of: data, date, idMemberCreator or type<br><br>**Default**: `"all"` |
| `memberships` | `string` | Query, Optional | all or a comma-separated list of: active, admin, deactivated, me or normal<br><br>**Default**: `"none"` |
| `membershipsMember` | `string` | Query, Optional | true or false |
| `membershipsMemberFields` | `string` | Query, Optional | all or a comma-separated list of: avatarHash, bio, bioData, confirmed, fullName, idPremOrgsAdmin, initials, memberType, products, status, url or username<br><br>**Default**: `"fullName and username"` |
| `members` | `string` | Query, Optional | One of: admins, all, none, normal or owners<br><br>**Default**: `"none"` |
| `memberFields` | `string` | Query, Optional | all or a comma-separated list of: avatarHash, bio, bioData, confirmed, fullName, idPremOrgsAdmin, initials, memberType, products, status, url or username<br><br>**Default**: `"avatarHash, fullName, initials, username and confirmed"` |
| `memberActivity` | `string` | Query, Optional | true or false ; works for premium organizations only. |
| `membersInvited` | `string` | Query, Optional | One of: admins, all, none, normal or owners<br><br>**Default**: `"none"` |
| `membersInvitedFields` | `string` | Query, Optional | all or a comma-separated list of: avatarHash, bio, bioData, confirmed, fullName, idPremOrgsAdmin, initials, memberType, products, status, url or username<br><br>**Default**: `"avatarHash, initials, fullName and username"` |
| `boards` | `string` | Query, Optional | all or a comma-separated list of: closed, members, open, organization, pinned, public, starred or unpinned<br><br>**Default**: `"none"` |
| `boardFields` | `string` | Query, Optional | all or a comma-separated list of: closed, dateLastActivity, dateLastView, desc, descData, idOrganization, invitations, invited, labelNames, memberships, name, pinned, powerUps, prefs, shortLink, shortUrl, starred, subscribed or url<br><br>**Default**: `"all"` |
| `boardActions` | `string` | Query, Optional | all or a comma-separated list of: addAttachmentToCard, addChecklistToCard, addMemberToBoard, addMemberToCard, addMemberToOrganization, addToOrganizationBoard, commentCard, convertToCardFromCheckItem, copyBoard, copyCard, copyCommentCard, createBoard, createCard, createList, createOrganization, deleteAttachmentFromCard, deleteBoardInvitation, deleteCard, deleteOrganizationInvitation, disablePowerUp, emailCard, enablePowerUp, makeAdminOfBoard, makeNormalMemberOfBoard, makeNormalMemberOfOrganization, makeObserverOfBoard, memberJoinedTrello, moveCardFromBoard, moveCardToBoard, moveListFromBoard, moveListToBoard, removeChecklistFromCard, removeFromOrganizationBoard, removeMemberFromCard, unconfirmedBoardInvitation, unconfirmedOrganizationInvitation, updateBoard, updateCard, updateCard:closed, updateCard:desc, updateCard:idList, updateCard:name, updateCheckItemStateOnCard, updateChecklist, updateList, updateList:closed, updateList:name, updateMember or updateOrganization |
| `boardActionsEntities` | `string` | Query, Optional | true or false |
| `boardActionsDisplay` | `string` | Query, Optional | true or false |
| `boardActionsFormat` | `string` | Query, Optional | One of: count, list or minimal<br><br>**Default**: `"list"` |
| `boardActionsSince` | `string` | Query, Optional | A date, null or lastView |
| `boardActionsLimit` | `string` | Query, Optional | a number from 0 to 1000<br><br>**Default**: `"50"` |
| `boardActionFields` | `string` | Query, Optional | all or a comma-separated list of: data, date, idMemberCreator or type<br><br>**Default**: `"all"` |
| `boardLists` | `string` | Query, Optional | One of: all, closed, none or open<br><br>**Default**: `"none"` |
| `paidAccount` | `string` | Query, Optional | true or false |
| `fields` | `string` | Query, Optional | all or a comma-separated list of: billableMemberCount, desc, descData, displayName, idBoards, invitations, invited, logoHash, memberships, name, powerUps, prefs, premiumFeatures, products, url or website<br><br>**Default**: `"name, displayName, desc, descData, url, website, logoHash, products and powerUps"` |

## Response Type

`Task`

## Example Usage

```csharp
string idOrg = "idOrg0";
string key = "key0";
string token = "token6";
string actionsLimit = "50";
string actionFields = "all";
string memberships = "none";
string membershipsMemberFields = "fullName and username";
string members = "none";
string memberFields = "avatarHash, fullName, initials, username and confirmed";
string membersInvited = "none";
string membersInvitedFields = "avatarHash, initials, fullName and username";
string boards = "none";
string boardFields = "all";
string boardActionsFormat = "list";
string boardActionsLimit = "50";
string boardActionFields = "all";
string boardLists = "none";
string fields = "name, displayName, desc, descData, url, website, logoHash, products and powerUps";
try
{
    await organizationController.GetOrganizationsByIdOrgAsync(
        idOrg,
        key,
        token,
        null,
        null,
        null,
        actionsLimit,
        actionFields,
        memberships,
        null,
        membershipsMemberFields,
        members,
        memberFields,
        null,
        membersInvited,
        membersInvitedFields,
        boards,
        boardFields,
        null,
        null,
        null,
        boardActionsFormat,
        null,
        boardActionsLimit,
        boardActionFields,
        boardLists,
        null,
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


# Update Organizations by Id Org

```csharp
UpdateOrganizationsByIdOrgAsync(
    string idOrg,
    string key,
    string token,
    Models.Organizations body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`Organizations`](../../doc/models/organizations.md) | Body, Required | Attributes of "Organizations" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idOrg = "idOrg0";
string key = "key0";
string token = "token6";
Organizations body = new Organizations
{
};

try
{
    await organizationController.UpdateOrganizationsByIdOrgAsync(
        idOrg,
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


# Get Organizations Actions by Id Org

```csharp
GetOrganizationsActionsByIdOrgAsync(
    string idOrg,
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
| `idOrg` | `string` | Template, Required | idOrg or name |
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
string idOrg = "idOrg0";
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
    await organizationController.GetOrganizationsActionsByIdOrgAsync(
        idOrg,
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


# Get Organizations Boards by Id Org

```csharp
GetOrganizationsBoardsByIdOrgAsync(
    string idOrg,
    string key,
    string token,
    string filter = "all",
    string fields = "all",
    string actions = null,
    string actionsEntities = null,
    string actionsLimit = "50",
    string actionsFormat = "list",
    string actionsSince = null,
    string actionFields = "all",
    string memberships = "none",
    string organization = null,
    string organizationFields = "name and displayName",
    string lists = "none")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `filter` | `string` | Query, Optional | all or a comma-separated list of: closed, members, open, organization, pinned, public, starred or unpinned<br><br>**Default**: `"all"` |
| `fields` | `string` | Query, Optional | all or a comma-separated list of: closed, dateLastActivity, dateLastView, desc, descData, idOrganization, invitations, invited, labelNames, memberships, name, pinned, powerUps, prefs, shortLink, shortUrl, starred, subscribed or url<br><br>**Default**: `"all"` |
| `actions` | `string` | Query, Optional | all or a comma-separated list of: addAttachmentToCard, addChecklistToCard, addMemberToBoard, addMemberToCard, addMemberToOrganization, addToOrganizationBoard, commentCard, convertToCardFromCheckItem, copyBoard, copyCard, copyCommentCard, createBoard, createCard, createList, createOrganization, deleteAttachmentFromCard, deleteBoardInvitation, deleteCard, deleteOrganizationInvitation, disablePowerUp, emailCard, enablePowerUp, makeAdminOfBoard, makeNormalMemberOfBoard, makeNormalMemberOfOrganization, makeObserverOfBoard, memberJoinedTrello, moveCardFromBoard, moveCardToBoard, moveListFromBoard, moveListToBoard, removeChecklistFromCard, removeFromOrganizationBoard, removeMemberFromCard, unconfirmedBoardInvitation, unconfirmedOrganizationInvitation, updateBoard, updateCard, updateCard:closed, updateCard:desc, updateCard:idList, updateCard:name, updateCheckItemStateOnCard, updateChecklist, updateList, updateList:closed, updateList:name, updateMember or updateOrganization |
| `actionsEntities` | `string` | Query, Optional | true or false |
| `actionsLimit` | `string` | Query, Optional | a number from 0 to 1000<br><br>**Default**: `"50"` |
| `actionsFormat` | `string` | Query, Optional | One of: count, list or minimal<br><br>**Default**: `"list"` |
| `actionsSince` | `string` | Query, Optional | A date, null or lastView |
| `actionFields` | `string` | Query, Optional | all or a comma-separated list of: data, date, idMemberCreator or type<br><br>**Default**: `"all"` |
| `memberships` | `string` | Query, Optional | all or a comma-separated list of: active, admin, deactivated, me or normal<br><br>**Default**: `"none"` |
| `organization` | `string` | Query, Optional | true or false |
| `organizationFields` | `string` | Query, Optional | all or a comma-separated list of: billableMemberCount, desc, descData, displayName, idBoards, invitations, invited, logoHash, memberships, name, powerUps, prefs, premiumFeatures, products, url or website<br><br>**Default**: `"name and displayName"` |
| `lists` | `string` | Query, Optional | One of: all, closed, none or open<br><br>**Default**: `"none"` |

## Response Type

`Task`

## Example Usage

```csharp
string idOrg = "idOrg0";
string key = "key0";
string token = "token6";
string filter = "all";
string fields = "all";
string actionsLimit = "50";
string actionsFormat = "list";
string actionFields = "all";
string memberships = "none";
string organizationFields = "name and displayName";
string lists = "none";
try
{
    await organizationController.GetOrganizationsBoardsByIdOrgAsync(
        idOrg,
        key,
        token,
        filter,
        fields,
        null,
        null,
        actionsLimit,
        actionsFormat,
        null,
        actionFields,
        memberships,
        null,
        organizationFields,
        lists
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


# Get Organizations Boards by Id Org by Filter

:information_source: **Note** This endpoint does not require authentication.

```csharp
GetOrganizationsBoardsByIdOrgByFilterAsync(
    string idOrg,
    string filter,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `filter` | `string` | Template, Required | filter |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idOrg = "idOrg0";
string filter = "filter4";
string key = "key0";
string token = "token6";
try
{
    await organizationController.GetOrganizationsBoardsByIdOrgByFilterAsync(
        idOrg,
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


# Get Organizations Deltas by Id Org

```csharp
GetOrganizationsDeltasByIdOrgAsync(
    string idOrg,
    string tags,
    string ixLastUpdate,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `tags` | `string` | Query, Required | A valid tag for subscribing |
| `ixLastUpdate` | `string` | Query, Required | a number from -1 to Infinity |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idOrg = "idOrg0";
string tags = "tags0";
string ixLastUpdate = "ixLastUpdate2";
string key = "key0";
string token = "token6";
try
{
    await organizationController.GetOrganizationsDeltasByIdOrgAsync(
        idOrg,
        tags,
        ixLastUpdate,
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


# Update Organizations Desc by Id Org

```csharp
UpdateOrganizationsDescByIdOrgAsync(
    string idOrg,
    string key,
    string token,
    Models.OrganizationsDesc body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`OrganizationsDesc`](../../doc/models/organizations-desc.md) | Body, Required | Attributes of "Organizations Desc" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idOrg = "idOrg0";
string key = "key0";
string token = "token6";
OrganizationsDesc body = new OrganizationsDesc
{
};

try
{
    await organizationController.UpdateOrganizationsDescByIdOrgAsync(
        idOrg,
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


# Update Organizations Display Name by Id Org

```csharp
UpdateOrganizationsDisplayNameByIdOrgAsync(
    string idOrg,
    string key,
    string token,
    Models.OrganizationsDisplayName body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`OrganizationsDisplayName`](../../doc/models/organizations-display-name.md) | Body, Required | Attributes of "Organizations Display Name" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idOrg = "idOrg0";
string key = "key0";
string token = "token6";
OrganizationsDisplayName body = new OrganizationsDisplayName
{
};

try
{
    await organizationController.UpdateOrganizationsDisplayNameByIdOrgAsync(
        idOrg,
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


# Delete Organizations Logo by Id Org

```csharp
DeleteOrganizationsLogoByIdOrgAsync(
    string idOrg,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idOrg = "idOrg0";
string key = "key0";
string token = "token6";
try
{
    await organizationController.DeleteOrganizationsLogoByIdOrgAsync(
        idOrg,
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


# Add Organizations Logo by Id Org

```csharp
AddOrganizationsLogoByIdOrgAsync(
    string idOrg,
    string key,
    string token,
    Models.OrganizationsLogo body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`OrganizationsLogo`](../../doc/models/organizations-logo.md) | Body, Required | Attributes of "Organizations Logo" to be added. |

## Response Type

`Task`

## Example Usage

```csharp
string idOrg = "idOrg0";
string key = "key0";
string token = "token6";
OrganizationsLogo body = new OrganizationsLogo
{
};

try
{
    await organizationController.AddOrganizationsLogoByIdOrgAsync(
        idOrg,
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


# Get Organizations Members by Id Org

```csharp
GetOrganizationsMembersByIdOrgAsync(
    string idOrg,
    string key,
    string token,
    string filter = "all",
    string fields = "fullName and username",
    string activity = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `filter` | `string` | Query, Optional | One of: admins, all, none, normal or owners<br><br>**Default**: `"all"` |
| `fields` | `string` | Query, Optional | all or a comma-separated list of: avatarHash, bio, bioData, confirmed, fullName, idPremOrgsAdmin, initials, memberType, products, status, url or username<br><br>**Default**: `"fullName and username"` |
| `activity` | `string` | Query, Optional | true or false ; works for premium organizations only. |

## Response Type

`Task`

## Example Usage

```csharp
string idOrg = "idOrg0";
string key = "key0";
string token = "token6";
string filter = "all";
string fields = "fullName and username";
try
{
    await organizationController.GetOrganizationsMembersByIdOrgAsync(
        idOrg,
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


# Update Organizations Members by Id Org

```csharp
UpdateOrganizationsMembersByIdOrgAsync(
    string idOrg,
    string key,
    string token,
    Models.OrganizationsMembers body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`OrganizationsMembers`](../../doc/models/organizations-members.md) | Body, Required | Attributes of "Organizations Members" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idOrg = "idOrg0";
string key = "key0";
string token = "token6";
OrganizationsMembers body = new OrganizationsMembers
{
};

try
{
    await organizationController.UpdateOrganizationsMembersByIdOrgAsync(
        idOrg,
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


# Get Organizations Members by Id Org by Filter

:information_source: **Note** This endpoint does not require authentication.

```csharp
GetOrganizationsMembersByIdOrgByFilterAsync(
    string idOrg,
    string filter,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `filter` | `string` | Template, Required | filter |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idOrg = "idOrg0";
string filter = "filter4";
string key = "key0";
string token = "token6";
try
{
    await organizationController.GetOrganizationsMembersByIdOrgByFilterAsync(
        idOrg,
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


# Delete Organizations Members by Id Org by Id Member

```csharp
DeleteOrganizationsMembersByIdOrgByIdMemberAsync(
    string idOrg,
    string idMember,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `idMember` | `string` | Template, Required | idMember |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idOrg = "idOrg0";
string idMember = "idMember6";
string key = "key0";
string token = "token6";
try
{
    await organizationController.DeleteOrganizationsMembersByIdOrgByIdMemberAsync(
        idOrg,
        idMember,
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


# Update Organizations Members by Id Org by Id Member

```csharp
UpdateOrganizationsMembersByIdOrgByIdMemberAsync(
    string idOrg,
    string idMember,
    string key,
    string token,
    Models.OrganizationsMembers body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `idMember` | `string` | Template, Required | idMember |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`OrganizationsMembers`](../../doc/models/organizations-members.md) | Body, Required | Attributes of "Organizations Members" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idOrg = "idOrg0";
string idMember = "idMember6";
string key = "key0";
string token = "token6";
OrganizationsMembers body = new OrganizationsMembers
{
};

try
{
    await organizationController.UpdateOrganizationsMembersByIdOrgByIdMemberAsync(
        idOrg,
        idMember,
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


# Delete Organizations Members All by Id Org by Id Member

```csharp
DeleteOrganizationsMembersAllByIdOrgByIdMemberAsync(
    string idOrg,
    string idMember,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `idMember` | `string` | Template, Required | idMember |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idOrg = "idOrg0";
string idMember = "idMember6";
string key = "key0";
string token = "token6";
try
{
    await organizationController.DeleteOrganizationsMembersAllByIdOrgByIdMemberAsync(
        idOrg,
        idMember,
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


# Get Organizations Members Cards by Id Org by Id Member

```csharp
GetOrganizationsMembersCardsByIdOrgByIdMemberAsync(
    string idOrg,
    string idMember,
    string key,
    string token,
    string actions = null,
    string attachments = null,
    string attachmentFields = "all",
    string members = null,
    string memberFields = "avatarHash, fullName, initials and username",
    string checkItemStates = null,
    string checklists = "none",
    string board = null,
    string boardFields = "name, desc, closed, idOrganization, pinned, url and prefs",
    string list = null,
    string listFields = "all",
    string filter = "visible",
    string fields = "all")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `idMember` | `string` | Template, Required | idMember |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `actions` | `string` | Query, Optional | all or a comma-separated list of: addAttachmentToCard, addChecklistToCard, addMemberToBoard, addMemberToCard, addMemberToOrganization, addToOrganizationBoard, commentCard, convertToCardFromCheckItem, copyBoard, copyCard, copyCommentCard, createBoard, createCard, createList, createOrganization, deleteAttachmentFromCard, deleteBoardInvitation, deleteCard, deleteOrganizationInvitation, disablePowerUp, emailCard, enablePowerUp, makeAdminOfBoard, makeNormalMemberOfBoard, makeNormalMemberOfOrganization, makeObserverOfBoard, memberJoinedTrello, moveCardFromBoard, moveCardToBoard, moveListFromBoard, moveListToBoard, removeChecklistFromCard, removeFromOrganizationBoard, removeMemberFromCard, unconfirmedBoardInvitation, unconfirmedOrganizationInvitation, updateBoard, updateCard, updateCard:closed, updateCard:desc, updateCard:idList, updateCard:name, updateCheckItemStateOnCard, updateChecklist, updateList, updateList:closed, updateList:name, updateMember or updateOrganization |
| `attachments` | `string` | Query, Optional | A boolean value or &quot;cover&quot; for only card cover attachments |
| `attachmentFields` | `string` | Query, Optional | all or a comma-separated list of: bytes, date, edgeColor, idMember, isUpload, mimeType, name, previews or url<br><br>**Default**: `"all"` |
| `members` | `string` | Query, Optional | true or false |
| `memberFields` | `string` | Query, Optional | all or a comma-separated list of: avatarHash, bio, bioData, confirmed, fullName, idPremOrgsAdmin, initials, memberType, products, status, url or username<br><br>**Default**: `"avatarHash, fullName, initials and username"` |
| `checkItemStates` | `string` | Query, Optional | true or false |
| `checklists` | `string` | Query, Optional | One of: all or none<br><br>**Default**: `"none"` |
| `board` | `string` | Query, Optional | true or false |
| `boardFields` | `string` | Query, Optional | all or a comma-separated list of: closed, dateLastActivity, dateLastView, desc, descData, idOrganization, invitations, invited, labelNames, memberships, name, pinned, powerUps, prefs, shortLink, shortUrl, starred, subscribed or url<br><br>**Default**: `"name, desc, closed, idOrganization, pinned, url and prefs"` |
| `list` | `string` | Query, Optional | true or false |
| `listFields` | `string` | Query, Optional | all or a comma-separated list of: closed, idBoard, name, pos or subscribed<br><br>**Default**: `"all"` |
| `filter` | `string` | Query, Optional | One of: all, closed, none, open or visible<br><br>**Default**: `"visible"` |
| `fields` | `string` | Query, Optional | all or a comma-separated list of: badges, checkItemStates, closed, dateLastActivity, desc, descData, due, email, idAttachmentCover, idBoard, idChecklists, idLabels, idList, idMembers, idMembersVoted, idShort, labels, manualCoverAttachment, name, pos, shortLink, shortUrl, subscribed or url<br><br>**Default**: `"all"` |

## Response Type

`Task`

## Example Usage

```csharp
string idOrg = "idOrg0";
string idMember = "idMember6";
string key = "key0";
string token = "token6";
string attachmentFields = "all";
string memberFields = "avatarHash, fullName, initials and username";
string checklists = "none";
string boardFields = "name, desc, closed, idOrganization, pinned, url and prefs";
string listFields = "all";
string filter = "visible";
string fields = "all";
try
{
    await organizationController.GetOrganizationsMembersCardsByIdOrgByIdMemberAsync(
        idOrg,
        idMember,
        key,
        token,
        null,
        null,
        attachmentFields,
        null,
        memberFields,
        null,
        checklists,
        null,
        boardFields,
        null,
        listFields,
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


# Update Organizations Members Deactivated by Id Org by Id Member

```csharp
UpdateOrganizationsMembersDeactivatedByIdOrgByIdMemberAsync(
    string idOrg,
    string idMember,
    string key,
    string token,
    Models.OrganizationsMembersDeactivated body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `idMember` | `string` | Template, Required | idMember |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`OrganizationsMembersDeactivated`](../../doc/models/organizations-members-deactivated.md) | Body, Required | Attributes of "Organizations Members Deactivated" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idOrg = "idOrg0";
string idMember = "idMember6";
string key = "key0";
string token = "token6";
OrganizationsMembersDeactivated body = new OrganizationsMembersDeactivated
{
};

try
{
    await organizationController.UpdateOrganizationsMembersDeactivatedByIdOrgByIdMemberAsync(
        idOrg,
        idMember,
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


# Get Organizations Members Invited by Id Org

```csharp
GetOrganizationsMembersInvitedByIdOrgAsync(
    string idOrg,
    string key,
    string token,
    string fields = "all")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `fields` | `string` | Query, Optional | all or a comma-separated list of: avatarHash, avatarSource, bio, bioData, confirmed, email, fullName, gravatarHash, idBoards, idBoardsPinned, idOrganizations, idPremOrgsAdmin, initials, loginTypes, memberType, oneTimeMessagesDismissed, prefs, premiumFeatures, products, status, status, trophies, uploadedAvatarHash, url or username<br><br>**Default**: `"all"` |

## Response Type

`Task`

## Example Usage

```csharp
string idOrg = "idOrg0";
string key = "key0";
string token = "token6";
string fields = "all";
try
{
    await organizationController.GetOrganizationsMembersInvitedByIdOrgAsync(
        idOrg,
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


# Get Organizations Members Invited by Id Org by Field

```csharp
GetOrganizationsMembersInvitedByIdOrgByFieldAsync(
    string idOrg,
    string field,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `field` | `string` | Template, Required | field |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idOrg = "idOrg0";
string field = "field6";
string key = "key0";
string token = "token6";
try
{
    await organizationController.GetOrganizationsMembersInvitedByIdOrgByFieldAsync(
        idOrg,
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


# Get Organizations Memberships by Id Org

```csharp
GetOrganizationsMembershipsByIdOrgAsync(
    string idOrg,
    string key,
    string token,
    string filter = "all",
    string member = null,
    string memberFields = "fullName and username")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `filter` | `string` | Query, Optional | all or a comma-separated list of: active, admin, deactivated, me or normal<br><br>**Default**: `"all"` |
| `member` | `string` | Query, Optional | true or false |
| `memberFields` | `string` | Query, Optional | all or a comma-separated list of: avatarHash, bio, bioData, confirmed, fullName, idPremOrgsAdmin, initials, memberType, products, status, url or username<br><br>**Default**: `"fullName and username"` |

## Response Type

`Task`

## Example Usage

```csharp
string idOrg = "idOrg0";
string key = "key0";
string token = "token6";
string filter = "all";
string memberFields = "fullName and username";
try
{
    await organizationController.GetOrganizationsMembershipsByIdOrgAsync(
        idOrg,
        key,
        token,
        filter,
        null,
        memberFields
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


# Get Organizations Memberships by Id Org by Id Membership

```csharp
GetOrganizationsMembershipsByIdOrgByIdMembershipAsync(
    string idOrg,
    string idMembership,
    string key,
    string token,
    string member = null,
    string memberFields = "fullName and username")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `idMembership` | `string` | Template, Required | idMembership |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `member` | `string` | Query, Optional | true or false |
| `memberFields` | `string` | Query, Optional | all or a comma-separated list of: avatarHash, bio, bioData, confirmed, fullName, idPremOrgsAdmin, initials, memberType, products, status, url or username<br><br>**Default**: `"fullName and username"` |

## Response Type

`Task`

## Example Usage

```csharp
string idOrg = "idOrg0";
string idMembership = "idMembership2";
string key = "key0";
string token = "token6";
string memberFields = "fullName and username";
try
{
    await organizationController.GetOrganizationsMembershipsByIdOrgByIdMembershipAsync(
        idOrg,
        idMembership,
        key,
        token,
        null,
        memberFields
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


# Update Organizations Memberships by Id Org by Id Membership

```csharp
UpdateOrganizationsMembershipsByIdOrgByIdMembershipAsync(
    string idOrg,
    string idMembership,
    string key,
    string token,
    Models.OrganizationsMemberships body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `idMembership` | `string` | Template, Required | idMembership |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`OrganizationsMemberships`](../../doc/models/organizations-memberships.md) | Body, Required | Attributes of "Organizations Memberships" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idOrg = "idOrg0";
string idMembership = "idMembership2";
string key = "key0";
string token = "token6";
OrganizationsMemberships body = new OrganizationsMemberships
{
};

try
{
    await organizationController.UpdateOrganizationsMembershipsByIdOrgByIdMembershipAsync(
        idOrg,
        idMembership,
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


# Update Organizations Name by Id Org

```csharp
UpdateOrganizationsNameByIdOrgAsync(
    string idOrg,
    string key,
    string token,
    Models.OrganizationsName body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`OrganizationsName`](../../doc/models/organizations-name.md) | Body, Required | Attributes of "Organizations Name" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idOrg = "idOrg0";
string key = "key0";
string token = "token6";
OrganizationsName body = new OrganizationsName
{
};

try
{
    await organizationController.UpdateOrganizationsNameByIdOrgAsync(
        idOrg,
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


# Delete Organizations Prefs Associated Domain by Id Org

```csharp
DeleteOrganizationsPrefsAssociatedDomainByIdOrgAsync(
    string idOrg,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idOrg = "idOrg0";
string key = "key0";
string token = "token6";
try
{
    await organizationController.DeleteOrganizationsPrefsAssociatedDomainByIdOrgAsync(
        idOrg,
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


# Update Organizations Prefs Associated Domain by Id Org

```csharp
UpdateOrganizationsPrefsAssociatedDomainByIdOrgAsync(
    string idOrg,
    string key,
    string token,
    Models.PrefsAssociatedDomain body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`PrefsAssociatedDomain`](../../doc/models/prefs-associated-domain.md) | Body, Required | Attributes of "Prefs Associated Domain" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idOrg = "idOrg0";
string key = "key0";
string token = "token6";
PrefsAssociatedDomain body = new PrefsAssociatedDomain
{
};

try
{
    await organizationController.UpdateOrganizationsPrefsAssociatedDomainByIdOrgAsync(
        idOrg,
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


# Update Organizations Prefs Board Visibility Restrict Org by Id Org

```csharp
UpdateOrganizationsPrefsBoardVisibilityRestrictOrgByIdOrgAsync(
    string idOrg,
    string key,
    string token,
    Models.PrefsBoardVisibilityRestrict body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`PrefsBoardVisibilityRestrict`](../../doc/models/prefs-board-visibility-restrict.md) | Body, Required | Attributes of "Prefs Board Visibility Restrict" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idOrg = "idOrg0";
string key = "key0";
string token = "token6";
PrefsBoardVisibilityRestrict body = new PrefsBoardVisibilityRestrict
{
};

try
{
    await organizationController.UpdateOrganizationsPrefsBoardVisibilityRestrictOrgByIdOrgAsync(
        idOrg,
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


# Update Organizations Prefs Board Visibility Restrict Private by Id Org

```csharp
UpdateOrganizationsPrefsBoardVisibilityRestrictPrivateByIdOrgAsync(
    string idOrg,
    string key,
    string token,
    Models.PrefsBoardVisibilityRestrict body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`PrefsBoardVisibilityRestrict`](../../doc/models/prefs-board-visibility-restrict.md) | Body, Required | Attributes of "Prefs Board Visibility Restrict" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idOrg = "idOrg0";
string key = "key0";
string token = "token6";
PrefsBoardVisibilityRestrict body = new PrefsBoardVisibilityRestrict
{
};

try
{
    await organizationController.UpdateOrganizationsPrefsBoardVisibilityRestrictPrivateByIdOrgAsync(
        idOrg,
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


# Update Organizations Prefs Board Visibility Restrict Public by Id Org

```csharp
UpdateOrganizationsPrefsBoardVisibilityRestrictPublicByIdOrgAsync(
    string idOrg,
    string key,
    string token,
    Models.PrefsBoardVisibilityRestrict body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`PrefsBoardVisibilityRestrict`](../../doc/models/prefs-board-visibility-restrict.md) | Body, Required | Attributes of "Prefs Board Visibility Restrict" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idOrg = "idOrg0";
string key = "key0";
string token = "token6";
PrefsBoardVisibilityRestrict body = new PrefsBoardVisibilityRestrict
{
};

try
{
    await organizationController.UpdateOrganizationsPrefsBoardVisibilityRestrictPublicByIdOrgAsync(
        idOrg,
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


# Update Organizations Prefs External Members Disabled by Id Org

```csharp
UpdateOrganizationsPrefsExternalMembersDisabledByIdOrgAsync(
    string idOrg,
    string key,
    string token,
    Models.PrefsExternalMembersDisabled body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`PrefsExternalMembersDisabled`](../../doc/models/prefs-external-members-disabled.md) | Body, Required | Attributes of "Prefs External Members Disabled" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idOrg = "idOrg0";
string key = "key0";
string token = "token6";
PrefsExternalMembersDisabled body = new PrefsExternalMembersDisabled
{
};

try
{
    await organizationController.UpdateOrganizationsPrefsExternalMembersDisabledByIdOrgAsync(
        idOrg,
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


# Update Organizations Prefs Google Apps Version by Id Org

```csharp
UpdateOrganizationsPrefsGoogleAppsVersionByIdOrgAsync(
    string idOrg,
    string key,
    string token,
    Models.PrefsGoogleAppsVersion body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`PrefsGoogleAppsVersion`](../../doc/models/prefs-google-apps-version.md) | Body, Required | Attributes of "Prefs Google Apps Version" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idOrg = "idOrg0";
string key = "key0";
string token = "token6";
PrefsGoogleAppsVersion body = new PrefsGoogleAppsVersion
{
};

try
{
    await organizationController.UpdateOrganizationsPrefsGoogleAppsVersionByIdOrgAsync(
        idOrg,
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


# Delete Organizations Prefs Org Invite Restrict by Id Org

```csharp
DeleteOrganizationsPrefsOrgInviteRestrictByIdOrgAsync(
    string idOrg,
    string mValue,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `mValue` | `string` | Query, Required | An email address with optional expansion tokens |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idOrg = "idOrg0";
string mValue = "value2";
string key = "key0";
string token = "token6";
try
{
    await organizationController.DeleteOrganizationsPrefsOrgInviteRestrictByIdOrgAsync(
        idOrg,
        mValue,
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


# Update Organizations Prefs Org Invite Restrict by Id Org

```csharp
UpdateOrganizationsPrefsOrgInviteRestrictByIdOrgAsync(
    string idOrg,
    string key,
    string token,
    Models.PrefsOrgInviteRestrict body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`PrefsOrgInviteRestrict`](../../doc/models/prefs-org-invite-restrict.md) | Body, Required | Attributes of "Prefs Org Invite Restrict" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idOrg = "idOrg0";
string key = "key0";
string token = "token6";
PrefsOrgInviteRestrict body = new PrefsOrgInviteRestrict
{
};

try
{
    await organizationController.UpdateOrganizationsPrefsOrgInviteRestrictByIdOrgAsync(
        idOrg,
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


# Update Organizations Prefs Permission Level by Id Org

```csharp
UpdateOrganizationsPrefsPermissionLevelByIdOrgAsync(
    string idOrg,
    string key,
    string token,
    Models.PrefsPermissionLevel body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`PrefsPermissionLevel`](../../doc/models/prefs-permission-level.md) | Body, Required | Attributes of "Prefs Permission Level" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idOrg = "idOrg0";
string key = "key0";
string token = "token6";
PrefsPermissionLevel body = new PrefsPermissionLevel
{
};

try
{
    await organizationController.UpdateOrganizationsPrefsPermissionLevelByIdOrgAsync(
        idOrg,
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


# Update Organizations Website by Id Org

```csharp
UpdateOrganizationsWebsiteByIdOrgAsync(
    string idOrg,
    string key,
    string token,
    Models.OrganizationsWebsite body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`OrganizationsWebsite`](../../doc/models/organizations-website.md) | Body, Required | Attributes of "Organizations Website" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idOrg = "idOrg0";
string key = "key0";
string token = "token6";
OrganizationsWebsite body = new OrganizationsWebsite
{
};

try
{
    await organizationController.UpdateOrganizationsWebsiteByIdOrgAsync(
        idOrg,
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


# Get Organizations by Id Org by Field

:information_source: **Note** This endpoint does not require authentication.

```csharp
GetOrganizationsByIdOrgByFieldAsync(
    string idOrg,
    string field,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `field` | `string` | Template, Required | field |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idOrg = "idOrg0";
string field = "field6";
string key = "key0";
string token = "token6";
try
{
    await organizationController.GetOrganizationsByIdOrgByFieldAsync(
        idOrg,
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

