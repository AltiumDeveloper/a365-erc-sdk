# DesignSchematicNetParameter

A named property of a net, such as `Impedance` = `50 Ohm`.

| Field | Type | Description |
| --- | --- | --- |
| [`name`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNetParameter.md#name) | `str` | Key for a property attached to a net, such as `Impedance`. |
| [`value`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNetParameter.md#value) | `str \| None` | Text assigned to the net property, such as `50 Ohm` for an impedance target. |

## Fields

### name

**Type:** `str`

Key for a property attached to a net, such as `Impedance`.

Use this key to find a specific property in `net.parameters` without relying on its position.

### value

**Type:** `str | None`

Text assigned to the net property, such as `50 Ohm` for an impedance target.

This is a stored property, not a measured result. Check for missing or blank
text before interpreting units.
