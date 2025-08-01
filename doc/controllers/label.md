# Label

https://trello.com/docs/api/label/index.html

```csharp
LabelController labelController = client.LabelController;
```

## Class Name

`LabelController`

## Methods

* [Add Labels](../../doc/controllers/label.md#add-labels)
* [Delete Labels by Id Label](../../doc/controllers/label.md#delete-labels-by-id-label)
* [Get Labels by Id Label](../../doc/controllers/label.md#get-labels-by-id-label)
* [Update Labels by Id Label](../../doc/controllers/label.md#update-labels-by-id-label)
* [Get Labels Board by Id Label](../../doc/controllers/label.md#get-labels-board-by-id-label)
* [Get Labels Board by Id Label by Field](../../doc/controllers/label.md#get-labels-board-by-id-label-by-field)
* [Update Labels Color by Id Label](../../doc/controllers/label.md#update-labels-color-by-id-label)
* [Update Labels Name by Id Label](../../doc/controllers/label.md#update-labels-name-by-id-label)


# Add Labels

```csharp
AddLabelsAsync(
    string key,
    string token,
    Models.Labels body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`Labels`](../../doc/models/labels.md) | Body, Required | Attributes of "Labels" to be added. |

## Response Type

`Task`

## Example Usage

```csharp
string key = "key0";
string token = "token6";
Labels body = new Labels
{
};

try
{
    await labelController.AddLabelsAsync(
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


# Delete Labels by Id Label

```csharp
DeleteLabelsByIdLabelAsync(
    string idLabel,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idLabel` | `string` | Template, Required | idLabel |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idLabel = "idLabel8";
string key = "key0";
string token = "token6";
try
{
    await labelController.DeleteLabelsByIdLabelAsync(
        idLabel,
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


# Get Labels by Id Label

```csharp
GetLabelsByIdLabelAsync(
    string idLabel,
    string key,
    string token,
    string fields = "all")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idLabel` | `string` | Template, Required | idLabel |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `fields` | `string` | Query, Optional | all or a comma-separated list of: color, idBoard, name or uses<br><br>**Default**: `"all"` |

## Response Type

`Task`

## Example Usage

```csharp
string idLabel = "idLabel8";
string key = "key0";
string token = "token6";
string fields = "all";
try
{
    await labelController.GetLabelsByIdLabelAsync(
        idLabel,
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


# Update Labels by Id Label

```csharp
UpdateLabelsByIdLabelAsync(
    string idLabel,
    string key,
    string token,
    Models.Labels body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idLabel` | `string` | Template, Required | idLabel |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`Labels`](../../doc/models/labels.md) | Body, Required | Attributes of "Labels" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idLabel = "idLabel8";
string key = "key0";
string token = "token6";
Labels body = new Labels
{
};

try
{
    await labelController.UpdateLabelsByIdLabelAsync(
        idLabel,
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


# Get Labels Board by Id Label

```csharp
GetLabelsBoardByIdLabelAsync(
    string idLabel,
    string key,
    string token,
    string fields = "all")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idLabel` | `string` | Template, Required | idLabel |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `fields` | `string` | Query, Optional | all or a comma-separated list of: closed, dateLastActivity, dateLastView, desc, descData, idOrganization, invitations, invited, labelNames, memberships, name, pinned, powerUps, prefs, shortLink, shortUrl, starred, subscribed or url<br><br>**Default**: `"all"` |

## Response Type

`Task`

## Example Usage

```csharp
string idLabel = "idLabel8";
string key = "key0";
string token = "token6";
string fields = "all";
try
{
    await labelController.GetLabelsBoardByIdLabelAsync(
        idLabel,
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


# Get Labels Board by Id Label by Field

```csharp
GetLabelsBoardByIdLabelByFieldAsync(
    string idLabel,
    string field,
    string key,
    string token)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idLabel` | `string` | Template, Required | idLabel |
| `field` | `string` | Template, Required | field |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |

## Response Type

`Task`

## Example Usage

```csharp
string idLabel = "idLabel8";
string field = "field6";
string key = "key0";
string token = "token6";
try
{
    await labelController.GetLabelsBoardByIdLabelByFieldAsync(
        idLabel,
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


# Update Labels Color by Id Label

```csharp
UpdateLabelsColorByIdLabelAsync(
    string idLabel,
    string key,
    string token,
    Models.LabelsColor body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idLabel` | `string` | Template, Required | idLabel |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`LabelsColor`](../../doc/models/labels-color.md) | Body, Required | Attributes of "Labels Color" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idLabel = "idLabel8";
string key = "key0";
string token = "token6";
LabelsColor body = new LabelsColor
{
};

try
{
    await labelController.UpdateLabelsColorByIdLabelAsync(
        idLabel,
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


# Update Labels Name by Id Label

```csharp
UpdateLabelsNameByIdLabelAsync(
    string idLabel,
    string key,
    string token,
    Models.LabelsName body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idLabel` | `string` | Template, Required | idLabel |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`LabelsName`](../../doc/models/labels-name.md) | Body, Required | Attributes of "Labels Name" to be updated. |

## Response Type

`Task`

## Example Usage

```csharp
string idLabel = "idLabel8";
string key = "key0";
string token = "token6";
LabelsName body = new LabelsName
{
};

try
{
    await labelController.UpdateLabelsNameByIdLabelAsync(
        idLabel,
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

