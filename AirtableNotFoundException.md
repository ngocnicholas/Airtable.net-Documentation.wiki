# AirtableNotFoundException Class

Error returned when when the request hits an undefined route, or if the resource doesn't exist (e.g. has been deleted).

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public AirtableNotFoundException: AirtableApiException

The AirtableNotFoundException exposes the following members.

## Constructor

| Name | Description |
| --- | --- |
| AirtableNotFoundException() | Initializes an instance of AirtableNotFoundException. |

--------------------

# AirtableRequestEntityTooLargeException Class

Error returned when the request exceeded the maximum allowed payload size. You shouldn't encounter this under normal use.
 
**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public AirtableRequestEntityTooLargeException: AirtableApiException

The AirtableRequestEntityTooLargeException exposes the following members.

## Constructor

| Name | Description |
| --- | --- |
| AirtableRequestEntityTooLargeException() | Initializes an instance of AirtableRequestEntityTooLargeException. |

------------------

# AirtableInvalidRequestException Class

Error returned when the request data is invalid. This includes most of the base-specific validations. You will receive a detailed error message and code pointing to the exact issue.

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public AirtableInvalidRequestException: AirtableApiException

The AirtableInvalidRequestException exposes the following members.

## Constructor

| Name | Description |
| --- | --- |
| AirtableInvalidRequestException() | Initializes an instance of AirtableInvalidRequestException. |

