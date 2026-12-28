# load_design_data

Loads a design and returns its data. See [Load design data](https://docs.developer.altium.com/a365-erc-sdk/altium_api.md#load-design-data) for examples.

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
| `context` | `ExecutionContext` | The execution context that Altium 365 passes to `onExecute`. |
| `input_parameters` | `dict` | The dictionary that identifies the design to load. |
| `variant_name` | `str \| None` | The name of the variant to load. Omit it to load the base design. |
| `variant_id` | `str \| None` | The ID of the variant to load. Use it instead of `variant_name`. |

`input_parameters` must contain `project_id` or `upload_id`:

* If it contains both, the upload is loaded.
* To load a specific project revision, add `project_revision_id`.
* `design_id` is another name for `project_id`. If both are present, `design_id` is used.
* Keys can also be in camelCase or PascalCase, such as `projectId` or `ProjectId`.

## Returns

[`DesignData`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignData.md): The loaded design data.

## Raises

| Exception | When |
| --- | --- |
| `ValueError` | `input_parameters` contains neither a project ID nor an upload ID. |
| `RuntimeError` | The design data is still being generated or is not available. |
