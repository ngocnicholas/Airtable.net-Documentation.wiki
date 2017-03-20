# AirtableBase.RetrieveRecord Method(string, string)

Retrieve a record with a specific ID from a specific table as an asynchronous operation.

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
```
        public async Task<AirtableRetrieveRecordResponse> RetrieveRecord(
            string tableName,
            string id)

```

## Parameters
### tableName
    Type: string   
    Name of the table of which the record to be retrieved from

### id
    Type: string
    ID of the record to be retrieved.

### Return Value
The task object representing the asynchronous operation.

## Remarks
This operation will not block. The returned task object will complete once the entire response including content is read.

