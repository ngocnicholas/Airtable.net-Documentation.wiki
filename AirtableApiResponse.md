# AirtableApiResponse

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public abstract class AirtableApiResponse

The AirtableApiResponseexposes the following members.

## Constructors
'protected' because AirtableApiResponse is an abstract class

| Name | Description |
| --- | --- |
| AirtableApiResponse() | initializes the members of the base class when a derived class is instantiated. |
| AirtableApiResponse(AirtableApiException) | initializes the members of the base class when a derived class is instantiated. |

### Properties
| Name | Description |
| --- | --- |
| Success| gets or sets the result of the operation |
| AirtableApiError| gets or sets the exception caught, if any, in the operation |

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
