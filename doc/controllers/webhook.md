# Webhook

https://trello.com/docs/api/webhook/index.html

```csharp
WebhookController webhookController = client.WebhookController;
```

## Class Name

`WebhookController`

## Methods

* [Add Webhooks](../../doc/controllers/webhook.md#add-webhooks)
* [Update Webhooks](../../doc/controllers/webhook.md#update-webhooks)
* [Delete Webhooks by Id Webhook](../../doc/controllers/webhook.md#delete-webhooks-by-id-webhook)
* [Get Webhooks by Id Webhook](../../doc/controllers/webhook.md#get-webhooks-by-id-webhook)
* [Update Webhooks by Id Webhook](../../doc/controllers/webhook.md#update-webhooks-by-id-webhook)
* [Update Webhooks Active by Id Webhook](../../doc/controllers/webhook.md#update-webhooks-active-by-id-webhook)
* [Update Webhooks Callback URL by Id Webhook](../../doc/controllers/webhook.md#update-webhooks-callback-url-by-id-webhook)
* [Update Webhooks Description by Id Webhook](../../doc/controllers/webhook.md#update-webhooks-description-by-id-webhook)
* [Update Webhooks Id Model by Id Webhook](../../doc/controllers/webhook.md#update-webhooks-id-model-by-id-webhook)
* [Get Webhooks by Id Webhook by Field](../../doc/controllers/webhook.md#get-webhooks-by-id-webhook-by-field)


# Add Webhooks

```csharp
AddWebhooksAsync(
    string key,
    string token,
    Models.Webhooks body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`Webhooks`](../../doc/models/webhooks.md) | Body, Required | Attributes of "Webhooks" to be added. |

## Response Type

`Task`

## Example Usage

```csharp
string key = "key0";
string token = "token6";
Webhooks body = new Webhooks
{
};

try
{
    await webhookController.AddWebhooksAsync(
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


# Update Webhooks

```csharp
UpdateWebhooksAsync(
    string key,
    string token,
    Models.Webhooks body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`Webhooks`](../../doc/models/webhooks.md) | Body, Required | Attributes of "Webhooks" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string key = "key0";
string token = "token6";
Webhooks body = new Webhooks
{
};

try
{
    await webhookController.UpdateWebhooksAsync(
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


# Delete Webhooks by Id Webhook

```csharp
DeleteWebhooksByIdWebhookAsync(
    string idWebhook,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idWebhook` | `string` | Template, Required | idWebhook |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idWebhook = "idWebhook0";
string key = "key0";
string token = "token6";
try
{
    await webhookController.DeleteWebhooksByIdWebhookAsync(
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


# Get Webhooks by Id Webhook

```csharp
GetWebhooksByIdWebhookAsync(
    string idWebhook,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idWebhook` | `string` | Template, Required | idWebhook |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idWebhook = "idWebhook0";
string key = "key0";
string token = "token6";
try
{
    await webhookController.GetWebhooksByIdWebhookAsync(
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


# Update Webhooks by Id Webhook

```csharp
UpdateWebhooksByIdWebhookAsync(
    string idWebhook,
    string key,
    string token,
    Models.Webhooks body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idWebhook` | `string` | Template, Required | idWebhook |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`Webhooks`](../../doc/models/webhooks.md) | Body, Required | Attributes of "Webhooks" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idWebhook = "idWebhook0";
string key = "key0";
string token = "token6";
Webhooks body = new Webhooks
{
};

try
{
    await webhookController.UpdateWebhooksByIdWebhookAsync(
        idWebhook,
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


# Update Webhooks Active by Id Webhook

```csharp
UpdateWebhooksActiveByIdWebhookAsync(
    string idWebhook,
    string key,
    string token,
    Models.WebhooksActive body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idWebhook` | `string` | Template, Required | idWebhook |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`WebhooksActive`](../../doc/models/webhooks-active.md) | Body, Required | Attributes of "Webhooks Active" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idWebhook = "idWebhook0";
string key = "key0";
string token = "token6";
WebhooksActive body = new WebhooksActive
{
};

try
{
    await webhookController.UpdateWebhooksActiveByIdWebhookAsync(
        idWebhook,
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


# Update Webhooks Callback URL by Id Webhook

```csharp
UpdateWebhooksCallbackURLByIdWebhookAsync(
    string idWebhook,
    string key,
    string token,
    Models.WebhooksCallbackURL body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idWebhook` | `string` | Template, Required | idWebhook |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`WebhooksCallbackURL`](../../doc/models/webhooks-callback-url.md) | Body, Required | Attributes of "Webhooks Callback Url" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idWebhook = "idWebhook0";
string key = "key0";
string token = "token6";
WebhooksCallbackURL body = new WebhooksCallbackURL
{
};

try
{
    await webhookController.UpdateWebhooksCallbackURLByIdWebhookAsync(
        idWebhook,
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


# Update Webhooks Description by Id Webhook

```csharp
UpdateWebhooksDescriptionByIdWebhookAsync(
    string idWebhook,
    string key,
    string token,
    Models.WebhooksDescription body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idWebhook` | `string` | Template, Required | idWebhook |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`WebhooksDescription`](../../doc/models/webhooks-description.md) | Body, Required | Attributes of "Webhooks Description" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idWebhook = "idWebhook0";
string key = "key0";
string token = "token6";
WebhooksDescription body = new WebhooksDescription
{
};

try
{
    await webhookController.UpdateWebhooksDescriptionByIdWebhookAsync(
        idWebhook,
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


# Update Webhooks Id Model by Id Webhook

```csharp
UpdateWebhooksIdModelByIdWebhookAsync(
    string idWebhook,
    string key,
    string token,
    Models.WebhooksIdModel body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idWebhook` | `string` | Template, Required | idWebhook |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`WebhooksIdModel`](../../doc/models/webhooks-id-model.md) | Body, Required | Attributes of "Webhooks Id Model" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idWebhook = "idWebhook0";
string key = "key0";
string token = "token6";
WebhooksIdModel body = new WebhooksIdModel
{
};

try
{
    await webhookController.UpdateWebhooksIdModelByIdWebhookAsync(
        idWebhook,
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


# Get Webhooks by Id Webhook by Field

:information_source: **Note** This endpoint does not require authentication.

```csharp
GetWebhooksByIdWebhookByFieldAsync(
    string idWebhook,
    string field,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idWebhook` | `string` | Template, Required | idWebhook |
| `field` | `string` | Template, Required | field |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idWebhook = "idWebhook0";
string field = "field6";
string key = "key0";
string token = "token6";
try
{
    await webhookController.GetWebhooksByIdWebhookByFieldAsync(
        idWebhook,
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

