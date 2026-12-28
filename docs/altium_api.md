# Design Model

Use `load_design_data` to load a design, then follow the links between its
components, pins and nets. To report violations, see [Custom Validation](https://docs.developer.altium.com/a365-erc-sdk/checks.md).

## Load design data

### Choose a design

When your check runs, Altium 365 puts the project ID in `input_parameters`. Pass
`input_parameters` to the loader to load that project:

```python
project = load_design_data(context, input_parameters)
```

The loader returns a [DesignData](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignData.md) object.

To load a different design, pass your own dictionary instead:

```python
project = load_design_data(context, {"project_id": "YOUR-PROJECT-ID"})
```

The keys in the dictionary depend on what you want to load:

| What to load | Keys |
| --- | --- |
| A project | `project_id` |
| A specific revision of a project | `project_id` and `project_revision_id` |
| An uploaded design | `upload_id` |

### Choose a variant

The base design is loaded by default. To load a variant, pass either `variant_name`
or `variant_id` as a keyword argument, not in `input_parameters`:

```python
project = load_design_data(context, input_parameters, variant_name="Production")
```

Use a variant name defined in the project. Only `project.schematic_model` changes.
`project.variants` still lists every variant.

### If data is not available

The loader raises `RuntimeError` if there is no design data. The message tells you
whether the data is still being generated. If a newer version is being generated,
the loader returns the data that is already available.

## Follow electrical connections

Use these properties to move between objects:

* `pin.net` is the net connected to the pin, or `None` if the SDK can't find it.
* `pin.component` is the component that owns the pin, or `None` if the SDK can't find it.
* `component.document` and `pin.document` are the schematic sheets they appear on.
* `variation.no_variant_component` is the original component. [`variation.component`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignVariation.md#component) is the fitted one, or `None` if the component is not fitted.

Use these properties to identify objects:

| Property | Identifies |
| --- | --- |
| `component.design_component_id` | The component in the design |
| `pin.pin_id` | The pin |
| `net.net_id` | The net |
| `component.library_component_id` | The library item, or `None` if unavailable |
| `component.library_component_revision_id` | The specific revision of the library item, or `None` if unavailable |

## Understand pin properties

Suppose `U2` has two ground pins. Both can have the [name](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md#name)
`GND`, but their numbers might be `3` and `7`. Their full names might be `U2-3`
and `U2-7`. Use `pin.number` to distinguish them and `pin.net` to check what
each one actually connects to.

`electrical_type` is the type assigned in the schematic. `direction` is a shorter
label derived from it. For example:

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
can serve. A pin can list several functions but has only one electrical type.
A component with `Passive` pins is not necessarily passive itself.

## Use inferred values

Altium 365 infers these properties from the design. `component.type_` is
different: a user assigns it.

| Property | Question it helps answer |
| --- | --- |
| [component.category](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#category) | What kind of component is this, such as an LED? |
| [component.group](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#group) | Which broader family does it belong to, such as diodes? |
| [component.is_passive](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md#is_passive) | Is this component classified as passive? |
| [net.is_power](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md#is_power) | Is this net part of the power distribution network? |

Read `.value` for the result and `.confidence` for how reliable it is: `HIGH`,
`MEDIUM`, `LOW` or `UNKNOWN`. Even a `HIGH` confidence result can be wrong.
`UNKNOWN` means confidence is unavailable, even if there is a value. If your check
needs strong evidence, select only `HIGH`:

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

For details, see [DesignStringHeuristic](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignStringHeuristic.md) and
[DesignBooleanHeuristic](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignBooleanHeuristic.md).

## Handle missing data

Models are read-only. If a field's type includes `None`, check for `None` before
using it. On `project`, this applies to `schematic_model`, `schematics`,
`variants`, `configuration` and `version`.

Most collections, such as `parameters` and `pins`, are never `None`. They are
empty when there are no entries.

Some collections, such as [diff_pair_classes](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md#diff_pair_classes),
can be `None`. Here, `None` means the data is unavailable, and an empty collection
means there are no entries:

```python
classes = net.diff_pair_classes
if classes is None:
    print("Class information unavailable")
elif not classes:
    print("No classes listed")
else:
    print(", ".join(classes))
```

To treat both cases the same way, iterate over `net.diff_pair_classes or ()`.

## Save a design

Use `model_dump()` or `model_dump_json()` to save any model. In the output, a
pin's links to its component and net contain only their IDs.
