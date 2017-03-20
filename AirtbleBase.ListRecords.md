# AirtableBase.ListRecords Method(string, string, IEnumerable<string>, string, int?, int?, IEnumerable<Sort>, string)

Get a list of records in a specific table. Start the listing at a specific offset. Specify what fields should be included in the record together with a specific filter formula, the number of records per page. Specify how the record list should be sorted and from which view of the table.

## Syntax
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

## Parameters
### tableName
    Type: string   
    Specifies the name of the table

### offset
    Type: string
    offset into the table where the record listing starts

### fields

### filterByFormula

### maxRecords

### pageSize

### sort

### view

    

