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
| Success| gets or sets he result of the operation |
| AirtableApiError| gets the exception caught, if any, in the operation |

--------------------------

# AirtableListRecordsResponseClass

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public class AirtableListRecordsResponse: AirtableApiResponse

The AirtableListRecordsResponse type exposes the following members.

## Constructor

| Name | Description |
| --- | --- |
| AirtableListRecordsResponse (AirtableApiException error) : base(error) | Initializes an instance of AirtableListRecordsResponse |
| AirtableListRecordsResponse (AirtableRecordList recordList) : base() | Initializes an instance of AirtableListRecordsResponse |

### Properties
| Name | Description |
| --- | --- |
| Records | gets the record list |
| Offset| gets the offset for the next call to ListRecords |

----------------------
