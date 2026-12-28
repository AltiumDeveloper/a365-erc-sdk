# DesignStringHeuristic

A label that Altium 365 inferred, such as a component category, and its confidence.

Also importable as `StringHeuristic`.

| Field | Type | Description |
| --- | --- | --- |
| [`confidence`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignStringHeuristic.md#confidence) | `str` | How confident Altium 365 is in the label. |
| [`value`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignStringHeuristic.md#value) | `str \| None` | Inferred label, such as `LED` for a component category or `Diode` for its group. |

## Fields

### confidence

**Type:** `str`

How confident Altium 365 is in the label. Even a `HIGH` confidence label can be wrong.

Known levels are `HIGH`, `MEDIUM`, `LOW` and `UNKNOWN`. Allow for new levels. See
[Use inferred values](https://docs.developer.altium.com/a365-erc-sdk/altium_api.md#use-inferred-values) for how to use confidence
in a check.

### value

**Type:** `str | None`

Inferred label, such as `LED` for a component category or `Diode` for its group.

`None` means no label was returned. Altium 365 can also return the string
`"Unknown"`, so check for both.
