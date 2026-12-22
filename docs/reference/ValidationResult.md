# ValidationResult

Collects the violations a check finds and converts them to the runner response. Create one per run and return it from `onExecute`. See [Custom Validation](https://docs.developer.altium.com/a365-erc-sdk/checks.md).

```python
ValidationResult()
```

## Methods

### add_violation

```python
add_violation(
    violation_reason: str,
    obj: DesignComponent | DesignSchematicNet | DesignSchematicPin | DesignVariant,
) -> None
```

Attaches a human-readable reason to a component, net, pin or variant. Pass the object itself, not its ID. Other objects raise `TypeError`.

| Parameter | Type |
| --- | --- |
| `violation_reason` | `str` |
| `obj` | [`DesignComponent`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignComponent.md)` \| `[`DesignSchematicNet`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md)` \| `[`DesignSchematicPin`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicPin.md)` \| `[`DesignVariant`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignVariant.md) |

### to_result

```python
to_result() -> dict[str, str]
```

Groups the violations by document and reason. Returns a dictionary whose `violations` value is a JSON string; an empty result contains `"[]"`. The runner calls this method when `onExecute` returns a `ValidationResult`.
