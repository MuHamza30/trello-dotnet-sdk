# Session

https://trello.com/docs/api/session/index.html

```csharp
SessionController sessionController = client.SessionController;
```

## Class Name

`SessionController`

## Methods

* [Add Sessions](../../doc/controllers/session.md#add-sessions)
* [Get Sessions Socket](../../doc/controllers/session.md#get-sessions-socket)
* [Update Sessions by Id Session](../../doc/controllers/session.md#update-sessions-by-id-session)
* [Update Sessions Status by Id Session](../../doc/controllers/session.md#update-sessions-status-by-id-session)


# Add Sessions

```csharp
AddSessionsAsync(
    string key,
    string token,
    Models.Sessions body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`Sessions`](../../doc/models/sessions.md) | Body, Required | Attributes of "Sessions" to be added. |

## Response Type

`Task`

## Example Usage

```csharp
string key = "key0";
string token = "token6";
Sessions body = new Sessions
{
};

try
{
    await sessionController.AddSessionsAsync(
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


# Get Sessions Socket

This is the route for WebSocket requests.  See the socket API reference for a description of WebSocket usage.

```csharp
GetSessionsSocketAsync(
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
    await sessionController.GetSessionsSocketAsync(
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


# Update Sessions by Id Session

```csharp
UpdateSessionsByIdSessionAsync(
    string idSession,
    string key,
    string token,
    Models.Sessions body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idSession` | `string` | Template, Required | idSession |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`Sessions`](../../doc/models/sessions.md) | Body, Required | Attributes of "Sessions" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idSession = "idSession4";
string key = "key0";
string token = "token6";
Sessions body = new Sessions
{
};

try
{
    await sessionController.UpdateSessionsByIdSessionAsync(
        idSession,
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


# Update Sessions Status by Id Session

```csharp
UpdateSessionsStatusByIdSessionAsync(
    string idSession,
    string key,
    string token,
    Models.SessionsStatus body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idSession` | `string` | Template, Required | idSession |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`SessionsStatus`](../../doc/models/sessions-status.md) | Body, Required | Attributes of "Sessions Status" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idSession = "idSession4";
string key = "key0";
string token = "token6";
SessionsStatus body = new SessionsStatus
{
};

try
{
    await sessionController.UpdateSessionsStatusByIdSessionAsync(
        idSession,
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

