# DesignNetRuleAttribute

Represents an attribute associated with a rule.

| Field | Type | Description |
| --- | --- | --- |
| [`name`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignNetRuleAttribute.md#name) | `str` | Key identifying a setting within a rule, such as `gap` for a clearance rule. |
| [`value`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignNetRuleAttribute.md#value) | `str \| None` | Configured setting as text, including any units, for example `6mil`. |

## Fields

### name

**Type:** `str`

Key identifying a setting within a rule, such as `gap` for a clearance rule.

Interpret the key in the context of the owning rule rather than as a net parameter.

### value

**Type:** `str | None`

Configured setting as text, including any units, for example `6mil`.

The value can be `None`. When comparing distances, convert both values to the
same unit rather than comparing the strings.
