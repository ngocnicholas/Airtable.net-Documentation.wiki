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
