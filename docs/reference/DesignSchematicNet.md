# DesignSchematicNet

Represents a net (electrical connection) in the design.

Use `pins` to inspect electrical connections and `rules` for attached design rules.

| Field | Type | Description |
| --- | --- | --- |
| [`net_id`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md#net_id) | `str` | The generation-local identifier of this base-design net. |
| [`name`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md#name) | `str \| None` | The name of the net. |
| [`pins`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md#pins) | `tuple[`[`DesignSchematicPin`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md)`, ...]` | The pins connected to the net. |
| [`parameters`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md#parameters) | `tuple[`[`DesignSchematicNetParameter`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNetParameter.md)`, ...]` | The parameters associated with the net. |
| [`rules`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md#rules) | `tuple[`[`DesignNetRule`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignNetRule.md)`, ...]` | The rules associated with the net. |
| [`diff_pair`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md#diff_pair) | [`DesignDifferentialPair`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignDifferentialPair.md)` \| None` | Indicates whether the net is part of a differential pair. |
| [`diff_pair_classes`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md#diff_pair_classes) | `tuple[str, ...] \| None` | The differential-pair classes resolved by the semantic library. |
| [`is_power`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md#is_power) | [`DesignBooleanHeuristic`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignBooleanHeuristic.md) | Whether the net is inferred to be a power net. |
| [`net_classes`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md#net_classes) | `tuple[str, ...] \| None` | The class of the net. |
| [`scope`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md#scope) | `str \| None` | The scope of the net: local to a sheet, at a sheet interface, or global. |

## Fields

### net_id

**Type:** `str`

The generation-local identifier of this base-design net.

### name

**Type:** `str | None`

The name of the net.

Examples: `GND`, `VCC3V3`.

### pins

**Type:** `tuple[`[`DesignSchematicPin`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md)`, ...]`

The pins connected to the net.

### parameters

**Type:** `tuple[`[`DesignSchematicNetParameter`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNetParameter.md)`, ...]`

The parameters associated with the net.

### rules

**Type:** `tuple[`[`DesignNetRule`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignNetRule.md)`, ...]`

The rules associated with the net.

### diff_pair

**Type:** [`DesignDifferentialPair`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignDifferentialPair.md)` | None`

Indicates whether the net is part of a differential pair.

### diff_pair_classes

**Type:** `tuple[str, ...] | None`

The differential-pair classes resolved by the semantic library.

### is_power

**Type:** [`DesignBooleanHeuristic`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignBooleanHeuristic.md)

Whether the net is inferred to be a power net.

### net_classes

**Type:** `tuple[str, ...] | None`

The class of the net.

### scope

**Type:** `str | None`

The scope of the net: local to a sheet, at a sheet interface, or global. Null when unavailable.
