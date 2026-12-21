# DesignData

Represents the design data extracted from a design project.

| Field | Type | Description |
| --- | --- | --- |
| [`schematic_model`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignData.md#schematic_model) | [`DesignSchematicModel`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicModel.md)` \| None` | The schematic components and nets for the selected variant. |
| [`schematics`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignData.md#schematics) | `tuple[`[`DesignSchematicDocument`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicDocument.md)`, ...] \| None` | The schematic documents contained in the design. |
| [`variants`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignData.md#variants) | `tuple[`[`DesignVariant`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignVariant.md)`, ...] \| None` | The project variants defined in the design. |
| [`configuration`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignData.md#configuration) | [`DesignConfiguration`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignConfiguration.md)` \| None` | The configuration settings for the design. |
| [`version`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignData.md#version) | `str \| None` | The schema version of the stored design data. |

## Fields

### schematic_model

**Type:** [`DesignSchematicModel`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicModel.md)` | None`

The schematic components and nets for the selected variant. If both selectors are omitted, null, or blank, returns the base design.

The components and nets in the loaded schematic snapshot.

### schematics

**Type:** `tuple[`[`DesignSchematicDocument`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicDocument.md)`, ...] | None`

The schematic documents contained in the design.

### variants

**Type:** `tuple[`[`DesignVariant`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignVariant.md)`, ...] | None`

The project variants defined in the design.

### configuration

**Type:** [`DesignConfiguration`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignConfiguration.md)` | None`

The configuration settings for the design.

### version

**Type:** `str | None`

The schema version of the stored design data.
