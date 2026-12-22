# BinaryOption

`BinaryOption` represents a yes/no or other binary-outcome contract. It has
instrument class `BINARY_OPTION`; the venue defines its payoff, allowed price
range, tick size, and settlement.

## Constructor fields

Python uses `instrument_id` (`id` in Rust). Required: `instrument_id: InstrumentId`,
`raw_symbol: Symbol`, `asset_class: AssetClass`, `currency: Currency`,
activation/expiry and event timestamps `int`, price/size precision `int`,
`price_increment: Price`, `size_increment: Quantity`.
Optional/default: `event_id/outcome/description: str | None = None`,
quantity/notional/price limits `None`, margin rates `0`, `tick_scheme=None`,
`info=None`. Multiplier and lot size are fixed at `1`.

## Market and accounting notes

- Many venues quote outcomes from zero to one, but the type does not impose a
  universal range; use the venue's exact bounds and tick scheme.
- `outcome` and `description` describe the selection; `event_id` groups markets
  within a venue. A shared event ID does not guarantee mutually exclusive
  outcomes, shared collateral, or identical settlement.
- The fields, currency, limits, and event association affect orders, positions,
  and accounting. Do not infer settlement rules from "yes/no" labels.

## Python example

Shortened from the pinned v2 example; not executed.

```python
import pandas as pd
from nautilus_trader.model import AssetClass, BinaryOption, Currency, InstrumentId, Price, Quantity, Symbol, Venue

outcome = BinaryOption(
    instrument_id=InstrumentId(Symbol("event-yes"), Venue("POLYMARKET")),
    raw_symbol=Symbol("event-yes"), asset_class=AssetClass.ALTERNATIVE,
    currency=Currency.from_str("USDC"), activation_ns=0,
    expiration_ns=pd.Timestamp("2024-01-01", tz="UTC").value,
    price_precision=3, size_precision=2, price_increment=Price.from_str("0.001"),
    size_increment=Quantity.from_str("0.01"), outcome="Yes",
    description="Example outcome", ts_event=0, ts_init=0,
)
```

## Adapters and evidence

Pinned docs list Hyperliquid, OKX, and Polymarket; verify exact market support
and settlement in the selected integration.

- [Pinned v2 BinaryOption definition](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/instruments/binary_option.md)
- [Official website documentation](https://nautilustrader.io/docs/latest/concepts/instruments/binary_option/) (mutable; user-facing reference)
- Source documentation read; example not executed and Python signatures not introspected.
