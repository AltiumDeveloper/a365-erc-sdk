# DesignComponent

A component in the schematic, with its properties, parameters and pins.

| Field | Type | Description |
| --- | --- | --- |
| [`design_component_id`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#design_component_id) | `str` | ID of the component in the design, not of the library item it came from. |
| [`designator`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#designator) | `str \| None` | Reference used to locate the component on the schematic, such as `R1`, `C12` or `U3`. |
| [`comment`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#comment) | `str \| None` | Text from the schematic's Comment property, often a value, part number or short label. |
| [`description`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#description) | `str \| None` | Free text describing the component's purpose or specifications, such as `Precision resistor, 1%, 0603`. |
| [`type_`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#type_) | `str \| None` | The first component type assigned by a user in the library. |
| [`category`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#category) | [`DesignStringHeuristic`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignStringHeuristic.md) | Inferred component classification, such as `LED`, `Resistor` or `Amplifier`. |
| [`group`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#group) | [`DesignStringHeuristic`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignStringHeuristic.md) | The broader family the component belongs to, such as `Diode` for an LED. |
| [`is_passive`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#is_passive) | [`DesignBooleanHeuristic`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignBooleanHeuristic.md) | Whether the component is classified as passive. |
| [`parameters`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#parameters) | `tuple[`[`DesignComponentParameter`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponentParameter.md)`, ...]` | Named properties of the component, such as `Voltage` and `Tolerance`. |
| [`pins`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#pins) | `tuple[`[`DesignSchematicPin`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md)`, ...]` | Pins of the component, including the pins of every part of a multi-part component. |
| [`document`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#document) | [`DesignSchematicDocument`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicDocument.md) | The schematic sheet that contains the component. |
| [`footprint`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#footprint) | `str \| None` | Name of the PCB footprint associated with the component, such as `RES_0603`. |
| [`hierarchy_path`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#hierarchy_path) | `str \| None` | Location of the component in the schematic hierarchy, such as `Controller > Power`. |
| [`library_component_id`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#library_component_id) | `str \| None` | ID of the library item the component came from, the same for all its revisions. |
| [`library_component_revision_id`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#library_component_revision_id) | `str \| None` | ID of the library item revision used by this component. |
| [`mpn`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#mpn) | `str \| None` | Manufacturer part number taken from component parameters or the part catalog. |
| [`pins_definitions`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#pins_definitions) | `tuple[str, ...] \| None` | Short pin descriptions, such as `1(Passive)` or `A1(Pwr)`. |
| [`value`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#value) | `str \| None` | Text taken from component parameters, such as `10k`, `100nF` or a part identifier. |

## Fields

### design_component_id

**Type:** `str`

ID of the component in the design, not of the library item it came from.

To compare the base and fitted components of a variation, see
[DesignVariation.component](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignVariation.md#component).

### designator

**Type:** `str | None`

Reference used to locate the component on the schematic, such as `R1`, `C12` or `U3`.

Use this field to identify a component in a message to the designer. To report a
violation, pass the component itself to [add_violation](https://docs.developer.altium.com/a365-erc-sdk/reference/ValidationResult.md#add_violation).

### comment

**Type:** `str | None`

Text from the schematic's Comment property, often a value, part number or short label.

A resistor's comment might contain a part number while its [value](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#value)
is `10k`. Do not rely on the comment alone to determine resistance.

### description

**Type:** `str | None`

Free text describing the component's purpose or specifications, such as `Precision resistor, 1%, 0603`.

For checks that compare individual properties, look for named [parameters](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#parameters)
instead of parsing this text.

### type_

**Type:** `str | None`

The first component type assigned by a user in the library.

Unlike [category](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#category), this tag is not inferred. A component can have a
category even when `type_` is `None`.

### category

**Type:** [`DesignStringHeuristic`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignStringHeuristic.md)

Inferred component classification, such as `LED`, `Resistor` or `Amplifier`.

Use `component.category.value` to target a particular kind of component. Check
`component.category.confidence` before relying on the classification.

| [Group](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#group) | Known categories |
| --- | --- |
| `Audio` | `Buzzer`, `Microphone`, `Speaker` |
| `Crystal` | `Crystal`, `Oscillator` |
| `Diode` | `Bridge`, `Diode`, `LED` |
| `IC` | `Amplifier`, `DataConverter`, `IC`, `Interface`, `Logic`, `Memory` |
| `Inductor` | `Ferrite`, `Inductor` |
| `Mechanical` | `Mechanical`, `MetalScreeningBox`, `SteelSpacer` |
| `Resistor` | `NetTie`, `Resistor`, `Thermistor`, `Varistor` |
| Same as the category | `Antenna`, `Battery`, `Cable`, `Capacitor`, `Connector`, `Display`, `Fiducial`, `Filter`, `Fuse`, `Graphical`, `Meter`, `Motor`, `PCBModule`, `PowerSupply`, `Relay`, `Switch`, `TestPoint`, `Transformer`, `Transistor`, `Unknown`, `VacuumTube` |

Values are case-sensitive. `Unknown` means that Altium 365 could not identify the category.

### group

**Type:** [`DesignStringHeuristic`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignStringHeuristic.md)

The broader family the component belongs to, such as `Diode` for an LED.

See [category](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#category) for the categories in each group.

### is_passive

**Type:** [`DesignBooleanHeuristic`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignBooleanHeuristic.md)

Whether the component is classified as passive.

Two components with the same [category](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#category) can have different results.
The classification is separate from the electrical type of each pin. An active
component can have pins marked `Passive`.

**Example classifications**

| Category | `is_passive.value` | `is_passive.confidence` |
| --- | --- | --- |
| `Resistor` | `True` | `HIGH` |
| `Transistor` | `False` | `HIGH` |
| `Unknown` | `True` | `UNKNOWN` |

Confidence comes from the component category. A Boolean result can be present
even when confidence is `UNKNOWN`. A value of `None` means no result is available.

**Example: select only high-confidence passive components**

```python
if project.schematic_model is not None:
    for component in project.schematic_model.components:
        passive = component.is_passive
        if passive.value is True and passive.confidence == "HIGH":
            print(component.designator)
```

Test `passive.value`, not `passive` itself: the latter is a heuristic object.

### parameters

**Type:** `tuple[`[`DesignComponentParameter`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponentParameter.md)`, ...]`

Named properties of the component, such as `Voltage` and `Tolerance`.

A multi-part component is split into several parts on the schematic. This list merges
the parameters of the component and all its parts.

Names are matched ignoring case. If a name appears more than once, the first value
that is not blank is used. Component parameters are checked before part parameters. A
parameter can still have no value.

### pins

**Type:** `tuple[`[`DesignSchematicPin`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md)`, ...]`

Pins of the component, including the pins of every part of a multi-part component.

Use `pin.net` to get the net a pin connects to. It is `None` if the SDK can't find the net.
Use [pins_definitions](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#pins_definitions) for a compact summary instead.

### document

**Type:** [`DesignSchematicDocument`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicDocument.md)

The schematic sheet that contains the component.

Use `component.document.file_name` to identify the sheet in a report. When the
sheet is in `project.schematics`, both references point to the same object.

### footprint

**Type:** `str | None`

Name of the PCB footprint associated with the component, such as `RES_0603`.

Naming conventions vary between libraries. The name might not be a
standard package code.

### hierarchy_path

**Type:** `str | None`

Location of the component in the schematic hierarchy, such as `Controller > Power`.

Use the path to distinguish repeated instances of the same schematic sheet.
The [document](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#document) identifies the sheet itself.

### library_component_id

**Type:** `str | None`

ID of the library item the component came from, the same for all its revisions.

Use this ID to find components that use the same library item. To distinguish
versions of that item, compare
[library_component_revision_id](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#library_component_revision_id). The item ID can be
`None` when unavailable.

### library_component_revision_id

**Type:** `str | None`

ID of the library item revision used by this component.

Two components can share a library item ID but use different revisions. Check for
`None` before comparing revision IDs.

### mpn

**Type:** `str | None`

Manufacturer part number taken from component parameters or the part catalog.

The returned text can contain a placeholder or multiple part numbers. A comma
can also be part of a single part number, so splitting on commas is unreliable.
`None` means no part number was found.

### pins_definitions

**Type:** `tuple[str, ...] | None`

Short pin descriptions, such as `1(Passive)` or `A1(Pwr)`.

These examples combine a pin number with its direction. Do not parse the strings. Use
[pins](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#pins) to read individual properties or find connected nets.

### value

**Type:** `str | None`

Text taken from component parameters, such as `10k`, `100nF` or a part identifier.

The value is not necessarily a number. The same value can be written in different
ways, such as `0` and `0R`. Check for `None` before interpreting the text.
