# Getting started with custom electrical rule checks

Custom electrical rule checks (ERC) use Python scripts to validate Altium 365
project data and report violations against specific design objects.

## How a check runs

Each script must define `onExecute(context, input_parameters)`. Altium 365
calls it once per run. `context` provides access to Altium 365, and
`input_parameters` contains the run inputs, including the project ID.

1. Pass both arguments to [load_design_data](https://docs.developer.altium.com/a365-erc-sdk/reference/load_design_data.md) to load the design.
2. Apply your rule to the components, pins or nets in `project.schematic_model`.
3. For each violation, call [result.add_violation()](https://docs.developer.altium.com/a365-erc-sdk/reference/ValidationResult.md#add_violation) with a message and the affected object. Pass the object itself, not its ID or designator.
4. Return the [ValidationResult](https://docs.developer.altium.com/a365-erc-sdk/reference/ValidationResult.md), even if it is empty.

## Create and test a check

1. In your Altium 365 workspace, open **Admin > Extension Points > Project** and select the **Validation** tab.

   ![Validation tab with the Electrical Rule Checks list](https://docs.developer.altium.com/a365-erc-sdk/assets/images/screenshot-1-26f61801d5558ff5a17bac43033f5874.png)

2. Select **Add**. A new check named **Default Name** appears in the list.
3. In the **Check** column for the new check, select **Assign > Create Script**.

   ![Assign menu with the Create Script and Create Text Rule options](https://docs.developer.altium.com/a365-erc-sdk/assets/images/screenshot-2-b591a5fde9fed46753d8781651392cd8.png)

:::note
The editor opens with a default script. It always reports a violation on the
first component, so you can confirm that reporting works.
:::

### Test violation reporting

Replace the default script with the following Altium Python SDK v1 example.
It also prints the component count to the **Console**.

```python
from altium_api.v1 import ValidationResult, load_design_data


def onExecute(context, input_parameters):
    print("Fetching design data")
    project = load_design_data(context, input_parameters)
    model = project.schematic_model
    if model is None:
        raise RuntimeError("No schematic model is available for this project")

    result = ValidationResult()
    print(f"Components: {len(model.components)}")
    if model.components:
        result.add_violation("Test violation: first component", model.components[0])
    return result
```

Select **Save**, then **Test Run**. In **Script Run Parameters**, open the
**Value** list next to **ProjectId** and select a project with at least one
schematic component. Select **Run**.

![Script Run Parameters dialog with the project list open](https://docs.developer.altium.com/a365-erc-sdk/assets/images/screenshot-3-ced11ba6c45a297dafa9e99d0cd42a90.png)

### Verify the result

**Console** displays output from `print()`, along with progress messages from
the loader. In this example, `Components: 3` means that the base design
contains three components.

![Console tab showing the component count](https://docs.developer.altium.com/a365-erc-sdk/assets/images/screenshot-4.png)

**Response** displays the script result. For a design with at least one
component, the `violations` entry contains `Test violation: first component`.

![Response tab showing the test violation](https://docs.developer.altium.com/a365-erc-sdk/assets/images/screenshot-5.png)

If the component count is zero, the script returns an empty result. If the
schematic model is unavailable, the script raises an error.

### View the violation on the schematic

You can also test a saved check from the **Validation** tab and open the
violation in the design.

1. Return to **Admin > Extension Points > Project** and select the **Validation** tab.
2. Open the three-dot menu for the check and select **Test**.

   ![Three-dot menu of a check with the Test option](https://docs.developer.altium.com/a365-erc-sdk/assets/images/screenshot-6-d940e58f2ec53833d6c8430510118b0d.png)

3. Select a project in the **Value** list, then select **Test**. A notification shows that the check is running.

   ![Test Script dialog with the ProjectId parameter](https://docs.developer.altium.com/a365-erc-sdk/assets/images/screenshot-7-228ce3498cc7872741d12e8b3ecd742a.png)

4. When the notification changes to **Run successful**, select **Open Design**.

   ![Run successful notification with the Open Design button](https://docs.developer.altium.com/a365-erc-sdk/assets/images/screenshot-8-90fece3a98f9c67f7af0156037915feb.png)

:::note
**Run successful** means that the script finished without a runtime exception. It
does not mean that the design has no violations.
:::

The design opens at the violation, with the affected object highlighted on the
schematic. The **ERC Report** panel shows the message, the report level, the check
name and the affected objects. The example below shows the violation from the
default script.

![Schematic with component C1 highlighted and the ERC Report panel open](https://docs.developer.altium.com/a365-erc-sdk/assets/images/screenshot-9-fe945e647c9c5b06a6c31ce460a06c2e.png)

## Work with design data

### Design data

`load_design_data` returns a [DesignData](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignData.md) object, named
`project` in these examples. It lists the schematic sheets in `project.schematics` and
the design variants in `project.variants`. Project settings are available
in `project.configuration`.

For electrical checks, use `project.schematic_model` to access components,
pins and nets.

The script in [Test violation reporting](https://docs.developer.altium.com/a365-erc-sdk/index.md#test-violation-reporting) assigns
`project.schematic_model` to `model`. To try one of the next two
examples, insert it in that script just above `result = ValidationResult()`, at
the same indentation level.

### Components, pins and nets

Start with `model.components` for a check that applies to each component. Use
`component.pins` and `pin.net` to find the net each pin connects to.

```python
for component in model.components:
    for pin in component.pins:
        if pin.net is not None:
            print(component.designator, pin.number, pin.net.name)
```

For a check that applies once per net, iterate over `model.nets` instead.
Several pins can refer to the same net.

### Parameters

Each [component parameter](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponentParameter.md) has a name
and a value. To confirm the parameter names used in a project, print them
for a specific component:

```python
for component in model.components:
    if component.designator == "U1":
        for parameter in component.parameters:
            print(parameter.name, parameter.value)
```

Names must match in full: `Voltage` does not match `Voltage Rating`. A parameter
can also exist without a value.

### Variants and inferred values

* `load_design_data` loads the base design unless you [choose a variant](https://docs.developer.altium.com/a365-erc-sdk/altium_api.md#choose-a-variant).
* Altium 365 infers some properties. `component.is_passive` tells you whether a component is passive. `net.is_power` tells you whether a net carries power. Each has a `value` and a `confidence` level. Check both, as shown in [Use inferred values](https://docs.developer.altium.com/a365-erc-sdk/altium_api.md#use-inferred-values).

## Write your own check

1. Select the objects the rule applies to and confirm that the script finds them.
2. Inspect the relevant properties in **Console** before writing the validation logic.
3. Define what counts as a violation, and report it on the affected object.
4. Test the rule with a known passing case and a known failing case.

### Check a required parameter

Replace the test script with the following rule. Set `TARGET` to the
designator of the component to check. The default is `U1`.

The rule looks for a parameter named `Voltage`, ignoring case. It checks that
the value is not blank, but does not check the number or units.

```python
from altium_api.v1 import ValidationResult, load_design_data

TARGET = "U1"


def has_voltage(component):
    return any(
        parameter.name.casefold() == "voltage" and (parameter.value or "").strip()
        for parameter in component.parameters
    )


def onExecute(context, input_parameters):
    project = load_design_data(context, input_parameters)
    model = project.schematic_model
    if model is None:
        raise RuntimeError("No schematic model is available for this project")

    result = ValidationResult()
    checked = 0
    for component in model.components:
        if component.designator != TARGET:
            continue
        checked += 1
        if not has_voltage(component):
            result.add_violation(f"{TARGET} requires a Voltage parameter", component)
    print(f"Components checked for {TARGET}: {checked}")
    return result
```

Save the script and select **Test Run** again. Select the same project.

### Interpret the result

Check the component count in **Console** before interpreting **Response**.
For `TARGET = "U1"`, the possible outcomes are:

* **No match:** `Components checked for U1: 0` means the rule did not evaluate any component. Verify the designator in `TARGET`.
* **Violation:** `U1 requires a Voltage parameter` means the parameter is missing, has no value or contains only whitespace.
* **Pass:** A positive component count and `"[]"` in `violations` indicate that every matching component has a value that is not blank.

## Best practices

* Keep `onExecute` focused on loading data and returning the result. Put each rule in a separate function so it can be tested independently.
* Don't let missing data look like a pass. If a rule requires a schematic model, report an error when the model is unavailable.
* Check inferred values explicitly. `False` means no. `None` means the result is unavailable. Choose a confidence level appropriate for the rule.
* Use `print()` for diagnostic output in **Console**. Use `add_violation()` for violations that belong in **Response**.
* Report each violation on the most specific object available. If the issue is with one pin, report the pin, not the entire component.

## Next steps

* [Design Model](https://docs.developer.altium.com/a365-erc-sdk/altium_api.md) explains how to select a variant, follow electrical connections and handle missing data.
* [Custom Validation](https://docs.developer.altium.com/a365-erc-sdk/checks.md) describes which objects a check can report and how violations are grouped.
* [SDK reference](https://docs.developer.altium.com/a365-erc-sdk/reference.md) lists the functions, models and fields in `altium_api.v1`, including their types and examples.
