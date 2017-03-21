# AirtableBase.DeleteRecord Method(string, Fields, string, bool)

Delete a record with a specific ID in a specific table as an asynchronous operation.

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
```
        public async Task<AirtableDeleteRecordResponse> DeleteRecord(
            string tableName,
            string id)

```

## Parameters
### tableName
    Type: string   
    Name of the table where the record will be deleted

### id
    ID of the record to be deleted.

### Return Value
The task object representing the asynchronous operation.

## Remarks
This operation will not block. The returned task object will complete once the entire response including content is read.

## Example
```
        readonly string baseId = YOUR_BASE_ID;
        readonly string appKey = YOUR_APP_KEY;  

        public async Task DeleteRecordTest(string tableName, string recordId)
        {
            string errorMessage = null;
            using (AirtableBase airtableBase = new AirtableBase(appKey, baseId))
            {
                Task<AirtableDeleteRecordResponse> task = airtableBase.DeleteRecord(tableName, recordId);
                var response = await task;
                Assert.IsTrue(response.Success);
                Assert.IsTrue(response.Deleted);
                Assert.IsTrue(string.Compare((string)response.Id, recordId) == 0);
            }
        }
```