# DesignVariant

An assembly variant of the project, such as `Prototype` or `Production`.

| Field | Type | Description |
| --- | --- | --- |
| [`variant_id`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignVariant.md#variant_id) | `str` | ID of the variant. |
| [`variant_name`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignVariant.md#variant_name) | `str` | Name of the variant, such as `Prototype` or `Production`. |
| [`variations`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignVariant.md#variations) | `tuple[`[`DesignVariation`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignVariation.md)`, ...]` | Differences between this variant and the base design, one for each changed component. |

## Fields

### variant_id

**Type:** `str`

ID of the variant. Use it to load the variant without relying on its name.

Pass it as a keyword argument: `load_design_data(context, input_parameters, variant_id=variant.variant_id)`.

### variant_name

**Type:** `str`

Name of the variant, such as `Prototype` or `Production`.

Pass `variant_name="Production"` to [load_design_data](https://docs.developer.altium.com/a365-erc-sdk/reference/load_design_data.md) to
inspect that assembly. Omit it to inspect the base design.

### variations

**Type:** `tuple[`[`DesignVariation`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignVariation.md)`, ...]`

Differences between this variant and the base design, one for each changed component.

Inspect [kind](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignVariation.md#kind) to distinguish omitted components from
replacements. To get all components of the variant, load the variant and use its
schematic model.
