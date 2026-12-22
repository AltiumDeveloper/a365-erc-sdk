# DesignBooleanHeuristic

A value inferred from schematic data, together with the confidence in that inference.

A Boolean inferred by the service, such as whether a net carries power.

Also importable as `BooleanHeuristic`.

| Field | Type | Description |
| --- | --- | --- |
| [`confidence`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignBooleanHeuristic.md#confidence) | `str` | How much confidence the service assigns to the answer, independently of whether it is positive or negative. |
| [`value`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignBooleanHeuristic.md#value) | `bool \| None` | The inferred answer to a yes-or-no question, or `None` if no answer is available. |

## Fields

### confidence

**Type:** `str`

How much confidence the service assigns to the answer, independently of whether it is positive or negative.

Known levels are `HIGH`, `MEDIUM`, `LOW` and `UNKNOWN`. An answer of `True`
or `False` can still have `UNKNOWN` confidence. Allow for new levels.
See [Working with inferred values](https://docs.developer.altium.com/a365-erc-sdk/altium_api.md#working-with-inferred-values).

### value

**Type:** `bool | None`

The inferred answer to a yes-or-no question, or `None` if no answer is available.

`False` is a negative answer, not a missing one. Use `result.value is False`
to select only negative answers. `not result.value` would also match `None`.
