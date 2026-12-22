# DesignSchematicDocument

Represents a schematic document in the design.

| Field | Type | Description |
| --- | --- | --- |
| [`document_id`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicDocument.md#document_id) | `str` | Identifier used to match a schematic sheet to its references in the design. |
| [`file_name`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicDocument.md#file_name) | `str` | Schematic file name, such as `Power.SchDoc`, suitable for display in a report. |
| [`parent_documents`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicDocument.md#parent_documents) | `tuple[`[`DesignSchematicDocument`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicDocument.md)`, ...]` | Sheets that reference this sheet in the logical hierarchy, in source order. |

## Fields

### document_id

**Type:** `str`

Identifier used to match a schematic sheet to its references in the design.

For example, compare `pin.document.document_id` with a sheet's ID to find pins
on that sheet without relying on the file name.

### file_name

**Type:** `str`

Schematic file name, such as `Power.SchDoc`, suitable for display in a report.

To distinguish placements on repeated instances of a sheet, also inspect the
component's [hierarchy_path](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#hierarchy_path).

### parent_documents

**Type:** `tuple[`[`DesignSchematicDocument`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicDocument.md)`, ...]`

Sheets that reference this sheet in the logical hierarchy, in source order.

For example, if `Main.SchDoc` references `Power.SchDoc`, the parent list for
`Power.SchDoc` includes `Main.SchDoc`. Unresolved references are omitted, so an
empty tuple means no parent was resolved, not necessarily that the sheet is a root.
