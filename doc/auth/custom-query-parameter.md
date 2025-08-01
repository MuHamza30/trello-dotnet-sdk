
# Custom Query Parameter



Documentation for accessing and setting credentials for api_key.

## Auth Credentials

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| key | `string` | - | `Key` | `Key` |



**Note:** Auth credentials can be set using `ApiKeyCredentials` in the client builder and accessed through `ApiKeyCredentials` method in the client instance.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```csharp
using Trello.Standard;
using Trello.Standard.Authentication;

TrelloClient client = new TrelloClient.Builder()
    .ApiKeyCredentials(
        new ApiKeyModel.Builder(
            "key"
        )
        .Build())
    .Build();
```


