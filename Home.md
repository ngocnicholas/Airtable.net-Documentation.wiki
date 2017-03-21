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
| public AirtableBase(string, baseId) | initializes a new instance of AirtableBase with a specific API key and a specific Base ID |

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

----------------
# AirtableApiException

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public abstract class AirtableApiException : Exception

The AirtableApiException exposes the following members.

## Constructor
'protected' because AirtableApiException is an abstract class

| Name | Description |
| --- | --- |
| protected AirtableApiException(HttpStatusCode errorCode, string errorName, string errorMessage) : base($"{errorName} - {errorCode}: {errorMessage}") | initializes the members of the base class when a derived class is instantiated. |

### Properties
| Name | Description |
| --- | --- |
| ErrorCode | gets or sets the error code of the exception |
| ErrorName | gets or sets the name of the error of the exception |
| ErrorMessage | gets or sets the error message of the exception |
--------------------------

# AirtableUnrecognizedException Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public class AirtableUnrecognizedException : AirtableApiException

The AirtableUnrecognizedException type exposes the following members.

## Constructor

| Name | Description |
| --- | --- |
| AirtableUnrecognizedException(HttpStatusCode statusCode) : base(statusCode, "Unrecognized Error", $"Airtable returned HTTP status code {statusCode}" | Initializes an instance of AirtableUnrecognizedException |

-------------------

# AirtableBadRequestException Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApi.dll

## Syntax
public AirtableBadRequestException : AirtableApiException

The AirtableBadRequestException type exposes the following members.

## Constructor

| Name | Description |
| --- | --- |
| AirtableBadRequestException(): base(HttpStatusCode.BadRequest, "Bad Request", "The request encoding is invalid; the request can't be parsed as a valid JSON.") | initializes a new instance of AirtableBadRequestException|

-------------------
# AirtableUnauthorizedException Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApi.dll

## Syntax
public AirtableUnauthorizedException: AirtableApiException

The AirtableUnauthorizedExceptiontype exposes the following members.

## Constructor

| Name | Description |
| --- | --- |
| AirtableUnauthorizedException(): base(HttpStatusCode.Unauthorized, "Unauthorized", "Accessing a protected resource without authorization or with invalid credentials.") | initializes a new instance of AirtableUnauthorizedException |

---------------

# AirtablePaymentRequiredException Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApi.dll

## Syntax
public AirtablePaymentRequiredException: AirtableApiException

The AirtablePaymentRequiredException exposes the following members.

## Constructor

| Name | Description |
| --- | --- |
| AirtablePaymentRequiredException() : base(HttpStatusCode.PaymentRequired, "Payment Required", "The account associated with the API key making requests hits a quota that can be increased by upgrading the [Airtable] account plan.") | Initializes an instance of AirtablePaymentRequiredException. |

------------------------------------

# AirtableForbiddenException Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public AirtableForbiddenException: AirtableApiException

The AirtableForbiddenException exposes the following members.

## Constructor

| Name | Description |
| --- | --- |
| AirtableForbiddenException() : base(HttpStatusCode.Forbidden, "Forbidden", "Accessing a protected resource with API credentials that don't have access to that resource.") | Initialized an instance of AirtableForbiddenException. |

-------------------

# AirtableNotFoundExceptionClass

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public AirtableNotFoundException: AirtableApiException

The AirtableNotFoundException exposes the following members.

## Constructor

| Name | Description |
| --- | --- |
| AirtableNotFoundException() : base(HttpStatusCode.NotFound, "Not Found", "Route or resource is not found. This error is returned when the request hits an undefined route, or if the resource doesn't exist (e.g. has been deleted).") | Initializes an instance of AirtableNotFoundException. |

--------------------

# AirtableRequestEntityTooLargeException Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public AirtableRequestEntityTooLargeException: AirtableApiException

The AirtableRequestEntityTooLargeException exposes the following members.

## Constructor

| Name | Description |
| --- | --- |
| AirtableRequestEntityTooLargeException() : base(HttpStatusCode.RequestEntityTooLarge, "Request Entity Too Large", "The request exceeded the maximum allowed payload size. You shouldn't encounter this under normal use.") | Initializes an instance of AirtableRequestEntityTooLargeException. |

------------------

# AirtableInvalidRequestExceptionClass

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public AirtableInvalidRequestException: AirtableApiException

The AirtableInvalidRequestException exposes the following members.

## Constructor

| Name | Description |
| --- | --- |
| AirtableInvalidRequestException() : base((HttpStatusCode)422, "Invalid Request", "The request data is invalid. This includes most of the base-specific validations. You will receive a detailed error message and code pointing to the exact issue.") | Initializes an instance of AirtableInvalidRequestException. |



