# Design Model

Use `altium_api.v1` to load a design and follow its electrical connections.
For reporting rule violations, see [Custom Validation](https://docs.developer.altium.com/a365-erc-sdk/checks.md). Model
classes can be imported from the same namespace or accessed through `models`:

```python
from altium_api.v1 import DesignData, models

assert DesignData is models.DesignData
```

## Load design data

`load_design_data(context, input_parameters)` returns a `DesignData` snapshot.
Pass `design_id` (a GUID or workspace GRID) or `upload_id`. If both are supplied,
`upload_id` takes precedence. Use `project_revision_id` to select a project revision.
Each key is also accepted in camelCase and PascalCase, such as `designId` or `UploadId`.
`project_id` is an alias for `design_id`; a supplied design ID takes precedence.

The design ID is a lookup input and is not returned on the snapshot. An upload
can be loaded without a managed project ID.
`project.version` is the stored design-data schema version, or `None` when unavailable.

Read components and nets from `project.schematic_model`, and project metadata,
schematics and variants from the root. Omit both `variant_name` and `variant_id`,
or leave both blank, for the base design. Pass a variant name or ID for a named variant.
Filtering affects only the schematic model; the variant catalog stays complete.
Pass selectors as keyword arguments, not as entries in the runner's dictionary:
`load_design_data(context, input_parameters, variant_name="Production")`.
The SDK returns available data even while a newer generation is running. When
there is no snapshot, the loader distinguishes an in-progress generation from no data.

The [model fields](https://docs.developer.altium.com/a365-erc-sdk/reference.md) are frozen. Collections are tuples; a required field
whose type includes `None` can still have a null value. Use `model_dump()` or
`model_dump_json()` to serialize a model.

On a loaded project, `pin.net` is the same `DesignSchematicNet` instance as the
matching entry in `project.schematic_model.nets`. Use `pin.net.name` for its name.
`pin.component` refers to its owning placement when that placement can be resolved.
Components and pins always have a `document`. It is the same object
as the matching entry in `project.schematics` when available. Parent-document lists
omit unresolved targets. `variation.no_variant_component` is the base placement;
`variation.component` is the fitted placement, or `None` for a not-fitted part.
Both carry their own values, even when they have the same component ID and hierarchy path.
Pin back-references serialize as keys so a snapshot can be saved without cycles.

`schematic_model`, `schematics`, `variants` and `configuration` can be `None`.
When their owner is present, all `parameters`, component `pins`, net `pins` and
`rules`, schematic `parent_documents`, variant `variations`, and configuration
`custom_checks` are tuples, empty when there are no entries.

Use `component.design_component_id`, `pin.pin_id`, and `net.net_id` for object IDs.
`component.library_component_id` identifies the library item;
`component.library_component_revision_id` identifies its specific revision.
Either can be `None` when unavailable.
The component's vault type is `component.type_`. Its `category`, `group`, and `is_passive`,
and the net's `is_power`, each have a `value` and `confidence`. A `None` value means
unknown; for example, `net.is_power.value is False` is different from `None`.
The model names are [`DesignStringHeuristic`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignStringHeuristic.md) and
[`DesignBooleanHeuristic`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignBooleanHeuristic.md);
`StringHeuristic` and `BooleanHeuristic` are aliases of the same classes.
