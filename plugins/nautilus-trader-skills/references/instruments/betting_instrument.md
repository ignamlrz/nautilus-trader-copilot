# BettingInstrument

`BettingInstrument` represents one selection/runner in a sports or gaming
market. It uses asset class `ALTERNATIVE` and instrument class `SPORTS_BETTING`.

## Constructor fields

Python uses `instrument_id` (`id` in Rust). Required: identity/symbol
(`InstrumentId`, `Symbol`); `event_type_id`, `competition_id`, `event_id`,
`selection_id: int`; event/competition/market/selection names and country code
(`str`); `event_open_date`, `market_start_time: int`; `betting_type`,
`market_id`, `market_name`, `market_type: str`; `selection_handicap: float`;
`currency: Currency`; price/size precision (`int`), increments (`Price`,
`Quantity`), and `ts_event/ts_init: int`. Optional/default: quantity/notional/
price limits `None`, margin rates `1`, `tick_scheme=None`, `info=None` (types
and paired field names are in the [constructor shorthand](README.md#constructor-field-shorthand)).

## Market and accounting notes

- Each runner is its own instrument; event, competition, market, and selection
  metadata preserve the venue hierarchy.
- Tick schemes often represent valid odds steps. The documented margin default
  is `1`, reflecting full-stake reservation; do not assume another venue uses
  identical risk/accounting rules.
- Identity, selection, handicap, currency, increments, limits, and margins affect
  quote handling, orders, positions, and account calculations.
- Related: [`BinaryOption`](binary_option.md) models binary outcomes, not general
  betting selections.

## Python example

The source includes a full Betfair selection constructor; this abbreviated sketch
is not executed. Supply the required event/market/selection fields from venue data.

```python
from nautilus_trader.model import BettingInstrument, Currency, InstrumentId, Price, Quantity, Symbol, Venue

selection = BettingInstrument(
    instrument_id=InstrumentId(Symbol("market-runner"), Venue("BETFAIR")),
    raw_symbol=Symbol("market-runner"), event_type_id=1, event_type_name="Sport",
    competition_id=2, competition_name="Competition", event_id=3, event_name="Event",
    event_country_code="GB", event_open_date=0, betting_type="ODDS",
    market_id="market", market_name="Winner", market_type="MATCH_ODDS",
    market_start_time=0, selection_id=4, selection_name="Runner", selection_handicap=0.0,
    currency=Currency.from_str("GBP"), price_precision=2, size_precision=2,
    price_increment=Price.from_str("0.01"), size_increment=Quantity.from_str("0.01"),
    ts_event=0, ts_init=0,
)
```

## Adapters and evidence

Pinned docs identify Betfair. Adapter support and event metadata are venue-specific.

- [Pinned v2 BettingInstrument definition](https://github.com/nautechsystems/nautilus_trader/blob/224ed24dbc1e98f4779a93592a7c7c8e49fafd85/docs/concepts/instruments/betting_instrument.md)
- [Official website documentation](https://nautilustrader.io/docs/latest/concepts/instruments/betting_instrument/) (mutable; user-facing reference)
- Source documentation read; example not executed and Python signatures not introspected.
