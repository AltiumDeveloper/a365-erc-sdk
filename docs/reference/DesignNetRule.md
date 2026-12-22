# DesignNetRule

Represents a rule associated with a net.

| Field | Type | Description |
| --- | --- | --- |
| [`attributes`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignNetRule.md#attributes) | `tuple[`[`DesignNetRuleAttribute`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignNetRuleAttribute.md)`, ...]` | Named settings that describe how the rule is configured. |
| [`name`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignNetRule.md#name) | `str` | Label identifying the rule attached to the net, such as `Clearance`. |

## Fields

### attributes

**Type:** `tuple[`[`DesignNetRuleAttribute`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignNetRuleAttribute.md)`, ...]`

Named settings that describe how the rule is configured.

For example, a clearance rule might have an attribute named `gap` with the
value `6mil`. An empty tuple means no settings were supplied.

### name

**Type:** `str`

Label identifying the rule attached to the net, such as `Clearance`.

Use it to select a rule before interpreting its settings.
