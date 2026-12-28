# DesignSchematicDocument

A schematic sheet in the project.

| Field | Type | Description |
| --- | --- | --- |
| [`document_id`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicDocument.md#document_id) | `str` | ID of the schematic sheet. |
| [`file_name`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicDocument.md#file_name) | `str` | Schematic file name, such as `Power.SchDoc`, suitable for display in a report. |
| [`parent_documents`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicDocument.md#parent_documents) | `tuple[`[`DesignSchematicDocument`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicDocument.md)`, ...]` | The sheets that reference this sheet. |

## Fields

### document_id

**Type:** `str`

ID of the schematic sheet.

Compare `pin.document.document_id` with a sheet's ID to find pins
on that sheet without relying on the file name.

### file_name

**Type:** `str`

Schematic file name, such as `Power.SchDoc`, suitable for display in a report.

To distinguish components on repeated instances of a sheet, also inspect the
component's [hierarchy_path](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#hierarchy_path).

### parent_documents

**Type:** `tuple[`[`DesignSchematicDocument`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicDocument.md)`, ...]`

The sheets that reference this sheet.

For example, if `Main.SchDoc` references `Power.SchDoc`, the parent list for
`Power.SchDoc` includes `Main.SchDoc`. Sheets that the SDK can't find are omitted, so an
empty tuple does not always mean that the sheet is a root.
