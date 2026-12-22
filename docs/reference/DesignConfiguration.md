# DesignConfiguration

Represents the configuration settings for a design.

| Field | Type | Description |
| --- | --- | --- |
| [`custom_checks`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignConfiguration.md#custom_checks) | `tuple[`[`DesignCustomCheckConfigurationItem`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignCustomCheckConfigurationItem.md)`, ...]` | Custom electrical checks configured for the design and their reporting levels. |

## Fields

### custom_checks

**Type:** `tuple[`[`DesignCustomCheckConfigurationItem`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignCustomCheckConfigurationItem.md)`, ...]`

Custom electrical checks configured for the design and their reporting levels.

Use each entry's [error_report_level](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignCustomCheckConfigurationItem.md#error_report_level)
to see how a finding would be reported. An empty tuple means no entries are
listed; it does not mean the design passed validation.
