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
        readonly string baseId = "appxxxyyyzzzAbcd";
        readonly string appKey = "keyczzttiinnn3Bs";  
        readonly string tableName = "Artists";

        public async Task<ApiTestResponse> AtApiClientDeleteRecordTest(string recordId)
        {
            string errorMessage = null;
            using (AirtableBase airtableBase = new AirtableBase(appKey, baseId))
            {
                Task<AirtableDeleteRecordResponse> task = airtableBase .DeleteRecord(tableName, recordId);
                AirtableDeleteRecordResponse response = await task;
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
            }
            return new ApiTestResponse(string.IsNullOrEmpty(errorMessage), errorMessage);
        }
```