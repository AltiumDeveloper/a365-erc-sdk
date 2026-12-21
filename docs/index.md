# Getting started with custom ERC checks

A custom electrical rule check reads an Altium 365 design and reports violations
against design objects. See [Design Model](https://docs.developer.altium.com/a365-erc-sdk/altium_api.md) for the available fields
and [Custom Validation](https://docs.developer.altium.com/a365-erc-sdk/checks.md) for how to report violations.

## Create and test a check

Your organization needs a Custom ERC Checks license. In **Admin > Customization >
Electrical Rule Checks**, select **Add** and name the check. In the **Assigned**
column, select **Assign > Create Script**.

![Custom ERC check creation dialog](https://docs.developer.altium.com/a365-erc-sdk/assets/images/screenshot-1-43308dfed9afe9e2c887b8186ca2d7d7.jpg)

Save the script and select **Test Run**. Enter the ID of the project to check.

![Test Run project prompt](https://docs.developer.altium.com/a365-erc-sdk/assets/images/screenshot-2-46c228d988752d14aa5220e98ecbf6d1.jpg)

Inspect **Console** for script output and **Response** for reported violations.

![Console and Response tabs](https://docs.developer.altium.com/a365-erc-sdk/assets/images/screenshot-3-e58b8f93045f1678994fa77133c4f4bc.jpg)

## Check a required parameter

Suppose your design requires a nonblank `Voltage` parameter on U1. This script
reports the component when the parameter is absent, null or blank. Change the
designator to match the component your rule applies to.

```python
from altium_api.v1 import ValidationResult, load_design_data


def onExecute(context, input_parameters):
    project = load_design_data(context, input_parameters)
    result = ValidationResult()
    if project.schematic_model is None:
        return result
    for component in project.schematic_model.components or ():
        if component.designator != "U1":
            continue
        has_voltage = any(
            (parameter.name or "").casefold() == "voltage"
            and (parameter.value or "").strip()
            for parameter in component.parameters
        )
        if not has_voltage:
            result.add_violation("U1 requires a Voltage parameter", component)
    return result
```

The runner calls `onExecute` and converts the returned `ValidationResult` to the
response dictionary. Attach the relevant component, pin or net to each violation;
when nothing matches, return the empty result.
