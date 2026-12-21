# DesignComponent

Represents a component in the design.

| Field | Type | Description |
| --- | --- | --- |
| [`design_component_id`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#design_component_id) | `str` | The unique identifier of the component within the design. |
| [`designator`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#designator) | `str \| None` | The designator of the component. |
| [`comment`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#comment) | `str \| None` | The comment associated with the component. |
| [`description`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#description) | `str \| None` | The description of the component. |
| [`type_`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#type_) | `str \| None` | The first user-assigned component type tag retrieved from the vault. |
| [`category`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#category) | [`DesignStringHeuristic`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignStringHeuristic.md) | The component classification resolved by the semantic model at generation time. |
| [`group`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#group) | [`DesignStringHeuristic`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignStringHeuristic.md) | The broader group derived from the component category, such as Audio for Microphone. |
| [`is_passive`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#is_passive) | [`DesignBooleanHeuristic`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignBooleanHeuristic.md) | Whether the component is inferred to be passive, with the same confidence as its category. |
| [`parameters`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#parameters) | `tuple[`[`DesignComponentParameter`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponentParameter.md)`, ...]` | Component and part parameters merged case-insensitively, using the first non-empty value with component parameters first. |
| [`pins`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#pins) | `tuple[`[`DesignSchematicPin`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md)`, ...]` | The pins from all parts of the component. |
| [`document`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#document) | [`DesignSchematicDocument`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicDocument.md) | The schematic document that contains this component. |
| [`footprint`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#footprint) | `str \| None` | The footprint of the component. |
| [`hierarchy_path`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#hierarchy_path) | `str \| None` | The hierarchy path of the component. |
| [`library_component_id`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#library_component_id) | `str \| None` | The identifier of the library component item. |
| [`library_component_revision_id`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#library_component_revision_id) | `str \| None` | The identifier of the library component revision. |
| [`mpn`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#mpn) | `str \| None` | The manufacturer part number resolved from parameters or the part catalog. |
| [`pins_definitions`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#pins_definitions) | `tuple[str, ...] \| None` | The pin definitions produced by the semantic library. |
| [`value`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#value) | `str \| None` | The component value resolved from its parameters. |

## Fields

### design_component_id

**Type:** `str`

The unique identifier of the component within the design.

### designator

**Type:** `str | None`

The designator of the component.

### comment

**Type:** `str | None`

The comment associated with the component.

### description

**Type:** `str | None`

The description of the component.

### type_

**Type:** `str | None`

The first user-assigned component type tag retrieved from the vault.

### category

**Type:** [`DesignStringHeuristic`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignStringHeuristic.md)

The component classification resolved by the semantic model at generation time.

### group

**Type:** [`DesignStringHeuristic`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignStringHeuristic.md)

The broader group derived from the component category, such as Audio for Microphone.

### is_passive

**Type:** [`DesignBooleanHeuristic`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignBooleanHeuristic.md)

Whether the component is inferred to be passive, with the same confidence as its category.

### parameters

**Type:** `tuple[`[`DesignComponentParameter`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponentParameter.md)`, ...]`

Component and part parameters merged case-insensitively, using the first non-empty value with component parameters first.

### pins

**Type:** `tuple[`[`DesignSchematicPin`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md)`, ...]`

The pins from all parts of the component.

### document

**Type:** [`DesignSchematicDocument`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicDocument.md)

The schematic document that contains this component.

### footprint

**Type:** `str | None`

The footprint of the component.

### hierarchy_path

**Type:** `str | None`

The hierarchy path of the component.

### library_component_id

**Type:** `str | None`

The identifier of the library component item.

### library_component_revision_id

**Type:** `str | None`

The identifier of the library component revision.

### mpn

**Type:** `str | None`

The manufacturer part number resolved from parameters or the part catalog.

### pins_definitions

**Type:** `tuple[str, ...] | None`

The pin definitions produced by the semantic library.

### value

**Type:** `str | None`

The component value resolved from its parameters.
