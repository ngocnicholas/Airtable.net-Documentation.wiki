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
                using (AirtableBase bs = new AirtableBase(_appKey, _baseId))
                {
                    Task<AirtableDeleteRecordResponse> testTask = bs.DeleteRecord(tableName, foundRecord.KeyRecordId());
                    AirtableDeleteRecordResponse response = await testTask;
                    if (!response.Success)
                    {
                        if (response.AirtableApiError is AirtableApiException)
                        {
                            errorMessage = response.AirtableApiError.ErrorMessage;
                        }
                        else
                        {
                            errorMessage = "Unknown error";
                        }
                    }
                }
```