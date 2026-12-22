# DesignVariant

Represents a project variant in the design.

| Field | Type | Description |
| --- | --- | --- |
| [`variant_id`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignVariant.md#variant_id) | `str` | Identifier used to load a particular assembly variant without matching its name. |
| [`variant_name`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignVariant.md#variant_name) | `str` | Human-readable assembly option, such as `Prototype` or `Production`. |
| [`variations`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignVariant.md#variations) | `tuple[`[`DesignVariation`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignVariation.md)`, ...]` | Placement-level changes for this assembly relative to the base design. |

## Fields

### variant_id

**Type:** `str`

Identifier used to load a particular assembly variant without matching its name.

Pass it as a keyword argument: `load_design_data(context, input_parameters, variant_id=variant.variant_id)`.

### variant_name

**Type:** `str`

Human-readable assembly option, such as `Prototype` or `Production`.

Pass `variant_name="Production"` to [load_design_data](https://docs.developer.altium.com/a365-erc-sdk/reference/load_design_data.md) to
inspect that assembly. Omit both selectors to inspect the base design.

### variations

**Type:** `tuple[`[`DesignVariation`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignVariation.md)`, ...]`

Placement-level changes for this assembly relative to the base design.

Inspect [kind](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignVariation.md#kind) to distinguish omitted components
from replacements. For the full set of placements, load this variant's
schematic model rather than iterating only over its variations.
