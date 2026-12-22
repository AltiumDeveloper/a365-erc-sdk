# DesignVariation

Represents a variation applied to a component within a project variant.

| Field | Type | Description |
| --- | --- | --- |
| [`component`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignVariation.md#component) | [`DesignComponent`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md)` \| None` | Part fitted in this assembly, including any substitute, or `None` for an omitted part. |
| [`kind`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignVariation.md#kind) | `str` | How the assembly variant changes a placement relative to the base design. |
| [`no_variant_component`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignVariation.md#no_variant_component) | [`DesignComponent`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md) | Original placement before the assembly variant is applied. |

## Fields

### component

**Type:** [`DesignComponent`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md)` | None`

Part fitted in this assembly, including any substitute, or `None` for an omitted part.

The fitted and base objects can have the same ID and hierarchy path but
different values. Read each object's properties separately.

```python
for change in variant.variations:
    base = change.no_variant_component
    fitted = change.component
    if fitted is None:
        print(base.designator, "not fitted")
    elif change.kind == "ALTERNATE":
        print(base.designator, base.comment, "->", fitted.comment)
```

### kind

**Type:** `str`

How the assembly variant changes a placement relative to the base design.

| Known value | Effect |
| --- | --- |
| `NONE` | No variation is applied. |
| `NOT_FITTED` | The assembly omits the component. |
| `ALTERNATE` | A different part replaces the original. |

`"NONE"` is a string, not Python's `None`. Allow for new values rather than
treating every unrecognized value as an alternate part.

### no_variant_component

**Type:** [`DesignComponent`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md)

Original placement before the assembly variant is applied.

Use this object's designator to identify an omitted part, even when
[component](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignVariation.md#component) is `None`.
