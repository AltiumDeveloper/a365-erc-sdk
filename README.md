# Altium ERC SDK

Documentation for the Python SDK used to write custom **Electrical Rule Checks (ERC)** in Altium 365.

**Read the docs: <https://docs.developer.altium.com/a365-erc-sdk/>**

## Overview

A custom ERC check is a Python script that runs in Altium 365 against a design project. With the
`altium_api.v1` SDK, your script can:

- **Load design data**: components, pins, nets, parameters, design rules, schematic documents and variants
- **Follow electrical connections**: from a component to its pins, and from a pin to its net
- **Select a variant**: check the base design or a named variant
- **Report violations**: attach a reason to a component, pin, net or variant and return the result to Altium 365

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

## Documentation

- [Getting Started](https://docs.developer.altium.com/a365-erc-sdk/): create a check and test it on a project
- [Design Model](https://docs.developer.altium.com/a365-erc-sdk/altium_api/): load design data and follow its connections
- [Custom Validation](https://docs.developer.altium.com/a365-erc-sdk/checks/): report violations
- [Reference](https://docs.developer.altium.com/a365-erc-sdk/reference/): every function, class and model of `altium_api.v1`

## License

The SDK is provided as part of the Altium 365 platform. Usage requires a valid Custom ERC Checks license.
