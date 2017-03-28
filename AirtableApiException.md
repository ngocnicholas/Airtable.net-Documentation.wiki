# AirtableApiException Class

Provides a astract base class for exceptions thrown by Airtable API client.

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

## Properties
| Name | Description |
| --- | --- |
| ErrorCode | gets or sets the error code of the exception |
| ErrorName | gets or sets the name of the error of the exception |
| ErrorMessage | gets or sets the error message of the exception |
--------------------------

# AirtableUnrecognizedException Class

Exception to be thrown when there is an Unrecognized Error and Airtable returned a HTTP status code.

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public class AirtableUnrecognizedException : AirtableApiException

The AirtableUnrecognizedException type exposes the following members.

## Constructor

| Name | Description |
| --- | --- |
| AirtableUnrecognizedException(HttpStatusCode statusCode) | Initializes an instance of AirtableUnrecognizedException. |

-------------------

# AirtableBadRequestException Class

Exception to be thrown when request encoding is invalid; the request can't be parsed as a valid JSON.

**Namespace:** AirtableApiClient

**Assembly:** AirtableApi.dll

## Syntax
public AirtableBadRequestException : AirtableApiException

The AirtableBadRequestException type exposes the following members.

## Constructor

| Name | Description |
| --- | --- |
| AirtableBadRequestException() | initializes a new instance of AirtableBadRequestException. |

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

# AirtableNotFoundException Class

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

# AirtableInvalidRequestException Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public AirtableInvalidRequestException: AirtableApiException

The AirtableInvalidRequestException exposes the following members.

## Constructor

| Name | Description |
| --- | --- |
| AirtableInvalidRequestException() : base((HttpStatusCode)422, "Invalid Request", "The request data is invalid. This includes most of the base-specific validations. You will receive a detailed error message and code pointing to the exact issue.") | Initializes an instance of AirtableInvalidRequestException. |

