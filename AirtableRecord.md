# AirtableRecord Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public class AirtableRecord 

The AirtableRecord type exposes the following members.

## Constructors
Default constructor

## Properties

| Name | Description |
| --- | --- |
| Offset | Gets the offset of record, if non-null, for the next page of the record lists. |
| Records | Gets the an array of Airtable records. |

## Methods

| Name | Description |
| ---- | --- |
| GetField(string) | Gets a dictionary of <name, value> pair representing the fields of the record. |
| GetAttachmentField(string) | Gets a list of AirtableAttachment(s) of the field with a specific field name. |