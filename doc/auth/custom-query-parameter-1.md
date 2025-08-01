
# Custom Query Parameter



Documentation for accessing and setting credentials for api_token.

## Auth Credentials

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| token | `string` | - | `Token` | `Token` |



**Note:** Auth credentials can be set using `ApiTokenCredentials` in the client builder and accessed through `ApiTokenCredentials` method in the client instance.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```csharp
using Trello.Standard;
using Trello.Standard.Authentication;

TrelloClient client = new TrelloClient.Builder()
    .ApiTokenCredentials(
        new ApiTokenModel.Builder(
            "token"
        )
        .Build())
    .Build();
```


