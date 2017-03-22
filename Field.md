# Field Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public class Field

The Field type exposes the following members.

## Constructors
Default constructor

## Properties

| Name | Description |
| --- | --- |
| FieldsCollection | Gets and sets a collection of <field-name, field-value> pairs | 

## Methods

| Name | Description |
| --- | --- |
| AddField | Add a <name, value> pair represent a field name and its value to the collection of fields. |

## Example

```
        readonly string baseId = YOUR_BASE_ID;
        readonly string appKey = YOUR_APP_KEY;  

        using (AirtableBase airtableBase = new AirtableBase(appKey, baseId))
        {
            var attachmentList = new List<AirtableAttachment>();
            var fields = new Fields();
            fields.AddField("Name", "Pablo Picasso Updated");
            fields.AddField("On Display?", true);
            fields.AddField("Attachments", attachmentList);

            Task<AirtableCreateUpdateReplaceRecordResponse> task = airtableBase.UpdateRecord(tableName, fields, ID_OF_RECORD_TO_BE_UPDATED);
            var response = await task;
```