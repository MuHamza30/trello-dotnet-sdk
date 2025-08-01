# Batch

https://trello.com/docs/api/batch/index.html

```csharp
BatchController batchController = client.BatchController;
```

## Class Name

`BatchController`


# Get Batch

:information_source: **Note** This endpoint does not require authentication.

```csharp
GetBatchAsync(
    string urls,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `urls` | `string` | Query, Required | list of API v1 GET routes, not including the version prefix |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string urls = "urls8";
string key = "key0";
string token = "token6";
try
{
    await batchController.GetBatchAsync(
        urls,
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

