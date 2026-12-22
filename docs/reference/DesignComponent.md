# DesignComponent

Represents a component in the design.

| Field | Type | Description |
| --- | --- | --- |
| [`design_component_id`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#design_component_id) | `str` | Identifies the component within the design, not the library item it came from. |
| [`designator`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#designator) | `str \| None` | Reference used to locate the component on the schematic, such as `R1`, `C12` or `U3`. |
| [`comment`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#comment) | `str \| None` | Text from the schematic's Comment property, often a value, part number or short label. |
| [`description`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#description) | `str \| None` | Free text describing the part's purpose or specifications, such as `Precision resistor, 1%, 0603`. |
| [`type_`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#type_) | `str \| None` | The first component type tag assigned by a user in the vault. |
| [`category`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#category) | [`DesignStringHeuristic`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignStringHeuristic.md) | Inferred component classification, such as `LED`, `Resistor` or `Amplifier`. |
| [`group`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#group) | [`DesignStringHeuristic`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignStringHeuristic.md) | Broader family used to check related component categories together. |
| [`is_passive`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#is_passive) | [`DesignBooleanHeuristic`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignBooleanHeuristic.md) | The semantic library's assessment of whether this individual component is passive. |
| [`parameters`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#parameters) | `tuple[`[`DesignComponentParameter`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponentParameter.md)`, ...]` | Named properties merged from the component and its parts, such as `Voltage` and `Tolerance`. |
| [`pins`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#pins) | `tuple[`[`DesignSchematicPin`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md)`, ...]` | Pins from all parts of the component, including their connections to schematic nets. |
| [`document`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#document) | [`DesignSchematicDocument`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicDocument.md) | The schematic sheet containing this placement. |
| [`footprint`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#footprint) | `str \| None` | Name of the PCB footprint associated with the component, such as `RES_0603`. |
| [`hierarchy_path`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#hierarchy_path) | `str \| None` | Location of the placement within the schematic hierarchy, such as `Controller > Power`. |
| [`library_component_id`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#library_component_id) | `str \| None` | Identifies the source library item across revisions. |
| [`library_component_revision_id`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#library_component_revision_id) | `str \| None` | Identifies the specific revision of the library item used by this placement. |
| [`mpn`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#mpn) | `str \| None` | Manufacturer part number resolved from component parameters or the part catalog. |
| [`pins_definitions`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#pins_definitions) | `tuple[str, ...] \| None` | Compact pin descriptions from the semantic library, such as `1(Passive)` or `A1(Pwr)`. |
| [`value`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#value) | `str \| None` | Text resolved from component parameters, such as `10k`, `100nF` or a part identifier. |

## Fields

### design_component_id

**Type:** `str`

Identifies the component within the design, not the library item it came from.

The same ID and [hierarchy path](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#hierarchy_path) can appear on both the base and fitted
components of a [variation](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignVariation.md). Compare their values separately.

### designator

**Type:** `str | None`

Reference used to locate the component on the schematic, such as `R1`, `C12` or `U3`.

Use this field to identify a component in a message to the designer. To report a
violation, pass the component itself to [add_violation](https://docs.developer.altium.com/a365-erc-sdk/reference/ValidationResult.md#add_violation).

### comment

**Type:** `str | None`

Text from the schematic's Comment property, often a value, part number or short label.

For example, a resistor's comment might contain a part number while its [value](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#value)
is `10k`. Do not rely on the comment alone to determine resistance.

### description

**Type:** `str | None`

Free text describing the part's purpose or specifications, such as `Precision resistor, 1%, 0603`.

For checks that compare individual properties, look for named [parameters](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#parameters)
instead of parsing this text.

### type_

**Type:** `str | None`

The first component type tag assigned by a user in the vault.

Unlike [category](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#category), this tag is not inferred. A component can have a
category even when `type_` is `None`.

### category

**Type:** [`DesignStringHeuristic`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignStringHeuristic.md)

Inferred component classification, such as `LED`, `Resistor` or `Amplifier`.

Use `component.category.value` to target a particular kind of part. Check
`component.category.confidence` before relying on the classification.
The label `"Unknown"` is a string, not Python's `None`.

### group

**Type:** [`DesignStringHeuristic`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignStringHeuristic.md)

Broader family used to check related component categories together.

For example, an `LED` can belong to the `Diode` group and an `Amplifier` to the
`IC` group. For a resistor, both labels can be `Resistor`.

### is_passive

**Type:** [`DesignBooleanHeuristic`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignBooleanHeuristic.md)

The semantic library's assessment of whether this individual component is passive.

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

Named properties merged from the component and its parts, such as `Voltage` and `Tolerance`.

Names are matched without regard to case. The first non-empty value wins, with
component parameters checked before part parameters. A parameter can still be
present without a usable value.

### pins

**Type:** `tuple[`[`DesignSchematicPin`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md)`, ...]`

Pins from all parts of the component, including their connections to schematic nets.

Use `pin.net` to follow a connection. It can be `None` if the net cannot be
resolved. Use [pins_definitions](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#pins_definitions) for a compact summary instead.

### document

**Type:** [`DesignSchematicDocument`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicDocument.md)

The schematic sheet containing this placement.

Use `component.document.file_name` to identify the sheet in a report. When the
sheet is in `project.schematics`, both references point to the same object.

### footprint

**Type:** `str | None`

Name of the PCB footprint associated with the component, such as `RES_0603`.

Naming conventions vary between libraries. A footprint name need not be a
standard package code.

### hierarchy_path

**Type:** `str | None`

Location of the placement within the schematic hierarchy, such as `Controller > Power`.

Use the path to distinguish repeated instances of the same schematic sheet.
The [document](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#document) identifies the sheet itself.

### library_component_id

**Type:** `str | None`

Identifies the source library item across revisions.

Use this ID to find placements of the same library item. To distinguish versions
of that item, compare [library_component_revision_id](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#library_component_revision_id).
The item ID can be `None` when unavailable.

### library_component_revision_id

**Type:** `str | None`

Identifies the specific revision of the library item used by this placement.

Two placements can share a library item ID but use different revisions.
Check for `None` before comparing revision IDs.

### mpn

**Type:** `str | None`

Manufacturer part number resolved from component parameters or the part catalog.

The returned text can contain a placeholder or multiple identifiers. A comma
can also be part of a single part number, so splitting on commas is unreliable.
`None` means no part number was resolved.

### pins_definitions

**Type:** `tuple[str, ...] | None`

Compact pin descriptions from the semantic library, such as `1(Passive)` or `A1(Pwr)`.

These examples combine a pin identifier with its direction. Use [pins](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#pins)
to read individual properties or follow electrical connections rather than
parsing the strings.

### value

**Type:** `str | None`

Text resolved from component parameters, such as `10k`, `100nF` or a part identifier.

The value is not necessarily numeric. Even zero resistance can be written as
`0` or `0R`. Check for `None` before interpreting the text.
