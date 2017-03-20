# AirtableBase.ReplaceRecord Method(string, Fields, string, bool)

Replace a record with a specific ID in a specific table using provided information as an asynchronous operation.

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
```
        public async Task<AirtableCreateUpdateReplaceRecordResponse> ReplaceRecord(
            string tableName,
            Fields fields,
            string id,
            bool typeCast = true)

```

## Parameters
### tableName
    Type: string   
    Name of the table where the record will be replaced with information provided by caller.

### fields
    Type: Fields

### id
    ID of the record to be replaced.
    
### typeCast
    Type: bool
    Enable/Disable automatic data conversion. Default to 'true'.

### Return Value
The task object representing the asynchronous operation.

## Remarks
This operation will not block. The returned task object will complete once the entire response including content is read.
