# DesignSchematicPin

A pin of a component, with its electrical type and the net it connects to.

| Field | Type | Description |
| --- | --- | --- |
| [`pin_id`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#pin_id) | `str` | ID of the pin in the design data, not its name or number. |
| [`number`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#number) | `str \| None` | Package pin number, which can contain letters as well as digits. |
| [`name`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#name) | `str \| None` | Schematic label describing the pin's role, such as `VIN`, `RESET` or `GND`. |
| [`full_name`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#full_name) | `str \| None` | Pin label, usually the component designator and pin number, such as `U2-3`. |
| [`description`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#description) | `str \| None` | Additional text explaining the pin's purpose, such as `Active-low reset input`. |
| [`electrical_type`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#electrical_type) | `str \| None` | Electrical classification assigned to the pin in the schematic, such as `eElectricInput`. |
| [`component`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#component) | [`DesignComponent`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md)` \| None` | Component that owns this pin, or `None` if the SDK can't find it. |
| [`net`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#net) | [`DesignSchematicNet`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md)` \| None` | The net the pin connects to, or `None` if the SDK can't find it. |
| [`parameters`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#parameters) | `tuple[`[`DesignPinParameter`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignPinParameter.md)`, ...]` | Named properties of this pin, not of the whole component. |
| [`designator`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#designator) | `str \| None` | Designator of the component that owns the pin, such as `U2`. |
| [`direction`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#direction) | `str \| None` | Short label derived from the pin's electrical type, such as `In`, `Out` or `BiDir`. |
| [`document`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#document) | [`DesignSchematicDocument`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicDocument.md) | Schematic sheet on which the pin appears. |
| [`functions`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#functions) | `tuple[str, ...] \| None` | Named functions defined for this pin, which can have more than one role. |
| [`is_no_connect`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#is_no_connect) | `bool \| None` | Indicates whether the designer explicitly marked the pin as intentionally unconnected. |
| [`propagation_delay`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#propagation_delay) | `float \| None` | Signal delay of this pin in seconds, not the total delay along the connected net. |

## Fields

### pin_id

**Type:** `str`

ID of the pin in the design data, not its name or number.

When [reporting a violation](https://docs.developer.altium.com/a365-erc-sdk/reference/ValidationResult.md#add_violation), pass the pin
object itself, not this ID.

### number

**Type:** `str | None`

Package pin number, which can contain letters as well as digits.

Examples include `14`, `A1` and `K`. Compare it as text. Do not convert it to an integer.

### name

**Type:** `str | None`

Schematic label describing the pin's role, such as `VIN`, `RESET` or `GND`.

Several pins on one component can share a name. Use [number](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#number) to
tell them apart.

### full_name

**Type:** `str | None`

Pin label, usually the component designator and pin number, such as `U2-3`.

The [name](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#name) of the same pin might be `VIN`. Do not parse this label. Read
[designator](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#designator) and [number](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#number) instead.

### description

**Type:** `str | None`

Additional text explaining the pin's purpose, such as `Active-low reset input`.

This text can be blank or `None`. For electrical checks, use
[electrical_type](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#electrical_type). Do not match words in the description.

### electrical_type

**Type:** `str | None`

Electrical classification assigned to the pin in the schematic, such as `eElectricInput`.

This describes the pin, not whether the owning component is passive. See
[Understand pin properties](https://docs.developer.altium.com/a365-erc-sdk/altium_api.md#understand-pin-properties)
for examples of the corresponding direction labels.

### component

**Type:** [`DesignComponent`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md)` | None`

Component that owns this pin, or `None` if the SDK can't find it.

When iterating over `net.pins`, follow `pin.component` to inspect the connected
component's category or parameters.

### net

**Type:** [`DesignSchematicNet`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md)` | None`

The net the pin connects to, or `None` if the SDK can't find it.

On a loaded design this is the same object as the corresponding entry in
`project.schematic_model.nets`. `None` does not mean the pin was
intentionally left open. To check that, use [is_no_connect](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#is_no_connect).

### parameters

**Type:** `tuple[`[`DesignPinParameter`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignPinParameter.md)`, ...]`

Named properties of this pin, not of the whole component.

A library can assign a `Role` parameter to one pin. An empty
tuple means there are no pin parameters to inspect.

### designator

**Type:** `str | None`

Designator of the component that owns the pin, such as `U2`.

For a pin labeled `U2-3`, the designator is typically `U2`, not `3`. This is the physical designator if there is one, and the logical designator otherwise.

### direction

**Type:** `str | None`

Short label derived from the pin's electrical type, such as `In`, `Out` or `BiDir`.

Labels such as `Pwr` and `Passive` describe electrical roles, not the
direction of signal flow. A missing label is not equivalent to `Passive`.

### document

**Type:** [`DesignSchematicDocument`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicDocument.md)

Schematic sheet on which the pin appears.

Use `pin.document.file_name` to identify the sheet even when the SDK can't find
the owning [component](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#component).

### functions

**Type:** `tuple[str, ...] | None`

Named functions defined for this pin, which can have more than one role.

A programmable pin might list `UART_TX` and `GPIO`. These labels
are separate from the pin's electrical type and do not tell you which function
is active. Use `"GPIO" in (pin.functions or ())` to test for a listed function.

### is_no_connect

**Type:** `bool | None`

Indicates whether the designer explicitly marked the pin as intentionally unconnected.

`True` indicates an explicit mark, `False` indicates no mark, and `None` means
the source did not supply this information. Check [net](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#net) separately for connectivity.

### propagation_delay

**Type:** `float | None`

Signal delay of this pin in seconds, not the total delay along the connected net.

A delay of 25 ps is `2.5e-11`. If no delay is set in the schematic, the
value is usually `0`. It can also be `None`, so check it before using it in a calculation:

```python
if pin.propagation_delay is not None:
    print(f"{pin.propagation_delay * 1e12:.1f} ps")
```
