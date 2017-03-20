# AirtableBase.Updateecord Method(string, Fields, bool)

UPdate a record in a specific table using provided information.

## Syntax
```
        public async Task<AirtableCreateUpdateReplaceRecordResponse> UpdateRecord(
            string tableName,
            Fields fields,
            string id,
            bool typeCast = true)

```

## Parameters
### tableName
    Type: string   
    Name of the table where the record will be updated

### fields
    Type: Fields

### id
    ID of the record to be updated.
    
### typeCast
    Type: bool

