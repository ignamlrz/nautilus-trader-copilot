# NautilusTrader instrument types

This page is an index to the Python-facing instrument model and a prompt for
backlog/story discovery; it does not choose an instrument for the user.
Authoritative source for this library:
[instrument concepts at the pinned v2 revision](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/instruments/index.md).
The supplied [current instrument guide](https://nautilustrader.io/docs/latest/concepts/instruments/)
is mutable and supplemental. Each type links to a local detailed reference.
Evidence is **source read**; examples were not executed, constructor signatures
were not introspected on the wheel, and no tests were run for these references,
except [`CryptoOption`](crypto_option.md) and
[`OptionContract`](option_contract.md), whose rc11 constructors changed: their
signatures were introspected and examples executed on the `2.0.0rc11` wheel.
See [provenance](../../provenance.md) and
[validation](../../validation.md).

Python examples use `nautilus_trader.model`. Type names and classes in this
table describe the pinned v2 documentation; check the selected consumer
runtime and adapter documentation before relying on a field, symbol, or
capability.

## Constructor field shorthand

The detailed pages group repeated optional fields. `quantity limits` means
`max_quantity` and `min_quantity: Quantity | None = None`; `notional limits`
means `max_notional` and `min_notional: Money | None = None`; `price limits`
means `max_price` and `min_price: Price | None = None`. Margin pairs are
`margin_init` and `margin_maint: Decimal | None`, defaulting to `0` unless
stated otherwise. `tick_scheme: str | None` and `info: dict | None` default
to `None`. Optional `exchange` fields are `str | None = None`.

## Instrument type catalogue

| Type | `InstrumentClass` | Summary | Detailed reference | Official website docs | Pinned repository Markdown |
| --- | --- | --- | --- | --- | --- |
| `Equity` | `SPOT` | Listed share or ETF traded on a cash market | [Equity](equity.md) | [web](https://nautilustrader.io/docs/latest/concepts/instruments/equity/) | [source](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/instruments/equity.md) |
| `CurrencyPair` | `SPOT` | Fiat or crypto spot pair with base and quote currencies | [CurrencyPair](currency_pair.md) | [web](https://nautilustrader.io/docs/latest/concepts/instruments/currency_pair/) | [source](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/instruments/currency_pair.md) |
| `Commodity` | `SPOT` | Spot commodity, such as gold or oil | [Commodity](commodity.md) | [web](https://nautilustrader.io/docs/latest/concepts/instruments/commodity/) | [source](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/instruments/commodity.md) |
| `Cfd` | `CFD` | Contract for difference tracking an underlying | [Cfd](cfd.md) | [web](https://nautilustrader.io/docs/latest/concepts/instruments/cfd/) | [source](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/instruments/cfd.md) |
| `IndexInstrument` | `SPOT` | Reference index; not directly tradable | [IndexInstrument](index_instrument.md) | [web](https://nautilustrader.io/docs/latest/concepts/instruments/index_instrument/) | [source](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/instruments/index_instrument.md) |
| `TokenizedAsset` | `SPOT` | Tokenized asset on a crypto venue | [TokenizedAsset](tokenized_asset.md) | [web](https://nautilustrader.io/docs/latest/concepts/instruments/tokenized_asset/) | [source](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/instruments/tokenized_asset.md) |
| `FuturesContract` | `FUTURE` | Dated futures contract | [FuturesContract](futures_contract.md) | [web](https://nautilustrader.io/docs/latest/concepts/instruments/futures_contract/) | [source](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/instruments/futures_contract.md) |
| `FuturesSpread` | `FUTURES_SPREAD` | Exchange-defined multi-leg futures strategy | [FuturesSpread](futures_spread.md) | [web](https://nautilustrader.io/docs/latest/concepts/instruments/futures_spread/) | [source](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/instruments/futures_spread.md) |
| `CryptoFuture` | `FUTURE` | Dated crypto futures contract | [CryptoFuture](crypto_future.md) | [web](https://nautilustrader.io/docs/latest/concepts/instruments/crypto_future/) | [source](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/instruments/crypto_future.md) |
| `CryptoFuturesSpread` | `FUTURES_SPREAD` | Exchange-defined multi-leg crypto futures strategy | [CryptoFuturesSpread](crypto_futures_spread.md) | [web](https://nautilustrader.io/docs/latest/concepts/instruments/crypto_futures_spread/) | [source](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/instruments/crypto_futures_spread.md) |
| `CryptoPerpetual` | `SWAP` | Crypto perpetual futures contract | [CryptoPerpetual](crypto_perpetual.md) | [web](https://nautilustrader.io/docs/latest/concepts/instruments/crypto_perpetual/) | [source](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/instruments/crypto_perpetual.md) |
| `PerpetualContract` | `SWAP` | Perpetual futures contract across asset classes | [PerpetualContract](perpetual_contract.md) | [web](https://nautilustrader.io/docs/latest/concepts/instruments/perpetual_contract/) | [source](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/instruments/perpetual_contract.md) |
| `OptionContract` | `OPTION` | Exchange-traded put or call option | [OptionContract](option_contract.md) | [web](https://nautilustrader.io/docs/latest/concepts/instruments/option_contract/) | [source](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/instruments/option_contract.md) |
| `OptionSpread` | `OPTION_SPREAD` | Exchange-defined multi-leg options strategy | [OptionSpread](option_spread.md) | [web](https://nautilustrader.io/docs/latest/concepts/instruments/option_spread/) | [source](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/instruments/option_spread.md) |
| `CryptoOption` | `OPTION` | Option on a crypto underlying | [CryptoOption](crypto_option.md) | [web](https://nautilustrader.io/docs/latest/concepts/instruments/crypto_option/) | [source](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/instruments/crypto_option.md) |
| `CryptoOptionSpread` | `OPTION_SPREAD` | Exchange-defined multi-leg crypto options strategy | [CryptoOptionSpread](crypto_option_spread.md) | [web](https://nautilustrader.io/docs/latest/concepts/instruments/crypto_option_spread/) | [source](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/instruments/crypto_option_spread.md) |
| `BinaryOption` | `BINARY_OPTION` | Binary instrument that settles to 0 or 1 | [BinaryOption](binary_option.md) | [web](https://nautilustrader.io/docs/latest/concepts/instruments/binary_option/) | [source](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/instruments/binary_option.md) |
| `BettingInstrument` | `SPORTS_BETTING` | Sports or gaming market selection | [BettingInstrument](betting_instrument.md) | [web](https://nautilustrader.io/docs/latest/concepts/instruments/betting_instrument/) | [source](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/instruments/betting_instrument.md) |
| `SyntheticInstrument` | n/a | Formula-derived local instrument | [SyntheticInstrument](synthetic_instrument.md) | [web](https://nautilustrader.io/docs/latest/concepts/instruments/synthetic_instrument/) | [source](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/instruments/synthetic_instrument.md) |

`InstrumentClass` is a broad classification, not a substitute for the
concrete type's definition. In the pinned taxonomy, spot instruments,
derivatives (futures, options, swaps, and CFDs), and other instruments
(betting and synthetic) are grouped separately. Similar names do not
guarantee identical fields, settlement, adapter support, or execution
behavior.

## Shared fields that affect a story

Most concrete instrument definitions include some of these shared properties:

| Field | Why it matters |
| --- | --- |
| `id`, `raw_symbol` | Nautilus identity and the provider/venue symbol mapping |
| `price_precision`, `size_precision` | Representable price and quantity precision |
| `price_increment`, `size_increment` | Minimum price and quantity steps |
| `multiplier`, `lot_size` | Contract and venue sizing semantics |
| `min_quantity`, `max_quantity`, `min_notional`, `max_notional` | Order constraints when known |
| `min_price`, `max_price`, `tick_scheme` | Price bounds and price-grid navigation |
| `margin_init`, `margin_maint` | Instrument margin rates where applicable |
| `info`, `ts_event`, `ts_init` | Source metadata and definition timestamps |

The actual fields and semantics vary by concrete instrument. Use the pinned
type-specific reference rather than assuming every listed field applies.
Instrument definition and adapter symbology also affect how data, orders,
positions, accounting, and portfolio calculations identify the same market.

## Tick schemes

The pinned guide describes `FixedTickScheme` for a constant price increment
and `TieredTickScheme` when increments change across price ranges. A named
scheme must be registered before it is used by an instrument; register custom
schemes before loading instrument definitions from a catalog that refers to
them. Fixed increments use the exact `Price` type. Verify constructor details
and precision limits in the type reference and consumer's v2 public API.

## Backlog and story questions

When instrument selection affects the outcome, ask the navigator to identify:

- The actual market/contract and its venue, not only a ticker-like symbol.
- The required concrete instrument type and any spread legs or expiry details.
- The authoritative instrument definition and data source/provider.
- Price/size precision, increments, limits, multiplier, and relevant margin
  or settlement semantics for the use case.
- Whether the venue adapter supports the required data and order behavior.

Do not select a `CurrencyPair`, perpetual, option, future, or synthetic
instrument based on naming alone. Do not fill missing instrument fields from
another venue or invent a contract specification. For backtesting, also check
that the market-data granularity matches the venue's
[`book_type`](../backtesting/index.md#data-granularity-must-fit-the-venue).

## Evidence limits

The catalogue and per-type references summarize the pinned instrument pages.
Use the official website URLs for user-facing documentation requests; use the
revision-pinned repository Markdown when exact v2 details are needed internally.
`/latest/` is mutable and supplemental. Except for the two option sheets noted
above, examples are documentation-derived sketches, not executed tests or
signature introspection. These pages are not a
complete adapter support matrix or guarantee of current venue metadata; inspect
the consumer runtime and selected adapter's pinned guide before coding.
