# load_design_data

Loads the design or upload named in the runner inputs and returns its design data snapshot. See [Load design data](https://docs.developer.altium.com/a365-erc-sdk/altium_api.md#load-design-data) for the accepted inputs and variant selection.

```python
def load_design_data(
    context: ExecutionContext,
    input_parameters: dict,
    *,
    variant_name: str | None = None,
    variant_id: str | None = None,
) -> DesignData
```

## Parameters

| Name | Type | Description |
| --- | --- | --- |
| `context` | `ExecutionContext` | The execution context the runner passes to `onExecute`. |
| `input_parameters` | `dict` | The input dictionary the runner passes to `onExecute`. It names the design (`design_id`) or upload (`upload_id`), and optionally `project_revision_id`. |
| `variant_name` | `str \| None` | The name of the variant to load. Omit both selectors, or leave them blank, for the base design. |
| `variant_id` | `str \| None` | The ID of the variant to load. |

## Returns

[`DesignData`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignData.md): The loaded snapshot.
