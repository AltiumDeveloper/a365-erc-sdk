# DesignStringHeuristic

A value inferred from schematic data, together with the confidence in that inference.

A text classification inferred by the service, such as a component category or group.

Also importable as `StringHeuristic`.

| Field | Type | Description |
| --- | --- | --- |
| [`confidence`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignStringHeuristic.md#confidence) | `str` | Confidence in the inferred value, or UNKNOWN when unavailable. |
| [`value`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignStringHeuristic.md#value) | `str \| None` | The inferred value, or null when it could not be determined. |

## Fields

### confidence

**Type:** `str`

Confidence in the inferred value, or UNKNOWN when unavailable. Known values: UNKNOWN, LOW, MEDIUM, HIGH. New values may be added; clients must tolerate unknown values.

The confidence label the service assigned to this inference.

### value

**Type:** `str | None`

The inferred value, or null when it could not be determined.

The classification label assigned to the design object.
