# DesignSchematicPin

Represents a pin on a component or part.

| Field | Type | Description |
| --- | --- | --- |
| [`pin_id`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#pin_id) | `str` | The unique identifier of the pin. |
| [`number`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#number) | `str \| None` | The number of the pin. |
| [`name`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#name) | `str \| None` | The name of the pin. |
| [`full_name`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#full_name) | `str \| None` | The full name of the pin. |
| [`description`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#description) | `str \| None` | The description of the pin. |
| [`electrical_type`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#electrical_type) | `str \| None` | The electrical type of the pin. |
| [`component`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#component) | [`DesignComponent`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md)` \| None` | The component that owns this pin in this schematic model, or null when unresolved. |
| [`net`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#net) | [`DesignSchematicNet`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md)` \| None` | The connected net in this schematic model, or null when unresolved. |
| [`parameters`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#parameters) | `tuple[`[`DesignPinParameter`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignPinParameter.md)`, ...]` | The parameters associated with this pin. |
| [`designator`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#designator) | `str \| None` | The owning component's physical designator, falling back to its logical designator. |
| [`direction`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#direction) | `str \| None` | The semantic direction derived from the pin's electrical type. |
| [`document`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#document) | [`DesignSchematicDocument`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicDocument.md) | The schematic document that contains this pin. |
| [`functions`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#functions) | `tuple[str, ...] \| None` | The electrical type of the pin. |
| [`is_no_connect`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#is_no_connect) | `bool \| None` | Whether the pin is explicitly unconnected, or null when the source does not provide this information. |
| [`propagation_delay`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#propagation_delay) | `float \| None` | The propagation delay of the pin. |

## Fields

### pin_id

**Type:** `str`

The unique identifier of the pin.

### number

**Type:** `str | None`

The number of the pin.

### name

**Type:** `str | None`

The name of the pin.

### full_name

**Type:** `str | None`

The full name of the pin.

### description

**Type:** `str | None`

The description of the pin.

### electrical_type

**Type:** `str | None`

The electrical type of the pin.

### component

**Type:** [`DesignComponent`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md)` | None`

The component that owns this pin in this schematic model, or null when unresolved.

### net

**Type:** [`DesignSchematicNet`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md)` | None`

The connected net in this schematic model, or null when unresolved.

### parameters

**Type:** `tuple[`[`DesignPinParameter`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignPinParameter.md)`, ...]`

The parameters associated with this pin.

### designator

**Type:** `str | None`

The owning component's physical designator, falling back to its logical designator.

### direction

**Type:** `str | None`

The semantic direction derived from the pin's electrical type.

### document

**Type:** [`DesignSchematicDocument`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicDocument.md)

The schematic document that contains this pin.

### functions

**Type:** `tuple[str, ...] | None`

The electrical type of the pin.

### is_no_connect

**Type:** `bool | None`

Whether the pin is explicitly unconnected, or null when the source does not provide this information.

### propagation_delay

**Type:** `float | None`

The propagation delay of the pin.
