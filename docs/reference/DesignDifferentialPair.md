# DesignDifferentialPair

The positive and negative nets that carry a differential signal.

| Field | Type | Description |
| --- | --- | --- |
| [`negative_net`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignDifferentialPair.md#negative_net) | [`DesignSchematicNet`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md)` \| None` | The negative net of the pair, such as `USB_D-`. |
| [`positive_net`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignDifferentialPair.md#positive_net) | [`DesignSchematicNet`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md)` \| None` | The positive net of the pair, such as `USB_D+`. |

## Fields

### negative_net

**Type:** [`DesignSchematicNet`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md)` | None`

The negative net of the pair, such as `USB_D-`.

Follow `negative_net.pins` to inspect its endpoints. The reference can be `None`
even when the positive side is available.

### positive_net

**Type:** [`DesignSchematicNet`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md)` | None`

The positive net of the pair, such as `USB_D+`.

Use this field to get the polarity. Do not guess it from the net name.
Check for `None` before reading the net's properties.
