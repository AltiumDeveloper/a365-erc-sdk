# Reference

Everything below is importable from `altium_api.v1`. Model classes are also available through `altium_api.v1.models`. Model instances are frozen, and their collections are tuples.

## Functions

| Name | Description |
| --- | --- |
| [`load_design_data`](https://docs.developer.altium.com/a365-erc-sdk/reference/load_design_data.md) | Loads the design or upload named in the runner inputs and returns its design data snapshot. |

## Models

| Name | Description |
| --- | --- |
| [`DesignData`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignData.md) | Represents the design data extracted from a design project. |
| [`DesignSchematicModel`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicModel.md) | The schematic portion of the design, containing components and nets for the requested variant selection. |
| [`DesignComponent`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md) | Represents a component in the design. |
| [`DesignComponentParameter`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponentParameter.md) | Represents a parameter associated with a component. |
| [`DesignSchematicPin`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md) | Represents a pin on a component or part. |
| [`DesignPinParameter`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignPinParameter.md) | Represents a parameter associated with a pin. |
| [`DesignSchematicNet`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md) | Represents a net (electrical connection) in the design. |
| [`DesignSchematicNetParameter`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNetParameter.md) | Represents a parameter associated with a net. |
| [`DesignDifferentialPair`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignDifferentialPair.md) | Represents a differential pair and its associated positive and negative nets. |
| [`DesignNetRule`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignNetRule.md) | Represents a rule associated with a net. |
| [`DesignNetRuleAttribute`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignNetRuleAttribute.md) | Represents an attribute associated with a rule. |
| [`DesignVariant`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignVariant.md) | Represents a project variant in the design. |
| [`DesignVariation`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignVariation.md) | Represents a variation applied to a component within a project variant. |
| [`DesignSchematicDocument`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicDocument.md) | Represents a schematic document in the design. |
| [`DesignConfiguration`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignConfiguration.md) | Represents the configuration settings for a design. |
| [`DesignCustomCheckConfigurationItem`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignCustomCheckConfigurationItem.md) | Represents a custom check configuration item in the design. |
| [`DesignStringHeuristic`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignStringHeuristic.md) | A value inferred from schematic data, together with the confidence in that inference. |
| [`DesignBooleanHeuristic`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignBooleanHeuristic.md) | A value inferred from schematic data, together with the confidence in that inference. |

## Classes

| Name | Description |
| --- | --- |
| [`ValidationResult`](https://docs.developer.altium.com/a365-erc-sdk/reference/ValidationResult.md) | Collects the violations a check finds and converts them to the runner response. |
