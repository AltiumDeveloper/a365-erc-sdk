# DesignData

Represents the design data extracted from a design project.

| Field | Type | Description |
| --- | --- | --- |
| [`schematic_model`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignData.md#schematic_model) | [`DesignSchematicModel`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicModel.md)` \| None` | Components and electrical connections for the selected assembly variant. |
| [`schematics`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignData.md#schematics) | `tuple[`[`DesignSchematicDocument`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicDocument.md)`, ...] \| None` | Schematic sheets in the project, including their file names and links to parent sheets. |
| [`variants`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignData.md#variants) | `tuple[`[`DesignVariant`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignVariant.md)`, ...] \| None` | The complete catalog of assembly variants, even when the schematic model is filtered. |
| [`configuration`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignData.md#configuration) | [`DesignConfiguration`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignConfiguration.md)` \| None` | Design settings for custom electrical checks, including how to report violations. |
| [`version`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignData.md#version) | `str \| None` | Schema version of the stored design snapshot, not the SDK version or project revision. |

## Fields

### schematic_model

**Type:** [`DesignSchematicModel`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicModel.md)` | None`

Components and electrical connections for the selected assembly variant.

Omitting both selectors, passing `None` or leaving both blank selects the base design.
For a named variant, pass `variant_name` or `variant_id` to
[load_design_data](https://docs.developer.altium.com/a365-erc-sdk/reference/load_design_data.md). Check for `None` before reading components or nets.

### schematics

**Type:** `tuple[`[`DesignSchematicDocument`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicDocument.md)`, ...] | None`

Schematic sheets in the project, including their file names and links to parent sheets.

Use this collection to explore the sheet hierarchy. To locate a particular component,
follow its [document](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#document) directly.

### variants

**Type:** `tuple[`[`DesignVariant`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignVariant.md)`, ...] | None`

The complete catalog of assembly variants, even when the schematic model is filtered.

Use each variant's [variations](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignVariant.md#variations) to compare individual
placements with the base design. `None` means the catalog is unavailable.

### configuration

**Type:** [`DesignConfiguration`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignConfiguration.md)` | None`

Design settings for custom electrical checks, including how to report violations.

If available, inspect [custom_checks](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignConfiguration.md#custom_checks) to see
the configured checks. These settings are not the results of a check run.

### version

**Type:** `str | None`

Schema version of the stored design snapshot, not the SDK version or project revision.

Use this string when comparing data formats across snapshots. It can be `None`
when no schema version was recorded.
