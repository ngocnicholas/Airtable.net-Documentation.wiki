Welcome to the AirtableAPIClient wiki!

AirtableAPIClient is the C# interface of [Airtable] API Client.

# AirtableBase Class

Implements all the capabilities of [Airtable] API client.

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public class AirtableBase : IDisposable

The AirtableBase type exposes the following members.

## Constructor

| Name | Description |
| --- | --- |
| AirtableBase(string, baseId) | initializes a new instance of AirtableBase with a specific API key and a specific Base ID |

## Methods
| Name | Description |
| --- | --- |
| [ListRecords(string, string, IEnumerable<string>, string int?, int?, IEnumerable<Sort>, string) ](https://github.com/ngocnicholas/AirtableAPIClientWiki/wiki/ListRecords) | Get a list pf records in a specific table as an asynchronous operation. |
| [RetrieveRecord(string, string)](https://github.com/ngocnicholas/AirtableAPIClientWiki/wiki/RetrieveRecord) | Retrieve a record with a specific id from a specific table as an asynchronous operation. |
| [CreateRecord(string, Fields, bool)](https://github.com/ngocnicholas/AirtableAPIClientWiki/wiki/CreateRecord) | Create a record in a specific table using information provided by caller as an asynchronous operation.|
| [UpdateRecord(string, Fields, string, bool)](https://github.com/ngocnicholas/AirtableAPIClientWiki/wiki/UpdateRecord) | Update a record with a specific ID in a specific table as an asynchronous operation. |
| [ReplaceRecord(string, Fields, string, bool)](https://github.com/ngocnicholas/AirtableAPIClientWiki/wiki/ReplaceRecord) | Replace a record with a specific ID in a specific table as an asynchronous operation. |
| [DeleteRecord(string, string)](https://github.com/ngocnicholas/AirtableAPIClientWiki/wiki/DeleteRecord) | Delete a record with a specific ID in a specific table as an asynchronous operation. |
| [Dispose()](https://github.com/ngocnicholas/AirtableAPIClientWiki/wiki/Dispose) | Releases the unmanaged resources and disposes of the managed resources used by the class|

[Airtable]: http://www.airtable.com


# AirtableUnrecognizedException Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
```
public class AirtableUnrecognizedException : AirtableApiException

```

# AirtableBadRequestException Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApi.dll

## Syntax
```
public AirtableBadRequestException() : base(HttpStatusCode.BadRequest, "Bad Request", "The request encoding is invalid; the request can't be parsed as a valid JSON.")

```

# AirtablePaymentRequiredException Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApi.dll

## Syntax
```
public AirtablePaymentRequiredException() : base(HttpStatusCode.PaymentRequired, "Payment Required", "The account associated with the API key making requests hits a quota that can be increased by upgrading the Airtable account plan.")
{
}

```

# AirtableForbiddenException Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
```
public AirtableForbiddenException() : base(HttpStatusCode.Forbidden, "Forbidden", "Accessing a protected resource with API credentials that don't have access to that resource.")
{
}
```


