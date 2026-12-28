# DesignPinParameter

A named property of a pin, such as `Role` = `Supply`.

| Field | Type | Description |
| --- | --- | --- |
| [`name`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignPinParameter.md#name) | `str` | Key for a property specific to a pin, such as `Role`. |
| [`value`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignPinParameter.md#value) | `str \| None` | Text assigned to this pin's property, such as `Supply` for a `Role` parameter. |

## Fields

### name

**Type:** `str`

Key for a property specific to a pin, such as `Role`.

Look up this key in `pin.parameters`, not in the owning component's parameters.

### value

**Type:** `str | None`

Text assigned to this pin's property, such as `Supply` for a `Role` parameter.

The key can be present even if the text is missing or blank.
