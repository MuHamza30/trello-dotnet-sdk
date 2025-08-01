
# Getting Started with Trello

## Introduction

This document describes the REST API of Trello as published by Trello.com.

- <a href='https://trello.com/docs/index.html' target='_blank'>Official Documentation</a>
- <a href='https://trello.com/docs/api' target='_blank'>The HTML pages that were scraped in order to generate this specification.</a>

Find out more here: [https://developers.trello.com](https://developers.trello.com)

## Install the Package

If you are building with .NET CLI tools then you can also use the following command:

```bash
dotnet add package TrelloSDK --version 1.0.0
```

You can also view the package at:
https://www.nuget.org/packages/TrelloSDK/1.0.0

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/MuHamza30/trello-dotnet-sdk/tree/1.0.0/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| Timeout | `TimeSpan` | Http client timeout.<br>*Default*: `TimeSpan.FromSeconds(100)` |
| HttpClientConfiguration | [`Action<HttpClientConfiguration.Builder>`](https://www.github.com/MuHamza30/trello-dotnet-sdk/tree/1.0.0/doc/http-client-configuration-builder.md) | Action delegate that configures the HTTP client by using the HttpClientConfiguration.Builder for customizing API call settings.<br>*Default*: `new HttpClient()` |
| ApiKeyCredentials | [`ApiKeyCredentials`](https://www.github.com/MuHamza30/trello-dotnet-sdk/tree/1.0.0/doc/auth/custom-query-parameter.md) | The Credentials Setter for Custom Query Parameter |
| ApiTokenCredentials | [`ApiTokenCredentials`](https://www.github.com/MuHamza30/trello-dotnet-sdk/tree/1.0.0/doc/auth/custom-query-parameter-1.md) | The Credentials Setter for Custom Query Parameter |

The API client can be initialized as follows:

```csharp
using Trello.Standard;
using Trello.Standard.Authentication;

TrelloClient client = new TrelloClient.Builder()
    .ApiKeyCredentials(
        new ApiKeyModel.Builder(
            "key"
        )
        .Build())
    .ApiTokenCredentials(
        new ApiTokenModel.Builder(
            "token"
        )
        .Build())
    .Build();
```

## Authorization

This API uses the following authentication schemes.

* [`api_key (Custom Query Parameter)`](https://www.github.com/MuHamza30/trello-dotnet-sdk/tree/1.0.0/doc/auth/custom-query-parameter.md)
* [`api_token (Custom Query Parameter)`](https://www.github.com/MuHamza30/trello-dotnet-sdk/tree/1.0.0/doc/auth/custom-query-parameter-1.md)

## List of APIs

* [Action](https://www.github.com/MuHamza30/trello-dotnet-sdk/tree/1.0.0/doc/controllers/action.md)
* [Batch](https://www.github.com/MuHamza30/trello-dotnet-sdk/tree/1.0.0/doc/controllers/batch.md)
* [Board](https://www.github.com/MuHamza30/trello-dotnet-sdk/tree/1.0.0/doc/controllers/board.md)
* [Card](https://www.github.com/MuHamza30/trello-dotnet-sdk/tree/1.0.0/doc/controllers/card.md)
* [Checklist](https://www.github.com/MuHamza30/trello-dotnet-sdk/tree/1.0.0/doc/controllers/checklist.md)
* [Label](https://www.github.com/MuHamza30/trello-dotnet-sdk/tree/1.0.0/doc/controllers/label.md)
* [List](https://www.github.com/MuHamza30/trello-dotnet-sdk/tree/1.0.0/doc/controllers/list.md)
* [Member](https://www.github.com/MuHamza30/trello-dotnet-sdk/tree/1.0.0/doc/controllers/member.md)
* [Notification](https://www.github.com/MuHamza30/trello-dotnet-sdk/tree/1.0.0/doc/controllers/notification.md)
* [Organization](https://www.github.com/MuHamza30/trello-dotnet-sdk/tree/1.0.0/doc/controllers/organization.md)
* [Search](https://www.github.com/MuHamza30/trello-dotnet-sdk/tree/1.0.0/doc/controllers/search.md)
* [Session](https://www.github.com/MuHamza30/trello-dotnet-sdk/tree/1.0.0/doc/controllers/session.md)
* [Token](https://www.github.com/MuHamza30/trello-dotnet-sdk/tree/1.0.0/doc/controllers/token.md)
* [Type](https://www.github.com/MuHamza30/trello-dotnet-sdk/tree/1.0.0/doc/controllers/type.md)
* [Webhook](https://www.github.com/MuHamza30/trello-dotnet-sdk/tree/1.0.0/doc/controllers/webhook.md)

## SDK Infrastructure

### Configuration

* [HttpClientConfiguration](https://www.github.com/MuHamza30/trello-dotnet-sdk/tree/1.0.0/doc/http-client-configuration.md)
* [HttpClientConfigurationBuilder](https://www.github.com/MuHamza30/trello-dotnet-sdk/tree/1.0.0/doc/http-client-configuration-builder.md)
* [ProxyConfigurationBuilder](https://www.github.com/MuHamza30/trello-dotnet-sdk/tree/1.0.0/doc/proxy-configuration-builder.md)

### HTTP

* [HttpCallback](https://www.github.com/MuHamza30/trello-dotnet-sdk/tree/1.0.0/doc/http-callback.md)
* [HttpContext](https://www.github.com/MuHamza30/trello-dotnet-sdk/tree/1.0.0/doc/http-context.md)
* [HttpRequest](https://www.github.com/MuHamza30/trello-dotnet-sdk/tree/1.0.0/doc/http-request.md)
* [HttpResponse](https://www.github.com/MuHamza30/trello-dotnet-sdk/tree/1.0.0/doc/http-response.md)
* [HttpStringResponse](https://www.github.com/MuHamza30/trello-dotnet-sdk/tree/1.0.0/doc/http-string-response.md)

### Utilities

* [ApiException](https://www.github.com/MuHamza30/trello-dotnet-sdk/tree/1.0.0/doc/api-exception.md)
* [ApiHelper](https://www.github.com/MuHamza30/trello-dotnet-sdk/tree/1.0.0/doc/api-helper.md)

