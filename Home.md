Welcome to the AirtableApiClient wiki!

AirtableApiClient.dll Dynamic Link Library if the C# interface of [Airtable] API client.

It provides the namespace AritableApiClient which make available to the users the following classes.

1. [AirtableBase](#airtablebase-class)
2. [AirtableRecordList](#airtablerecordlist-class)
    1. [AirtableRecord](#airtablerecord-class)
        1. [AirtableAttachment](#airtableattachment-class)
            1. [Thumbnails](#thumbnails-class)
               1. [Thumbnail](#thumbnail-class)
        2. [Field](#field-class)
            1. [Sort](#sort-class)
                1. [SortDirection](#sortdirection-enum)
3. [AirtableApiException](#airtableapiexception-class)
    1. [AirtableUnrecognizedException](#airtableunrecognizedexception-class)
    2. [AirtableBadRequestException](#airtablebadrequestexception-class)
    3. [AirtableUnauthorizedException](#airtableunauthorizedexception-class)
    4. [AirtablePaymentRequiredException](#airtablepaymentrequiredexception-class)
    5. [AirtableForbiddenException](#airtableforbiddenexception-class)
    6. [AirtableNotFoundException](#airtablenotfoundexception-class)
    7. [AirtableRequestEntityTooLargeException](#airtablerequestentitytoolargeexception-class)
    8. [AirtableInvalidRequestException](#airtableinvalidrequestexception-class)
4. [AirtableApiResponse](#airtableapiresponse-class)
    1. [AirtableListRecordsResponse](#airtablelistrecordsresponse-class)
    2. [AirtableRetrieveRecordResponse](#airtableretrieverecordresponse-class)
    3. [AirtableCreateUpdateReplaceRecordResponse](#airtablecreateUpdatereplacerecordresponse-class)
    4. [AirtableDeleteRecordResponse](#airtabledeleterecordResponse-class)

[Airtable]: http://www.airtable.com

-----------------------------------------------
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

------------------
# AirtableRecordList Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public class AirtableRecordList

The AirtableRecordList type exposes the following members.

## Constructors
Default constructor

## Properties

| Name | Description |
| --- | --- |
| Offset | Gets the offset of record, if non-null, for the next page of the record lists. |
| Records | Gets the an array of Airtable records. |
| GetAttachmentField(string) | Gets a list of AirtableAttachment(s) of the field with a specific field name. |

---------------------------
# AirtableRecord Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public class AirtableRecord 

The AirtableRecord type exposes the following members.

## Constructors
Default constructor

## Properties

| Name | Description |
| --- | --- |
| Id| Gets the unique ID of the record.
| CreatedTime| Gets the created time of the record. |
| Fields | Gets a dictionary of <name, value> pairs representing all fields of this record. |

## Methods

| Name | Description |
| ---- | --- |
| GetField(string) | Gets a dictionary of <name, value> pair representing the fields of the record. |
| GetAttachmentField(string) | Gets a list of AirtableAttachment(s) of the field with a specific field name. |

------------------------------
# AirtableAttachment Class

## Syntax
public class AirtableAttachment

The AirtableAttachment type exposes the following members.

## Constructors
Default constructor

## Properties

| Name | Description |
| --- | --- |
| Id | Gets and Sets the unique ID of the attachment field |
| Url | Gets and sets the URL string of the attachment, e.g. "https://dl.airtable.com/foo.jpg" | 
| Filename | Gets and sets filename, e.g. "foo.jpg" |
| Size | Gets and sets the file size in bytes |
| Type | Gets and sets the file type, e.g. "image/jpeg" |
| Thumbnails | Gets and sets the large and small thumbnails of the attachment |

-----------------------------
# Thumbnails Class

## Syntax
public class Thumbnails

The Thumbnails type exposes the following members.

## Constructors
Default constructor

## Properties

| Name | Description |
| --- | --- |
| Small | Gets the small thumbnail of the attachment. |
| Large | Gets the large thumbnail of the attachment. | 

--------------
# Thumbnail Class

## Syntax
public class Thumbnail

The Thumbnail type exposes the following members.

## Constructors
Default constructor

## Properties

| Name | Description |
| --- | --- |
| Url | Gets the URL string of the thumbnail. |
| Width | Gets the width of the thumbnail. |
| Height | Gets the height of the thumbnail. |

---------------
# Field Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public class Field

The Field type exposes the following members.

## Constructors
Default constructor

## Properties

| Name | Description |
| --- | --- |
| FieldsCollection | Gets and sets a collection of <field-name, field-value> pairs | 

## Methods

| Name | Description |
| --- | --- |
| AddField | Add a <name, value> pair represent a field name and its value to the collection of fields. |

-------------------------------------
# Sort Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

The Sort type exposes the following members.

## Constructors
Default constructor

## Properties

| Name | Description |
| --- | --- |
| Field | Gets and sets the name of the field of which its values are to be sorted. |
| Direction | Gets and Sets the sorting direction. |

-------------------------------------
# SortDirection Enum

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public enum SortDirection

The SortDirection type exposes 2 members.

| Name | Description |
| --- | --- |
| Asc | Represents a sorting in ascending alphabet order of field values. | 
| Desc| Represents a sorting in Descending alphabet order of field values. |

------------------------------

# AirtableApiException Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public abstract class AirtableApiException : Exception

The AirtableApiException exposes the following members.

## Constructor
'protected' because AirtableApiException is an abstract class


| protected AirtableApiException(HttpStatusCode errorCode, string errorName, string errorMessage) : base($"{errorName} - {errorCode}: {errorMessage}") | initializes the members of the base class when a derived class is instantiated. |

## Properties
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

-----------------------------------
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

## Properties
| Name | Description |
| --- | --- |
| Success| gets the result of the operation |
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
| AirtableListRecordsResponse (AirtableApiException) | Initializes an instance of AirtableListRecordsResponse |
| AirtableListRecordsResponse (AirtableRecordList) | Initializes an instance of AirtableListRecordsResponse |

## Properties
| Name | Description |
| --- | --- |
| Records | gets the record list |
| Offset| gets the offset for the next page of the record list |

----------------------

# AirtableRetrieveRecordResponse Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public class AirtableRetrieveRecordResponse : AirtableApiResponse

The AirtableRetrieveRecordResponse type exposes the following members.

## Constructors

| Name | Description |
| --- | --- |
| AirtableRetrieveRecordResponse (AirtableApiException) | Initializes an instance of AirtableRetrieveRecordResponse |
| AirtableRetrieveRecordResponse (AirtableRecord) | Initializes an instance of AirtableRetrieveRecordResponse |

## Properties
| Name | Description |
| --- | --- |
| Record | gets the record retrieved |

----------------------

# AirtableCreateUpdateReplaceRecordResponse Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public class AirtableCreateUpdateReplaceRecordResponse : AirtableApiResponse

The AirtableCreateUpdateReplaceRecordResponse type exposes the following members.

## Constructors

| Name | Description |
| --- | --- |
| AirtableCreateUpdateReplaceRecordResponse (AirtableApiException) | Initializes an instance of AirtableCreateUpdateReplaceRecordResponse |
| AirtableCreateUpdateReplaceRecordResponse (AirtableRecord) | Initializes an instance of AirtableCreateUpdateReplaceRecordResponse |

## Properties
| Name | Description |
| --- | --- |
| Record | gets the record created, updated, or replaced in the operation |

---------------
# AirtableDeleteRecordResponse Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public class AirtableDeleteRecordResponse : AirtableApiResponse

The AirtableDeleteRecordResponse type exposes the following members.

## Constructors

| Name | Description |
| --- | --- |
| AirtableDeleteRecordResponse (AirtableApiException) | Initializes an instance of AirtableDeleteRecordResponse |
| AirtableCreateUpdateReplaceRecordResponse (bool, string) | Initializes an instance of AirtableDeleteRecordResponse  |

## Properties
| Name | Description |
| --- | --- |
| Deleted | gets the status of the record |
| Id | ID of the supposed deleted record |

-------------
[[Xception-Link|AirtableApiException]]






