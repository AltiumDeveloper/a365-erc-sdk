# DesignCustomCheckConfigurationItem

Represents a custom check configuration item in the design.

| Field | Type | Description |
| --- | --- | --- |
| [`custom_check_id`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignCustomCheckConfigurationItem.md#custom_check_id) | `str` | The identifier of the custom check. |
| [`error_report_level`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignCustomCheckConfigurationItem.md#error_report_level) | `str` | The error level at which violations of this check are reported. |
| [`name`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignCustomCheckConfigurationItem.md#name) | `str` | The name of the custom check. |

## Fields

### custom_check_id

**Type:** `str`

The identifier of the custom check.

### error_report_level

**Type:** `str`

The error level at which violations of this check are reported. Known values: NO_REPORT, WARNING, ERROR, FATAL. New values may be added; clients must tolerate unknown values.

### name

**Type:** `str`

The name of the custom check.
