# DesignVariation

Represents a variation applied to a component within a project variant.

| Field | Type | Description |
| --- | --- | --- |
| [`component`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignVariation.md#component) | [`DesignComponent`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md)` \| None` | The component fitted at this placement in the variant, or null when not fitted. |
| [`kind`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignVariation.md#kind) | `str` | The kind of variation. |
| [`no_variant_component`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignVariation.md#no_variant_component) | [`DesignComponent`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md) | The component at this placement in the base design, before applying variations. |

## Fields

### component

**Type:** [`DesignComponent`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md)` | None`

The component fitted at this placement in the variant, or null when not fitted.

### kind

**Type:** `str`

The kind of variation. Known values: NONE, NOT_FITTED, ALTERNATE. New values may be added; clients must tolerate unknown values.

### no_variant_component

**Type:** [`DesignComponent`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md)

The component at this placement in the base design, before applying variations.
