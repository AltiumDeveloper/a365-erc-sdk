# DesignSchematicNet

Represents a net (electrical connection) in the design.

Use `pins` to inspect electrical connections and `rules` for attached design rules.

| Field | Type | Description |
| --- | --- | --- |
| [`net_id`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md#net_id) | `str` | Identifier assigned to the base-design net for this generation of design data. |
| [`name`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md#name) | `str \| None` | Net label, such as `GND`, `+5V` or an automatically generated name like `NetR8_1`. |
| [`pins`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md#pins) | `tuple[`[`DesignSchematicPin`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md)`, ...]` | Pins connected through this net, including pins on different components. |
| [`parameters`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md#parameters) | `tuple[`[`DesignSchematicNetParameter`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNetParameter.md)`, ...]` | Named properties assigned to the connection as a whole, such as a target impedance. |
| [`rules`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md#rules) | `tuple[`[`DesignNetRule`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignNetRule.md)`, ...]` | Design rules attached to the net, with the settings for each rule. |
| [`diff_pair`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md#diff_pair) | [`DesignDifferentialPair`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignDifferentialPair.md)` \| None` | Differential pair containing this net, or `None` if no pair is available. |
| [`diff_pair_classes`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md#diff_pair_classes) | `tuple[str, ...] \| None` | Class names the semantic library resolved for the differential pair. |
| [`is_power`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md#is_power) | [`DesignBooleanHeuristic`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignBooleanHeuristic.md) | Inferred membership in the power distribution network, including supply rails and ground. |
| [`net_classes`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md#net_classes) | `tuple[str, ...] \| None` | Names of the classes this net belongs to, such as `POWER` or `DATA[0..7]`. |
| [`scope`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md#scope) | `str \| None` | Where the connection applies within the schematic hierarchy. |

## Fields

### net_id

**Type:** `str`

Identifier assigned to the base-design net for this generation of design data.

Use it to compare references within a snapshot. Do not assume it stays the same
after the design data is regenerated.

### name

**Type:** `str | None`

Net label, such as `GND`, `+5V` or an automatically generated name like `NetR8_1`.

A name can be `None`. To inspect how the service classified the net, use
[is_power](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md#is_power) instead of relying on a naming convention.

### pins

**Type:** `tuple[`[`DesignSchematicPin`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md)`, ...]`

Pins connected through this net, including pins on different components.

Use `len(net.pins)` to count connections, not distinct components. Several
pins on one component can connect to the same net.

### parameters

**Type:** `tuple[`[`DesignSchematicNetParameter`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNetParameter.md)`, ...]`

Named properties assigned to the connection as a whole, such as a target impedance.

These are separate from the parameters on each connected pin and from
the attributes of [rules](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md#rules).

### rules

**Type:** `tuple[`[`DesignNetRule`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignNetRule.md)`, ...]`

Design rules attached to the net, with the settings for each rule.

For example, a clearance rule can carry a gap setting. Inspect
[attributes](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignNetRule.md#attributes) for the configured values, not for
violations found by a check.

### diff_pair

**Type:** [`DesignDifferentialPair`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignDifferentialPair.md)` | None`

Differential pair containing this net, or `None` if no pair is available.

The result is an object, not a Boolean. Either side can be unresolved, so
check both references before comparing the nets.

```python
pair = net.diff_pair
if pair is not None:
    if pair.positive_net is not None and pair.negative_net is not None:
        print(pair.positive_net.name, pair.negative_net.name)
```

### diff_pair_classes

**Type:** `tuple[str, ...] | None`

Class names the semantic library resolved for the differential pair.

Use [diff_pair](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md#diff_pair) to find the two nets themselves. An empty tuple
lists no classes; `None` means class information is unavailable.

### is_power

**Type:** [`DesignBooleanHeuristic`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignBooleanHeuristic.md)

Inferred membership in the power distribution network, including supply rails and ground.

For example, both `+5V` and `GND` can have a value of `True`. A `False` result
with `UNKNOWN` confidence is weak evidence for treating the net as a signal net.
`None` means no classification was returned.

See [Working with inferred values](https://docs.developer.altium.com/a365-erc-sdk/altium_api.md#working-with-inferred-values)
for a check that uses both the value and its confidence.

### net_classes

**Type:** `tuple[str, ...] | None`

Names of the classes this net belongs to, such as `POWER` or `DATA[0..7]`.

Class membership is separate from [is_power](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md#is_power). To check a naming
convention for one class, test membership rather than comparing the entire tuple.

```python
if "POWER" in (net.net_classes or ()):
    print(net.name)
```

### scope

**Type:** `str | None`

Where the connection applies within the schematic hierarchy.

| Example | Meaning |
| --- | --- |
| `Local` | Within a sheet |
| `SheetInterface` | At a connection between sheets |
| `Global` | Across the design |

`None` means the scope is unavailable. Global scope alone does not identify a power net.
