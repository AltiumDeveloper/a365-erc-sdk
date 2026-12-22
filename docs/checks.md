# Custom Validation

Use `ValidationResult` from `altium_api.v1` to report what a rule found and
which design objects need attention. Create one result per run and return it
from `onExecute`, even when the design passes every check.

```python
from altium_api.v1 import ValidationResult, load_design_data


def onExecute(context, input_parameters):
    project = load_design_data(context, input_parameters)
    result = ValidationResult()
    if project.schematic_model is None:
        return result
    for component in project.schematic_model.components or ():
        if not (component.designator or "").strip():
            result.add_violation("Component has no designator", component)
    return result
```

## Validation

See [`ValidationResult`](https://docs.developer.altium.com/a365-erc-sdk/reference/ValidationResult.md) for the method signatures.

`add_violation(violation_reason, obj)` attaches a human-readable reason to a
v1 component, net, pin, or variant. Pass the object itself, not
its ID. Unsupported objects raise `TypeError`.

A pin violation carries the variant ID and name when the owner is a fitted variation
or the schematic was loaded with a filter matching one catalog variant. Unfiltered
schematic rows have no per-row variant field; the SDK does not guess it from a pin ID.

`to_result()` groups findings by document and reason. It returns a dictionary
whose `violations` value is a JSON string; an empty result contains `"[]"`.
The runner calls this method when you return a `ValidationResult`.
