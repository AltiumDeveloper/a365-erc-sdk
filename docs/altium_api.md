# Design Model

Use `altium_api.v1` to load a design and follow its electrical connections.
For reporting rule violations, see [Custom Validation](https://docs.developer.altium.com/a365-erc-sdk/checks.md). Model
classes can be imported from the same namespace or accessed through `models`:

```python
from altium_api.v1 import DesignData, models

assert DesignData is models.DesignData
```

## Load design data

`load_design_data(context, input_parameters)` returns a `DesignData` snapshot.
Pass `design_id` (a GUID or workspace GRID) or `upload_id`. If both are supplied,
`upload_id` takes precedence. Use `project_revision_id` to select a project revision.
Each key is also accepted in camelCase and PascalCase, such as `designId` or `UploadId`.
`project_id` is an alias for `design_id`; a supplied design ID takes precedence.

The design ID is a lookup input and is not returned on the snapshot. An upload
can be loaded without a managed project ID.
`project.version` is the stored design-data schema version, or `None` when unavailable.

Read components and nets from `project.schematic_model`, and project metadata,
schematics and variants from the root. Omit both `variant_name` and `variant_id`,
or leave both blank, for the base design. Pass a variant name or ID for a named variant.
Filtering affects only the schematic model; the variant catalog stays complete.
Pass selectors as keyword arguments, not as entries in the runner's dictionary:
`load_design_data(context, input_parameters, variant_name="Production")`.
The SDK returns available data even while a newer generation is running. When
there is no snapshot, the loader distinguishes an in-progress generation from no data.

The [model fields](https://docs.developer.altium.com/a365-erc-sdk/reference.md) are frozen. Collections are tuples; a required field
whose type includes `None` can still have a null value. Use `model_dump()` or
`model_dump_json()` to serialize a model.

## Follow electrical connections

On a loaded project, `pin.net` is the same `DesignSchematicNet` instance as the
matching entry in `project.schematic_model.nets`. Use `pin.net.name` for its name.
`pin.component` refers to its owning placement when that placement can be resolved.
Components and pins always have a `document`. It is the same object
as the matching entry in `project.schematics` when available. Parent-document lists
omit unresolved targets. `variation.no_variant_component` is the base placement;
`variation.component` is the fitted placement, or `None` for a not-fitted part.
Both carry their own values, even when they have the same component ID and hierarchy path.
Pin back-references serialize as keys so a snapshot can be saved without cycles.

Use `component.design_component_id`, `pin.pin_id`, and `net.net_id` for object IDs.
`component.library_component_id` identifies the library item;
`component.library_component_revision_id` identifies its specific revision.
Either can be `None` when unavailable.

## Understanding pin properties

Suppose `U2` has two ground pins. Both can have the [name](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#name)
`GND`, but their numbers might be `3` and `7`. Their full names might be `U2-3`
and `U2-7`. Use `pin.number` to distinguish them and `pin.net` to check what
each one actually connects to.

`electrical_type` records the schematic classification. `direction` is a shorter
label derived from it. Here are some examples, not an exhaustive list:

| `pin.electrical_type` | `pin.direction` |
| --- | --- |
| `eElectricInput` | `In` |
| `eElectricOutput` | `Out` |
| `eElectricIO` | `BiDir` |
| `eElectricPassive` | `Passive` |
| `eElectricPower` | `Pwr` |
| `eElectricHiZ` | `HiZ` |
| `eElectricOpenCollector` | `OC` |

[Functions](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#functions) describe the roles a pin
can serve. A pin can list multiple functions but have only one electrical type.
A `Passive` pin does not imply that the component itself is passive.

## Working with inferred values

The component's vault type (`component.type_`) is assigned by a user. The service
infers the following properties when it generates design data:

| Property | Question it helps answer |
| --- | --- |
| [component.category](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#category) | What kind of part is this, for example an LED? |
| [component.group](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#group) | Which broader family does it belong to, for example diodes? |
| [component.is_passive](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#is_passive) | Is this particular part classified as passive? |
| [net.is_power](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md#is_power) | Is this connection part of the power distribution network? |

Read `.value` for the result and `.confidence` for the service's assessment of it.
`HIGH`, `MEDIUM` and `LOW` describe confidence, not certainty. `UNKNOWN` means
confidence is unavailable, even if a value was returned. A check that requires
strong evidence can explicitly select `HIGH`:

```python
project = load_design_data(context, input_parameters)
if project.schematic_model is not None:
    for net in project.schematic_model.nets:
        power = net.is_power
        if power.value is True and power.confidence == "HIGH":
            print(net.name)
```

Do not treat every other net as a signal net. A negative result (`False`),
a missing result (`None`) and a positive result with low confidence are different cases.

The model names are [`DesignStringHeuristic`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignStringHeuristic.md) and
[`DesignBooleanHeuristic`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignBooleanHeuristic.md);
`StringHeuristic` and `BooleanHeuristic` are aliases of the same classes.

## Handling unavailable data

`schematic_model`, `schematics`, `variants` and `configuration` can be `None`.
When their owner is present, all `parameters`, component `pins`, net `pins` and
`rules`, schematic `parent_documents`, variant `variations`, and configuration
`custom_checks` are tuples, empty when there are no entries.

For optional collections such as [diff_pair_classes](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md#diff_pair_classes),
distinguish unavailable data from an empty list of memberships when it matters to your check:

```python
classes = net.diff_pair_classes
if classes is None:
    print("Class information unavailable")
elif not classes:
    print("No classes listed")
else:
    print(", ".join(classes))
```

If both cases should skip the check, iterate over `net.diff_pair_classes or ()`.
