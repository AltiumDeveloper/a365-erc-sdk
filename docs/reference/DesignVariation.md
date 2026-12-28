# DesignVariation

One difference between a variant and the base design, such as a component that is not fitted.

| Field | Type | Description |
| --- | --- | --- |
| [`component`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignVariation.md#component) | [`DesignComponent`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md)` \| None` | Component fitted in this assembly, including any substitute, or `None` if it is omitted. |
| [`kind`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignVariation.md#kind) | `str` | How the variant changes the component compared with the base design. |
| [`no_variant_component`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignVariation.md#no_variant_component) | [`DesignComponent`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md) | Original component before the variant is applied. |

## Fields

### component

**Type:** [`DesignComponent`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md)` | None`

Component fitted in this assembly, including any substitute, or `None` if it is omitted.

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

How the variant changes the component compared with the base design.

| Known value | Effect |
| --- | --- |
| `NONE` | No variation is applied. |
| `NOT_FITTED` | The assembly omits the component. |
| `ALTERNATE` | A different component replaces the original. |

`"NONE"` is a string, not Python's `None`. Allow for new values. Do not treat
an unrecognized value as `ALTERNATE`.

### no_variant_component

**Type:** [`DesignComponent`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md)

Original component before the variant is applied.

Use this object's designator to identify an omitted component, even when
[component](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignVariation.md#component) is `None`.
