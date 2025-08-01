# Type

https://trello.com/docs/api/type/index.html

```csharp
TypeController typeController = client.TypeController;
```

## Class Name

`TypeController`


# Get Types by Id

```csharp
GetTypesByIdAsync(
    string id,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | id |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string id = "id0";
string key = "key0";
string token = "token6";
try
{
    await typeController.GetTypesByIdAsync(
        id,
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

