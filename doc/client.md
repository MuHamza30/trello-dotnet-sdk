
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| Timeout | `TimeSpan` | Http client timeout.<br>*Default*: `TimeSpan.FromSeconds(100)` |
| HttpClientConfiguration | [`Action<HttpClientConfiguration.Builder>`](../doc/http-client-configuration-builder.md) | Action delegate that configures the HTTP client by using the HttpClientConfiguration.Builder for customizing API call settings.<br>*Default*: `new HttpClient()` |
| ApiKeyCredentials | [`ApiKeyCredentials`](auth/custom-query-parameter.md) | The Credentials Setter for Custom Query Parameter |
| ApiTokenCredentials | [`ApiTokenCredentials`](auth/custom-query-parameter-1.md) | The Credentials Setter for Custom Query Parameter |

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

## TrelloClient Class

The gateway for the SDK. This class acts as a factory for the Controllers and also holds the configuration of the SDK.

### Controllers

| Name | Description |
|  --- | --- |
| ActionController | Gets ActionController controller. |
| BatchController | Gets BatchController controller. |
| BoardController | Gets BoardController controller. |
| CardController | Gets CardController controller. |
| ChecklistController | Gets ChecklistController controller. |
| LabelController | Gets LabelController controller. |
| ListController | Gets ListController controller. |
| MemberController | Gets MemberController controller. |
| NotificationController | Gets NotificationController controller. |
| OrganizationController | Gets OrganizationController controller. |
| SearchController | Gets SearchController controller. |
| SessionController | Gets SessionController controller. |
| TokenController | Gets TokenController controller. |
| TypeController | Gets TypeController controller. |
| WebhookController | Gets WebhookController controller. |

### Properties

| Name | Description | Type |
|  --- | --- | --- |
| HttpClientConfiguration | Gets the configuration of the Http Client associated with this client. | [`IHttpClientConfiguration`](../doc/http-client-configuration.md) |
| Timeout | Http client timeout. | `TimeSpan` |
| Environment | Current API environment. | `Environment` |
| ApiKeyCredentials | Gets the credentials to use with ApiKey. | [`IApiKeyCredentials`](auth/custom-query-parameter.md) |
| ApiTokenCredentials | Gets the credentials to use with ApiToken. | [`IApiTokenCredentials`](auth/custom-query-parameter-1.md) |

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `GetBaseUri(Server alias = Server.Default)` | Gets the URL for a particular alias in the current environment and appends it with template parameters. | `string` |
| `ToBuilder()` | Creates an object of the TrelloClient using the values provided for the builder. | `Builder` |

## TrelloClient Builder Class

Class to build instances of TrelloClient.

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `HttpClientConfiguration(Action<`[`HttpClientConfiguration.Builder`](../doc/http-client-configuration-builder.md)`> action)` | Gets the configuration of the Http Client associated with this client. | `Builder` |
| `Timeout(TimeSpan timeout)` | Http client timeout. | `Builder` |
| `Environment(Environment environment)` | Current API environment. | `Builder` |
| `ApiKeyCredentials(Action<ApiKeyModel.Builder> action)` | Sets credentials for ApiKey. | `Builder` |
| `ApiTokenCredentials(Action<ApiTokenModel.Builder> action)` | Sets credentials for ApiToken. | `Builder` |

