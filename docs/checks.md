# Custom Validation

Use `ValidationResult` to report the violations your check finds. Create one result
per run, add each violation to it, and return the result from `onExecute`.

```python
from altium_api.v1 import ValidationResult, load_design_data


def onExecute(context, input_parameters):
    project = load_design_data(context, input_parameters)
    model = project.schematic_model
    if model is None:
        raise RuntimeError("No schematic model is available for this project")

    result = ValidationResult()
    for component in model.components:
        if not (component.designator or "").strip():
            result.add_violation("Component has no designator", component)
    return result
```

If the check finds no violations, return the empty result. If the check can't run,
raise an error. An empty result would look like a pass.

## Report a violation

Call `add_violation()` with a message and the affected object:

```python
result.add_violation("Component has no designator", component)
```

The object can be a component, pin, net or variant. Pass the object itself, not
its ID. Any other type raises `TypeError`.

## What the result contains

Altium 365 converts the returned result to JSON. Violations are grouped if they
have the same message and are on the same schematic sheet. If there are no
violations, the list is empty (`[]`).

A component or pin violation also includes the variant ID and name in these cases:

* You loaded a specific variant.
* The component is the fitted component of a variation, or the pin belongs to one.

For method details, see [ValidationResult](https://docs.developer.altium.com/a365-erc-sdk/reference/ValidationResult.md).
