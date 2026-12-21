# DesignSchematicModel

The schematic portion of the design, containing components and nets for the requested variant selection.

| Field | Type | Description |
| --- | --- | --- |
| [`components`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicModel.md#components) | `tuple[`[`DesignComponent`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md)`, ...]` | The components included in this schematic model. |
| [`nets`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicModel.md#nets) | `tuple[`[`DesignSchematicNet`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md)`, ...]` | The electrical nets connecting pins in this schematic model. |

## Fields

### components

**Type:** `tuple[`[`DesignComponent`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md)`, ...]`

The components included in this schematic model.

Components in this snapshot. Each component carries its pins and parameters.

### nets

**Type:** `tuple[`[`DesignSchematicNet`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md)`, ...]`

The electrical nets connecting pins in this schematic model.

Electrical nets in this snapshot, including their pins and attached design rules.
