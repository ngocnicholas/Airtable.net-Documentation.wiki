Welcome to the AirtableAPIClient wiki!

AirtableAPIClient is the C# interface of [Airtable] API Client.

# AirtableBase Class

Implements all the capabilities of [Airtable] API client.

Syntax
public class AirtableBase : IDisposable

The AirtableBase type exposes the following members.

## Constructor

| Name | Description |
| --- | --- |
| AirtableBase(string, baseId) | initializes a new instance of AirtableBase with a specific API key and a specific Base ID |

## Methods
| Name | Description |
| --- | --- |
| [ListRecords(string, string, IEnumerable<string>, string int?, int?, IEnumerable<Sort>, string) ](https://github.com/ngocnicholas/AirtableAPIClientWiki/wiki/AirtbleBase.ListRecords) | Get a list pf records in a specific table. |
| [ListRecords](https://github.com/ngocnicholas/AirtableAPIClientWiki/wiki/AirtbleBase.ListRecords) | xxx |
| RetrieveRecord(string, string) | retrieve a record with the specified id from the specified table. |
| CreateRecord(string, Fields, bool) | Create a record in a specific table |
| UpdateRecord(string, Fields, string, typeCast) | Update a record with a specific ID in a specific table |
| ReplaceRecord(string, Fields, string, typeCast) | Replace a record with a specific ID in a specific table |
| DeleteRecord(string, string) | Delete a record with a specific ID in a specific table |
| Dispose() | Dispose resource used by class |


[Airtable]: http://www.airtable.com

