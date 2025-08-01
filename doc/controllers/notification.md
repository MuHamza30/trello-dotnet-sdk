# Notification

https://trello.com/docs/api/notification/index.html

```csharp
NotificationController notificationController = client.NotificationController;
```

## Class Name

`NotificationController`

## Methods

* [Add Notifications All Read](../../doc/controllers/notification.md#add-notifications-all-read)
* [Get Notifications by Id Notification](../../doc/controllers/notification.md#get-notifications-by-id-notification)
* [Update Notifications by Id Notification](../../doc/controllers/notification.md#update-notifications-by-id-notification)
* [Get Notifications Board by Id Notification](../../doc/controllers/notification.md#get-notifications-board-by-id-notification)
* [Get Notifications Board by Id Notification by Field](../../doc/controllers/notification.md#get-notifications-board-by-id-notification-by-field)
* [Get Notifications Card by Id Notification](../../doc/controllers/notification.md#get-notifications-card-by-id-notification)
* [Get Notifications Card by Id Notification by Field](../../doc/controllers/notification.md#get-notifications-card-by-id-notification-by-field)
* [Get Notifications Display by Id Notification](../../doc/controllers/notification.md#get-notifications-display-by-id-notification)
* [Get Notifications Entities by Id Notification](../../doc/controllers/notification.md#get-notifications-entities-by-id-notification)
* [Get Notifications List by Id Notification](../../doc/controllers/notification.md#get-notifications-list-by-id-notification)
* [Get Notifications List by Id Notification by Field](../../doc/controllers/notification.md#get-notifications-list-by-id-notification-by-field)
* [Get Notifications Member by Id Notification](../../doc/controllers/notification.md#get-notifications-member-by-id-notification)
* [Get Notifications Member by Id Notification by Field](../../doc/controllers/notification.md#get-notifications-member-by-id-notification-by-field)
* [Get Notifications Member Creator by Id Notification](../../doc/controllers/notification.md#get-notifications-member-creator-by-id-notification)
* [Get Notifications Member Creator by Id Notification by Field](../../doc/controllers/notification.md#get-notifications-member-creator-by-id-notification-by-field)
* [Get Notifications Organization by Id Notification](../../doc/controllers/notification.md#get-notifications-organization-by-id-notification)
* [Get Notifications Organization by Id Notification by Field](../../doc/controllers/notification.md#get-notifications-organization-by-id-notification-by-field)
* [Update Notifications Unread by Id Notification](../../doc/controllers/notification.md#update-notifications-unread-by-id-notification)
* [Get Notifications by Id Notification by Field](../../doc/controllers/notification.md#get-notifications-by-id-notification-by-field)


# Add Notifications All Read

```csharp
AddNotificationsAllReadAsync(
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string key = "key0";
string token = "token6";
try
{
    await notificationController.AddNotificationsAllReadAsync(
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


# Get Notifications by Id Notification

```csharp
GetNotificationsByIdNotificationAsync(
    string idNotification,
    string key,
    string token,
    string display = null,
    string entities = null,
    string fields = "all",
    string memberCreator = null,
    string memberCreatorFields = "avatarHash, fullName, initials and username",
    string board = null,
    string boardFields = "name",
    string list = null,
    string card = null,
    string cardFields = "name",
    string organization = null,
    string organizationFields = "displayName",
    string member = null,
    string memberFields = "avatarHash, fullName, initials and username")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idNotification` | `string` | Template, Required | idNotification |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `display` | `string` | Query, Optional | true or false |
| `entities` | `string` | Query, Optional | true or false |
| `fields` | `string` | Query, Optional | all or a comma-separated list of: data, date, idMemberCreator, type or unread<br><br>**Default**: `"all"` |
| `memberCreator` | `string` | Query, Optional | true or false |
| `memberCreatorFields` | `string` | Query, Optional | all or a comma-separated list of: avatarHash, bio, bioData, confirmed, fullName, idPremOrgsAdmin, initials, memberType, products, status, url or username<br><br>**Default**: `"avatarHash, fullName, initials and username"` |
| `board` | `string` | Query, Optional | true or false |
| `boardFields` | `string` | Query, Optional | all or a comma-separated list of: closed, dateLastActivity, dateLastView, desc, descData, idOrganization, invitations, invited, labelNames, memberships, name, pinned, powerUps, prefs, shortLink, shortUrl, starred, subscribed or url<br><br>**Default**: `"name"` |
| `list` | `string` | Query, Optional | true or false |
| `card` | `string` | Query, Optional | true or false |
| `cardFields` | `string` | Query, Optional | all or a comma-separated list of: badges, checkItemStates, closed, dateLastActivity, desc, descData, due, email, idAttachmentCover, idBoard, idChecklists, idLabels, idList, idMembers, idMembersVoted, idShort, labels, manualCoverAttachment, name, pos, shortLink, shortUrl, subscribed or url<br><br>**Default**: `"name"` |
| `organization` | `string` | Query, Optional | true or false |
| `organizationFields` | `string` | Query, Optional | all or a comma-separated list of: billableMemberCount, desc, descData, displayName, idBoards, invitations, invited, logoHash, memberships, name, powerUps, prefs, premiumFeatures, products, url or website<br><br>**Default**: `"displayName"` |
| `member` | `string` | Query, Optional | true or false |
| `memberFields` | `string` | Query, Optional | all or a comma-separated list of: avatarHash, bio, bioData, confirmed, fullName, idPremOrgsAdmin, initials, memberType, products, status, url or username<br><br>**Default**: `"avatarHash, fullName, initials and username"` |

## Response Type

`Task`

## Example Usage

```csharp
string idNotification = "idNotification0";
string key = "key0";
string token = "token6";
string fields = "all";
string memberCreatorFields = "avatarHash, fullName, initials and username";
string boardFields = "name";
string cardFields = "name";
string organizationFields = "displayName";
string memberFields = "avatarHash, fullName, initials and username";
try
{
    await notificationController.GetNotificationsByIdNotificationAsync(
        idNotification,
        key,
        token,
        null,
        null,
        fields,
        null,
        memberCreatorFields,
        null,
        boardFields,
        null,
        null,
        cardFields,
        null,
        organizationFields,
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


# Update Notifications by Id Notification

```csharp
UpdateNotificationsByIdNotificationAsync(
    string idNotification,
    string key,
    string token,
    Models.Notifications body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idNotification` | `string` | Template, Required | idNotification |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`Notifications`](../../doc/models/notifications.md) | Body, Required | Attributes of "Notifications" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idNotification = "idNotification0";
string key = "key0";
string token = "token6";
Notifications body = new Notifications
{
};

try
{
    await notificationController.UpdateNotificationsByIdNotificationAsync(
        idNotification,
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


# Get Notifications Board by Id Notification

```csharp
GetNotificationsBoardByIdNotificationAsync(
    string idNotification,
    string key,
    string token,
    string fields = "all")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idNotification` | `string` | Template, Required | idNotification |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `fields` | `string` | Query, Optional | all or a comma-separated list of: closed, dateLastActivity, dateLastView, desc, descData, idOrganization, invitations, invited, labelNames, memberships, name, pinned, powerUps, prefs, shortLink, shortUrl, starred, subscribed or url<br><br>**Default**: `"all"` |

## Response Type

`Task`

## Example Usage

```csharp
string idNotification = "idNotification0";
string key = "key0";
string token = "token6";
string fields = "all";
try
{
    await notificationController.GetNotificationsBoardByIdNotificationAsync(
        idNotification,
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


# Get Notifications Board by Id Notification by Field

```csharp
GetNotificationsBoardByIdNotificationByFieldAsync(
    string idNotification,
    string field,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idNotification` | `string` | Template, Required | idNotification |
| `field` | `string` | Template, Required | field |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idNotification = "idNotification0";
string field = "field6";
string key = "key0";
string token = "token6";
try
{
    await notificationController.GetNotificationsBoardByIdNotificationByFieldAsync(
        idNotification,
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


# Get Notifications Card by Id Notification

```csharp
GetNotificationsCardByIdNotificationAsync(
    string idNotification,
    string key,
    string token,
    string fields = "all")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idNotification` | `string` | Template, Required | idNotification |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `fields` | `string` | Query, Optional | all or a comma-separated list of: badges, checkItemStates, closed, dateLastActivity, desc, descData, due, email, idAttachmentCover, idBoard, idChecklists, idLabels, idList, idMembers, idMembersVoted, idShort, labels, manualCoverAttachment, name, pos, shortLink, shortUrl, subscribed or url<br><br>**Default**: `"all"` |

## Response Type

`Task`

## Example Usage

```csharp
string idNotification = "idNotification0";
string key = "key0";
string token = "token6";
string fields = "all";
try
{
    await notificationController.GetNotificationsCardByIdNotificationAsync(
        idNotification,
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


# Get Notifications Card by Id Notification by Field

```csharp
GetNotificationsCardByIdNotificationByFieldAsync(
    string idNotification,
    string field,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idNotification` | `string` | Template, Required | idNotification |
| `field` | `string` | Template, Required | field |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idNotification = "idNotification0";
string field = "field6";
string key = "key0";
string token = "token6";
try
{
    await notificationController.GetNotificationsCardByIdNotificationByFieldAsync(
        idNotification,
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


# Get Notifications Display by Id Notification

```csharp
GetNotificationsDisplayByIdNotificationAsync(
    string idNotification,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idNotification` | `string` | Template, Required | idNotification |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idNotification = "idNotification0";
string key = "key0";
string token = "token6";
try
{
    await notificationController.GetNotificationsDisplayByIdNotificationAsync(
        idNotification,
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


# Get Notifications Entities by Id Notification

```csharp
GetNotificationsEntitiesByIdNotificationAsync(
    string idNotification,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idNotification` | `string` | Template, Required | idNotification |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idNotification = "idNotification0";
string key = "key0";
string token = "token6";
try
{
    await notificationController.GetNotificationsEntitiesByIdNotificationAsync(
        idNotification,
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


# Get Notifications List by Id Notification

```csharp
GetNotificationsListByIdNotificationAsync(
    string idNotification,
    string key,
    string token,
    string fields = "all")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idNotification` | `string` | Template, Required | idNotification |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `fields` | `string` | Query, Optional | all or a comma-separated list of: closed, idBoard, name, pos or subscribed<br><br>**Default**: `"all"` |

## Response Type

`Task`

## Example Usage

```csharp
string idNotification = "idNotification0";
string key = "key0";
string token = "token6";
string fields = "all";
try
{
    await notificationController.GetNotificationsListByIdNotificationAsync(
        idNotification,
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


# Get Notifications List by Id Notification by Field

```csharp
GetNotificationsListByIdNotificationByFieldAsync(
    string idNotification,
    string field,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idNotification` | `string` | Template, Required | idNotification |
| `field` | `string` | Template, Required | field |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idNotification = "idNotification0";
string field = "field6";
string key = "key0";
string token = "token6";
try
{
    await notificationController.GetNotificationsListByIdNotificationByFieldAsync(
        idNotification,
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


# Get Notifications Member by Id Notification

```csharp
GetNotificationsMemberByIdNotificationAsync(
    string idNotification,
    string key,
    string token,
    string fields = "all")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idNotification` | `string` | Template, Required | idNotification |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `fields` | `string` | Query, Optional | all or a comma-separated list of: avatarHash, avatarSource, bio, bioData, confirmed, email, fullName, gravatarHash, idBoards, idBoardsPinned, idOrganizations, idPremOrgsAdmin, initials, loginTypes, memberType, oneTimeMessagesDismissed, prefs, premiumFeatures, products, status, status, trophies, uploadedAvatarHash, url or username<br><br>**Default**: `"all"` |

## Response Type

`Task`

## Example Usage

```csharp
string idNotification = "idNotification0";
string key = "key0";
string token = "token6";
string fields = "all";
try
{
    await notificationController.GetNotificationsMemberByIdNotificationAsync(
        idNotification,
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


# Get Notifications Member by Id Notification by Field

```csharp
GetNotificationsMemberByIdNotificationByFieldAsync(
    string idNotification,
    string field,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idNotification` | `string` | Template, Required | idNotification |
| `field` | `string` | Template, Required | field |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idNotification = "idNotification0";
string field = "field6";
string key = "key0";
string token = "token6";
try
{
    await notificationController.GetNotificationsMemberByIdNotificationByFieldAsync(
        idNotification,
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


# Get Notifications Member Creator by Id Notification

```csharp
GetNotificationsMemberCreatorByIdNotificationAsync(
    string idNotification,
    string key,
    string token,
    string fields = "all")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idNotification` | `string` | Template, Required | idNotification |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `fields` | `string` | Query, Optional | all or a comma-separated list of: avatarHash, avatarSource, bio, bioData, confirmed, email, fullName, gravatarHash, idBoards, idBoardsPinned, idOrganizations, idPremOrgsAdmin, initials, loginTypes, memberType, oneTimeMessagesDismissed, prefs, premiumFeatures, products, status, status, trophies, uploadedAvatarHash, url or username<br><br>**Default**: `"all"` |

## Response Type

`Task`

## Example Usage

```csharp
string idNotification = "idNotification0";
string key = "key0";
string token = "token6";
string fields = "all";
try
{
    await notificationController.GetNotificationsMemberCreatorByIdNotificationAsync(
        idNotification,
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


# Get Notifications Member Creator by Id Notification by Field

```csharp
GetNotificationsMemberCreatorByIdNotificationByFieldAsync(
    string idNotification,
    string field,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idNotification` | `string` | Template, Required | idNotification |
| `field` | `string` | Template, Required | field |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idNotification = "idNotification0";
string field = "field6";
string key = "key0";
string token = "token6";
try
{
    await notificationController.GetNotificationsMemberCreatorByIdNotificationByFieldAsync(
        idNotification,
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


# Get Notifications Organization by Id Notification

```csharp
GetNotificationsOrganizationByIdNotificationAsync(
    string idNotification,
    string key,
    string token,
    string fields = "all")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idNotification` | `string` | Template, Required | idNotification |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `fields` | `string` | Query, Optional | all or a comma-separated list of: billableMemberCount, desc, descData, displayName, idBoards, invitations, invited, logoHash, memberships, name, powerUps, prefs, premiumFeatures, products, url or website<br><br>**Default**: `"all"` |

## Response Type

`Task`

## Example Usage

```csharp
string idNotification = "idNotification0";
string key = "key0";
string token = "token6";
string fields = "all";
try
{
    await notificationController.GetNotificationsOrganizationByIdNotificationAsync(
        idNotification,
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


# Get Notifications Organization by Id Notification by Field

```csharp
GetNotificationsOrganizationByIdNotificationByFieldAsync(
    string idNotification,
    string field,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idNotification` | `string` | Template, Required | idNotification |
| `field` | `string` | Template, Required | field |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idNotification = "idNotification0";
string field = "field6";
string key = "key0";
string token = "token6";
try
{
    await notificationController.GetNotificationsOrganizationByIdNotificationByFieldAsync(
        idNotification,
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


# Update Notifications Unread by Id Notification

```csharp
UpdateNotificationsUnreadByIdNotificationAsync(
    string idNotification,
    string key,
    string token,
    Models.NotificationsUnread body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idNotification` | `string` | Template, Required | idNotification |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`NotificationsUnread`](../../doc/models/notifications-unread.md) | Body, Required | Attributes of "Notifications Unread" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idNotification = "idNotification0";
string key = "key0";
string token = "token6";
NotificationsUnread body = new NotificationsUnread
{
};

try
{
    await notificationController.UpdateNotificationsUnreadByIdNotificationAsync(
        idNotification,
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


# Get Notifications by Id Notification by Field

:information_source: **Note** This endpoint does not require authentication.

```csharp
GetNotificationsByIdNotificationByFieldAsync(
    string idNotification,
    string field,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idNotification` | `string` | Template, Required | idNotification |
| `field` | `string` | Template, Required | field |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idNotification = "idNotification0";
string field = "field6";
string key = "key0";
string token = "token6";
try
{
    await notificationController.GetNotificationsByIdNotificationByFieldAsync(
        idNotification,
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

