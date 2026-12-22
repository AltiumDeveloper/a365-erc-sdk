# DesignCustomCheckConfigurationItem

Represents a custom check configuration item in the design.

| Field | Type | Description |
| --- | --- | --- |
| [`custom_check_id`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignCustomCheckConfigurationItem.md#custom_check_id) | `str` | Identifier for matching a configuration entry to a specific custom check. |
| [`error_report_level`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignCustomCheckConfigurationItem.md#error_report_level) | `str` | Controls whether a violation is reported and which severity it receives. |
| [`name`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignCustomCheckConfigurationItem.md#name) | `str` | Display label chosen for the check, such as `Missing voltage rating`. |

## Fields

### custom_check_id

**Type:** `str`

Identifier for matching a configuration entry to a specific custom check.

Use the ID for comparisons and [name](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignCustomCheckConfigurationItem.md#name) for display.

### error_report_level

**Type:** `str`

Controls whether a violation is reported and which severity it receives.

| Known value | Reporting behavior |
| --- | --- |
| `NO_REPORT` | Suppress the violation report. |
| `WARNING` | Report a warning. |
| `ERROR` | Report an error. |
| `FATAL` | Report a fatal error. |

Allow for new levels. Do not interpret an unfamiliar value as `NO_REPORT`.

### name

**Type:** `str`

Display label chosen for the check, such as `Missing voltage rating`.

This names the check itself, not the reason reported for an individual violation.
