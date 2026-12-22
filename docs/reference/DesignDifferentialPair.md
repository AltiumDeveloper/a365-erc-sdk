# DesignDifferentialPair

Represents a differential pair and its associated positive and negative nets.

| Field | Type | Description |
| --- | --- | --- |
| [`negative_net`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignDifferentialPair.md#negative_net) | [`DesignSchematicNet`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md)` \| None` | Connection assigned to the negative side of the pair, for example `USB_D-`. |
| [`positive_net`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignDifferentialPair.md#positive_net) | [`DesignSchematicNet`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md)` \| None` | Connection assigned to the positive side of the pair, for example `USB_D+`. |

## Fields

### negative_net

**Type:** [`DesignSchematicNet`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md)` | None`

Connection assigned to the negative side of the pair, for example `USB_D-`.

Follow `negative_net.pins` to inspect its endpoints. The reference can be `None`
even when the positive side is available.

### positive_net

**Type:** [`DesignSchematicNet`](https://docs.developer.altium.com/a365-erc-sdk/reference/DesignSchematicNet.md)` | None`

Connection assigned to the positive side of the pair, for example `USB_D+`.

Use the pair's references rather than guessing polarity from name suffixes.
Check for `None` before reading the net's properties.
