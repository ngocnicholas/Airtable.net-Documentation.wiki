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
                1. [SortDirection](#sortDirection-enum)
3. [AirtableApiException](AirtableApiException)
    1. [AirtableUnrecognizedException](AirtableUnrecognizedException)
    2. [AirtableBadRequestException](AirtableBadRequestException)
    3. [AirtableUnauthorizedException](AirtableUnauthorizedException)
    4. [AirtablePaymentRequiredException](AirtablePaymentRequiredException)
    5. [AirtableForbiddenException](AirtableForbiddenException)
    6. [AirtableNotFoundException](AirtableNotFoundException)
    7. [AirtableRequestEntityTooLargeException](AirtableRequestEntityTooLargeException)
    8. [AirtableInvalidRequestException](AirtableInvalidRequestException)
4. [AirtableApiResponse](AirtableApiResponse)
    1. [AirtableListRecordsResponse](AirtableListRecordsResponse)
    2. [AirtableRetrieveRecordResponse](AirtableRetrieveRecordResponse)
    3. [AirtableCreateUpdateReplaceRecordResponse](AirtableCreateUpdateReplaceRecordResponse)
    4. [AirtableDeleteRecordResponse](AirtableDeleteRecordResponse)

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
