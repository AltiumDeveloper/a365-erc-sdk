# DesignStringHeuristic

A value inferred from schematic data, together with the confidence in that inference.

A text classification inferred by the service, such as a component category or group.

Also importable as `StringHeuristic`.

| Field | Type | Description |
| --- | --- | --- |
| [`confidence`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignStringHeuristic.md#confidence) | `str` | How much confidence the service assigns to the label, not a guarantee that the label is correct. |
| [`value`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignStringHeuristic.md#value) | `str \| None` | Inferred label, such as `LED` for a component category or `Diode` for its group. |

## Fields

### confidence

**Type:** `str`

How much confidence the service assigns to the label, not a guarantee that the label is correct.

Known labels are `HIGH`, `MEDIUM`, `LOW` and `UNKNOWN`. Allow for new labels.
See [Working with inferred values](https://docs.developer.altium.com/a365-erc-sdk/altium_api.md#working-with-inferred-values)
for how to use confidence in a check.

### value

**Type:** `str | None`

Inferred label, such as `LED` for a component category or `Diode` for its group.

`None` means no label was returned. The service can also return the literal
string `"Unknown"`, so checking only for non-empty text does not establish
that the classification is useful.
