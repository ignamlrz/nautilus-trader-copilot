# Accounting: balances, margins, and account types

Source:
[accounting.md](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/accounting.md)
and the [`MarginAccount` stub](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/model/__init__.pyi#L3104-L3196).
For a mutable overview, see the current
[Accounting documentation](https://nautilustrader.io/docs/latest/concepts/accounting/);
the pinned revision above remains authoritative for this reference.
Evidence level: **source read**, with the signatures below **introspected on
the `2.0.0rc11` wheel** and the examples executed there; no upstream accounting
test was run ([provenance](../provenance.md), [validation](../validation.md)).
Portfolio-level valuation is in [portfolio](portfolio.md); position PnL in
[positions](positions.md).

## What it is and when it matters

Each account tracks balances (`total`, `locked`, `free` per currency), margins
(margin accounts), and the events that changed them. It matters whenever a
strategy sizes orders against free balance, reads margin, or a backtest must
reproduce a venue's collateral rules. It applies to backtest and live; backtest
starting balances and margin-model selection are in
[backtesting](backtesting/index.md).

## Account types ([§Account types](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/accounting.md#L11-L126))

| Type | Python class (wheel) | Locks |
| --- | --- | --- |
| Cash | `CashAccount(event, calculate_account_state, allow_borrowing=False)` | Buy notional, sell inventory, negative-price sell disposal cost |
| Margin | `MarginAccount(event, calculate_account_state)` | Initial margin for orders + maintenance margin for positions |
| Betting | `BettingAccount(event, calculate_account_state)` | Venue stake; no leverage |
| Wallet | `WalletAccount(event, calculate_account_state)` | Local pending-order reservations; selected by the Blockchain adapter, documented as not production-ready |

Semantics worth knowing before a design decision:

- **Cash sells** reserve the base asset. Instruments with `base_currency()` of
  `None` (equities, binary options) lock only a negative-price disposal cost;
  live inventory is enforced by the venue, not locally.
- **Simulated short-selling check** (backtest/sandbox, cash accounts, equity and
  binary option): a sell's remaining quantity must not exceed long inventory.
  With `oto_full_trigger=false` (documented default) a full-size exit can be
  rejected after a partial entry fill. Whether to change it is a navigator decision.
- **Reduce-only** orders add no reservation/initial margin, except negative-price
  cash sells and Wallet input assets.
- **`calculate_account_state=False`**: balances and margins come from the venue;
  fill-driven calculation is skipped, risk checks use reported free balance.
- **Wallet**: incoming `locked`/`free` are ignored (totals only); a negative total
  is rejected; ERC-20 allowances are never balances.

## Balance model ([§Balance model](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/accounting.md#L128-L154))

`AccountBalance(total, locked, free)` requires all three; the invariant
`total == locked + free` is enforced: on the wheel a mismatch raised
`ValueError`. The clamping constructors `from_total_and_locked`,
`from_total_and_free`, `from_money_total_and_locked` are **Rust-only** (adapter
code); they are not on the Python class (`hasattr` was false for the wheel's
public names: `copy`, `currency`, `free`, `from_dict`, `locked`, `to_dict`, `total`).

## Currency, precision, and settlement ([§L156-L254](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/accounting.md#L156-L254))

- Values keep their source currency until an explicit conversion succeeds; an
  unavailable value is never treated as zero. Accounts without a base currency
  keep separate native buckets.
- PnL and calculated balances retain amounts below display precision (e.g. a
  `0.000001 USD` profit survives a two-decimal display). Details in
  [positions](positions.md) (PnL and precision section).
- Internal PnL is **not** a clearing statement: venue rules (CME, Eurex examples
  in the source) round booked cash differently. If matching a statement is a
  requirement, the navigator must specify the product's settlement rules.

## Margin scopes and queries ([§L256-L400](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/accounting.md#L256-L400))

`MarginBalance(initial, maintenance, instrument_id=None)`: with an
`instrument_id` it is **per-instrument** (isolated or calculated margin);
with `None` it is **account-wide**, keyed by currency (cross margin).

| Scope | `MarginAccount` methods (all `(self, /, ...)` on the wheel) |
| --- | --- |
| Per-instrument | `margin(instrument_id)`, `initial_margin(instrument_id)`, `maintenance_margin(instrument_id)`, `margins()`, `initial_margins()`, `maintenance_margins()` |
| Account-wide | `account_margin(currency)`, `account_initial_margin(currency)`, `account_maintenance_margin(currency)`, `account_margins()`, `account_initial_margins()`, `account_maintenance_margins()` |
| Both | `total_initial_margin(currency)`, `total_maintenance_margin(currency)` → `Money` |
| Mutation exposed | `update_initial_margin(instrument_id, initial_margin)`, `update_maintenance_margin(instrument_id, maintenance_margin)`, `set_default_leverage(default_leverage)`, `set_leverage(instrument_id, leverage)`, `apply(event)` |
| Calculation | `calculate_initial_margin(instrument, quantity, price, use_quote_for_inverse=None)`, `calculate_maintenance_margin(...)`, `calculate_balance_locked(instrument, side, quantity, price, use_quote_for_inverse=None)`, `calculate_commission(...)`, `calculate_pnls(instrument, fill, position=None)` |
| Balances (all account types) | `balance(currency=None)`, `balance_total/free/locked(currency=None)`, `balances()`, `balances_total/free/locked()`, `starting_balances()`, `to_dict()` |

`events` and `last_event` are **properties** on the wheel (not called with `()`).

Point queries return `None` when absent; totals return `Money`. Per-instrument
queries do not see account-wide entries (a cross-margin venue yields `{}`/`None`).
`update_margin`, `clear_*margin`, `set_margin_model` are Rust-only.

**`apply()` replaces both margin stores** from the incoming `AccountState`; it
does not merge. Balances carried replace their currency; omitted currencies stay.
Verified below: a per-instrument entry disappeared after applying an event with
only an account-wide entry.

Portfolio-level margin queries (`instrument_initial_margins`,
`instrument_maintenance_margins`) and `portfolio.account()` (a detached copy)
are covered in [portfolio](portfolio.md).

## Margin models ([§L402-L534](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/accounting.md#L402-L534))

| Model | Formula | Default |
| --- | --- | --- |
| `LeveragedMarginModel()` | `(notional / leverage) * margin_init` (and `margin_maint`) | `MarginAccount` default |
| `StandardMarginModel()` | `notional * margin_init`; leverage ignored | opt-in |
| Subclass of `MarginModel` | `calculate_initial_margin` / `calculate_maintenance_margin(instrument, quantity, price, leverage, use_quote_for_inverse=None)` → `Money` | opt-in |

Selection: `margin_model=` on `BacktestEngine.add_venue()`,
`BacktestVenueConfig`, or `SandboxExecutionClientConfig` (only `add_venue` was
executed). Probe on the wheel, with an explicit `fee_model`: `add_venue` accepted
`StandardMarginModel()`, a `MarginModel` subclass, and bare `MarginModel()`;
`object()` raised `TypeError: Cannot convert object to MarginModel`. In the
[reports run](reports.md#practical-examples) the maintenance margin for
100,000 AUD/USD was `210.19 USD` with the default model and `2101.86 USD` with
`StandardMarginModel`. With `default_leverage=None`, `add_venue` gave a default
leverage of `10` (observed). `StandardMarginModel` is not a Python subclass of
`MarginModel` (MRO checked on the wheel: `[StandardMarginModel, object]`).

Under `HEDGING`, the accounts manager folds sub-positions into one hypothetical
net position before applying the model, so margin follows net exposure.
Custom callbacks must not touch the cache/portfolio; portfolio-side failures
silently keep the previous margin, risk-side failures reject the order.

## Practical example

Executed on the 2.0.0rc11 wheel. Reproduces the source's EUR/USD worked example
and the `apply()` replacement rule (values illustrative, not policy):

```python
from decimal import Decimal

from nautilus_trader.core import UUID4
from nautilus_trader.model import (AccountBalance, AccountId, AccountState, AccountType, Currency,
                                   MarginAccount, MarginBalance, Money, Price, Quantity, Venue)
from nautilus_trader.testkit.providers import TestInstrumentProvider

USD = Currency.from_str("USD")
EURUSD = TestInstrumentProvider.default_fx_ccy("EUR/USD", Venue("SIM"))  # margin_init 0.03
balance = AccountBalance(Money(1_000, USD), Money(0, USD), Money(1_000, USD))
state = AccountState(AccountId("SIM-001"), AccountType.MARGIN, [balance], [], True, UUID4(), 0, 0,
                     base_currency=USD)
account = MarginAccount(state, calculate_account_state=False)
account.set_leverage(EURUSD.id, Decimal(50))
# Default model is LeveragedMarginModel: (110_000 / 50) * 0.03
print(account.calculate_initial_margin(EURUSD, Quantity.from_int(100_000), Price.from_str("1.10000")))

account.update_initial_margin(EURUSD.id, Money(66, USD))  # per-instrument store
print(account.initial_margin(EURUSD.id), account.total_initial_margin(USD))

cross = MarginBalance(Money(500, USD), Money(250, USD), None)  # account-wide store
account.apply(AccountState(AccountId("SIM-001"), AccountType.MARGIN, [balance], [cross], True,
                           UUID4(), 1, 1, base_currency=USD))
print(account.margins(), account.account_initial_margin(USD), account.total_initial_margin(USD))

try:
    AccountBalance(Money(100, USD), Money(10, USD), Money(80, USD))
except ValueError as e:
    print("ValueError:", e)
```

Observed: `66.00 USD`; `66.00 USD 66.00 USD`; `{} 500.00 USD 500.00 USD`
(per-instrument entry dropped by `apply`); `ValueError: \`total\` (100.00 USD) -
\`locked\` (10.00 USD) != \`free\` (80.00 USD)`.

## Questions for the navigator

- Which account type and OMS does the venue use? Cash, margin, betting, or wallet?
- Calculated (`calculate_account_state=True`) or venue-reported state?
- Which margin model and leverage reflect the venue? (No default is policy.)
- Does the venue report margin per instrument, account-wide, or both?
- Must results match a clearing statement (settlement rounding rules)?
- For cash equity sells: is `oto_full_trigger` behavior acceptable?

## Pitfalls

- Using per-instrument queries on a cross-margin venue and reading `None` as zero margin.
- Emitting partial `AccountState` margin snapshots: `apply()` drops omitted margin entries.
- Assuming leverage reduces margin under `StandardMarginModel`.
- Calling Rust-only constructors (`AccountBalance::from_total_and_locked`) from Python.
- Treating internal native-precision PnL as booked venue cash.
- Forgetting that a backtest venue now requires an explicit `fee_model`
  (`add_venue` without it raised `ValueError` on the wheel).

## Checklist

- [ ] Account type, OMS, base currency, and starting balances decided by the navigator.
- [ ] Margin model and leverage chosen and documented; verified with one calculation.
- [ ] Margin scope matched to the venue's reporting shape.
- [ ] Balance invariant respected when building `AccountBalance` in Python.
- [ ] Settlement/rounding expectations stated if statements must reconcile.
