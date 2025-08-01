# Token

https://trello.com/docs/api/token/index.html

```csharp
TokenController tokenController = client.TokenController;
```

## Class Name

`TokenController`

## Methods

* [Delete Tokens by Token](../../doc/controllers/token.md#delete-tokens-by-token)
* [Get Tokens by Token](../../doc/controllers/token.md#get-tokens-by-token)
* [Get Tokens Member by Token](../../doc/controllers/token.md#get-tokens-member-by-token)
* [Get Tokens Member by Token by Field](../../doc/controllers/token.md#get-tokens-member-by-token-by-field)
* [Get Tokens Webhooks by Token](../../doc/controllers/token.md#get-tokens-webhooks-by-token)
* [Add Tokens Webhooks by Token](../../doc/controllers/token.md#add-tokens-webhooks-by-token)
* [Update Tokens Webhooks by Token](../../doc/controllers/token.md#update-tokens-webhooks-by-token)
* [Delete Tokens Webhooks by Token by Id Webhook](../../doc/controllers/token.md#delete-tokens-webhooks-by-token-by-id-webhook)
* [Get Tokens Webhooks by Token by Id Webhook](../../doc/controllers/token.md#get-tokens-webhooks-by-token-by-id-webhook)
* [Get Tokens by Token by Field](../../doc/controllers/token.md#get-tokens-by-token-by-field)


# Delete Tokens by Token

```csharp
DeleteTokensByTokenAsync(
    string tokenTemplate,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tokenTemplate` | `string` | Template, Required | token |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string tokenTemplate = "tokenTemplate2";
string key = "key0";
string token = "token6";
try
{
    await tokenController.DeleteTokensByTokenAsync(
        tokenTemplate,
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


# Get Tokens by Token

```csharp
GetTokensByTokenAsync(
    string tokenTemplate,
    string key,
    string token,
    string fields = "all",
    string webhooks = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tokenTemplate` | `string` | Template, Required | token |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `fields` | `string` | Query, Optional | all or a comma-separated list of: dateCreated, dateExpires, idMember, identifier or permissions<br><br>**Default**: `"all"` |
| `webhooks` | `string` | Query, Optional | true or false |

## Response Type

`Task`

## Example Usage

```csharp
string tokenTemplate = "tokenTemplate2";
string key = "key0";
string token = "token6";
string fields = "all";
try
{
    await tokenController.GetTokensByTokenAsync(
        tokenTemplate,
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


# Get Tokens Member by Token

```csharp
GetTokensMemberByTokenAsync(
    string tokenTemplate,
    string key,
    string token,
    string fields = "all")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tokenTemplate` | `string` | Template, Required | token |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `fields` | `string` | Query, Optional | all or a comma-separated list of: avatarHash, avatarSource, bio, bioData, confirmed, email, fullName, gravatarHash, idBoards, idBoardsPinned, idOrganizations, idPremOrgsAdmin, initials, loginTypes, memberType, oneTimeMessagesDismissed, prefs, premiumFeatures, products, status, status, trophies, uploadedAvatarHash, url or username<br><br>**Default**: `"all"` |

## Response Type

`Task`

## Example Usage

```csharp
string tokenTemplate = "tokenTemplate2";
string key = "key0";
string token = "token6";
string fields = "all";
try
{
    await tokenController.GetTokensMemberByTokenAsync(
        tokenTemplate,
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


# Get Tokens Member by Token by Field

```csharp
GetTokensMemberByTokenByFieldAsync(
    string tokenTemplate,
    string field,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tokenTemplate` | `string` | Template, Required | token |
| `field` | `string` | Template, Required | field |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string tokenTemplate = "tokenTemplate2";
string field = "field6";
string key = "key0";
string token = "token6";
try
{
    await tokenController.GetTokensMemberByTokenByFieldAsync(
        tokenTemplate,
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


# Get Tokens Webhooks by Token

```csharp
GetTokensWebhooksByTokenAsync(
    string tokenTemplate,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tokenTemplate` | `string` | Template, Required | token |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string tokenTemplate = "tokenTemplate2";
string key = "key0";
string token = "token6";
try
{
    await tokenController.GetTokensWebhooksByTokenAsync(
        tokenTemplate,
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


# Add Tokens Webhooks by Token

```csharp
AddTokensWebhooksByTokenAsync(
    string tokenTemplate,
    string key,
    string token,
    Models.TokensWebhooks body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tokenTemplate` | `string` | Template, Required | token |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`TokensWebhooks`](../../doc/models/tokens-webhooks.md) | Body, Required | Attributes of "Tokens Webhooks" to be added. |

## Response Type

`Task`

## Example Usage

```csharp
string tokenTemplate = "tokenTemplate2";
string key = "key0";
string token = "token6";
TokensWebhooks body = new TokensWebhooks
{
};

try
{
    await tokenController.AddTokensWebhooksByTokenAsync(
        tokenTemplate,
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


# Update Tokens Webhooks by Token

```csharp
UpdateTokensWebhooksByTokenAsync(
    string tokenTemplate,
    string key,
    string token,
    Models.TokensWebhooks body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tokenTemplate` | `string` | Template, Required | token |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`TokensWebhooks`](../../doc/models/tokens-webhooks.md) | Body, Required | Attributes of "Tokens Webhooks" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string tokenTemplate = "tokenTemplate2";
string key = "key0";
string token = "token6";
TokensWebhooks body = new TokensWebhooks
{
};

try
{
    await tokenController.UpdateTokensWebhooksByTokenAsync(
        tokenTemplate,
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


# Delete Tokens Webhooks by Token by Id Webhook

```csharp
DeleteTokensWebhooksByTokenByIdWebhookAsync(
    string tokenTemplate,
    string idWebhook,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tokenTemplate` | `string` | Template, Required | token |
| `idWebhook` | `string` | Template, Required | idWebhook |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string tokenTemplate = "tokenTemplate2";
string idWebhook = "idWebhook0";
string key = "key0";
string token = "token6";
try
{
    await tokenController.DeleteTokensWebhooksByTokenByIdWebhookAsync(
        tokenTemplate,
        idWebhook,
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


# Get Tokens Webhooks by Token by Id Webhook

```csharp
GetTokensWebhooksByTokenByIdWebhookAsync(
    string tokenTemplate,
    string idWebhook,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tokenTemplate` | `string` | Template, Required | token |
| `idWebhook` | `string` | Template, Required | idWebhook |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string tokenTemplate = "tokenTemplate2";
string idWebhook = "idWebhook0";
string key = "key0";
string token = "token6";
try
{
    await tokenController.GetTokensWebhooksByTokenByIdWebhookAsync(
        tokenTemplate,
        idWebhook,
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


# Get Tokens by Token by Field

:information_source: **Note** This endpoint does not require authentication.

```csharp
GetTokensByTokenByFieldAsync(
    string tokenTemplate,
    string field,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tokenTemplate` | `string` | Template, Required | token |
| `field` | `string` | Template, Required | field |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string tokenTemplate = "tokenTemplate2";
string field = "field6";
string key = "key0";
string token = "token6";
try
{
    await tokenController.GetTokensByTokenByFieldAsync(
        tokenTemplate,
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

