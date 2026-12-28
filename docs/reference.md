# Reference

Import everything on this page from `altium_api.v1`. The models are also available from `altium_api.v1.models`. Models are read-only.

## Functions

| Name | Description |
| --- | --- |
| [`load_design_data`](https://docs.developer.altium.com/a365-erc-sdk/reference/load_design_data.md) | Loads a design and returns its data. |

## Models

| Name | Description |
| --- | --- |
| [`DesignData`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignData.md) | The data loaded for a design: its schematic model, sheets, variants and settings. |
| [`DesignSchematicModel`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicModel.md) | The components and nets of the base design or the selected variant. |
| [`DesignComponent`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md) | A component in the schematic, with its properties, parameters and pins. |
| [`DesignComponentParameter`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponentParameter.md) | A named property of a component, such as `Voltage` = `16V`. |
| [`DesignSchematicPin`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md) | A pin of a component, with its electrical type and the net it connects to. |
| [`DesignPinParameter`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignPinParameter.md) | A named property of a pin, such as `Role` = `Supply`. |
| [`DesignSchematicNet`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md) | An electrical connection between pins. |
| [`DesignSchematicNetParameter`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNetParameter.md) | A named property of a net, such as `Impedance` = `50 Ohm`. |
| [`DesignDifferentialPair`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignDifferentialPair.md) | The positive and negative nets that carry a differential signal. |
| [`DesignNetRule`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignNetRule.md) | A design rule attached to a net, such as `Clearance`. |
| [`DesignNetRuleAttribute`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignNetRuleAttribute.md) | One setting of a net rule, such as `gap` = `6mil`. |
| [`DesignVariant`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignVariant.md) | An assembly variant of the project, such as `Prototype` or `Production`. |
| [`DesignVariation`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignVariation.md) | One difference between a variant and the base design, such as a component that is not fitted. |
| [`DesignSchematicDocument`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicDocument.md) | A schematic sheet in the project. |
| [`DesignConfiguration`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignConfiguration.md) | The custom checks configured for a design. |
| [`DesignCustomCheckConfigurationItem`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignCustomCheckConfigurationItem.md) | A custom check and how its violations are reported. |
| [`DesignStringHeuristic`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignStringHeuristic.md) | A label that Altium 365 inferred, such as a component category, and its confidence. |
| [`DesignBooleanHeuristic`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignBooleanHeuristic.md) | A yes-or-no answer that Altium 365 inferred, such as whether a net carries power, and its confidence. |

## Classes

| Name | Description |
| --- | --- |
| [`ValidationResult`](https://docs.developer.altium.com/a365-erc-sdk/reference/ValidationResult.md) | Collects the violations a check finds. |
