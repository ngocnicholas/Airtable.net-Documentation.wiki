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

## Properties

## Methods
| Name | Description |
| --- | --- |
| ListRecords(string, string, IEnumerable<string>, string int?, int?, IEnumerable<Sort>, string) | Called to get a list of records in the table specified by 'tableName'| 
```
        public async Task<AirtableListRecordsResponse> ListRecords(
            string tableName,
            string offset = null,
            IEnumerable<string> fields = null,
            string filterByFormula = null,
            int? maxRecords = null,
            int? pageSize = null,
            IEnumerable<Sort> sort = null,
            string view = null)
```


[Airtable]: http://www.airtable.com

