# DesignBooleanHeuristic

A yes-or-no answer that Altium 365 inferred, such as whether a net carries power, and its confidence.

Also importable as `BooleanHeuristic`.

| Field | Type | Description |
| --- | --- | --- |
| [`confidence`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignBooleanHeuristic.md#confidence) | `str` | How confident Altium 365 is in the answer, whether it is `True` or `False`. |
| [`value`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignBooleanHeuristic.md#value) | `bool \| None` | The inferred answer to a yes-or-no question, or `None` if no answer is available. |

## Fields

### confidence

**Type:** `str`

How confident Altium 365 is in the answer, whether it is `True` or `False`.

Known levels are `HIGH`, `MEDIUM`, `LOW` and `UNKNOWN`. An answer of `True`
or `False` can still have `UNKNOWN` confidence. Allow for new levels.
See [Use inferred values](https://docs.developer.altium.com/a365-erc-sdk/altium_api.md#use-inferred-values).

### value

**Type:** `bool | None`

The inferred answer to a yes-or-no question, or `None` if no answer is available.

`False` is a negative answer, not a missing one. Use `result.value is False`
to select only negative answers. `not result.value` would also match `None`.
