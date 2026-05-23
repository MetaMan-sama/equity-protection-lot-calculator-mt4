# Risk-Based Lot Size Calculator — MQL4 Script

A MetaTrader 4 utility script that computes the **optimal position lot size** for a given trade setup by deriving the currency-denominated risk amount from a configurable account risk percentage, dividing it by the stop loss value per lot (computed from `StopLossPips × MarketInfo(MODE_TICKVALUE) / MarketInfo(MODE_POINT)`), and adjusting the result against broker-imposed lot step, minimum, and maximum constraints via `NormalizeDouble()` and `MathFloor()` — outputting the complete sizing calculation to the MT4 Experts tab.

---

## Overview

Consistent risk-based position sizing is the foundation of sustainable trading. This script automates the full lot size calculation pipeline for any symbol and stop loss distance, removing the manual arithmetic that leads to sizing errors. It dynamically retrieves account equity via `AccountBalance()`, computes the allowable risk in account currency, resolves the tick value and point size for the active symbol via `MarketInfo()`, calculates the raw lot size as `riskAmount / stopLossValue`, and then normalizes the result to the broker's lot step using `NormalizeDouble(MathFloor(lotSize / lotStep) × lotStep, 2)`. The result is clamped to `[minLot, maxLot]` broker bounds and printed with full intermediate values for transparency and verification.

---

## Features

- **Full `MarketInfo()` property resolution** — retrieves `MODE_LOTSTEP`, `MODE_MINLOT`, `MODE_MAXLOT`, `MODE_TICKVALUE`, and `MODE_POINT` for the target symbol; aborts with a logged message if `tickValue <= 0 || lotStep <= 0`
- **Currency-denominated risk computation** — `riskAmount = (AccountRiskPercent / 100.0) × AccountBalance()` scales risk precisely to current account equity regardless of balance magnitude
- **Lot-step floor normalization** — `NormalizeDouble(MathFloor(lotSize / lotStep) × lotStep, 2)` rounds down to the nearest valid lot increment, preventing broker rejection errors from over-precise lot values
- **Broker constraint enforcement** — result clamped via `if (lotSize < minLot) lotSize = minLot` and `if (lotSize > maxLot) lotSize = maxLot` to ensure compatibility with all broker configurations
- **Dynamic symbol selection** — `TargetSymbol` defaults to empty string (resolved to `Symbol()` at runtime) but accepts any explicit symbol string for pre-trade sizing on non-chart instruments
- **Input validation** — `StopLossPips <= 0` and `AccountRiskPercent` out of `(0, 100]` range both abort with descriptive log messages before any calculation is attempted
- **Full calculation audit trail** — prints symbol, account balance, risk amount, stop loss pips, tick value, lot step, min lot, max lot, and final computed lot size to the Experts tab for complete transparency

---

## How It Works

1. `TargetSymbol` is resolved: empty string → `Symbol()`; non-empty → used directly
2. Input validation: `StopLossPips > 0` and `AccountRiskPercent` within `(0, 100]`; aborts with `Print()` on failure
3. `AccountBalance()` fetched; `riskAmount = (AccountRiskPercent / 100.0) × accountBalance`
4. `MarketInfo()` resolves `lotStep`, `minLot`, `maxLot`, `tickValue`, `point`; aborts if either `tickValue <= 0` or `lotStep <= 0`
5. `stopLossValue = StopLossPips × tickValue / point` — converts pip distance to per-lot currency cost
6. `lotSize = riskAmount / stopLossValue` → floored to lot step → clamped to `[minLot, maxLot]`
7. Full result printed: symbol, balance, risk amount, SL pips, tick value, lot step, min/max lot, final lot size

---

## Input Parameters

| Parameter             | Type   | Default | Description                                                               |
|-----------------------|--------|---------|---------------------------------------------------------------------------|
| `AccountRiskPercent`  | double | `1.0`   | Percentage of account balance to risk per trade (valid range: 0–100)      |
| `StopLossPips`        | double | `50`    | Stop loss distance in pips used to compute per-lot risk value             |
| `TargetSymbol`        | string | `""`    | Symbol to size for (empty = current chart symbol)                         |

---

## Output Format (Experts Log)

```
Calculated Lot Size: 0.03
Symbol: EURUSD
Account Balance: 10000.00
Risk Amount: 100.00
Stop Loss (Pips): 50
Tick Value: 1.00
Lot Step: 0.01
Minimum Lot: 0.01
Maximum Lot: 100.00
```

---

## Installation

1. Copy `Equity_Protection_001.mq4` to `MQL4/Scripts/` in your MT4 data folder
2. Compile in MetaEditor (F7)
3. Drag onto any chart from Navigator → Scripts
4. Configure inputs and click **OK**

---

## Requirements

- MetaTrader 4 (`#property strict` compatible build)
- MQL4 compiler (MetaEditor)

---

## License

MIT License

Copyright (c) 2026

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
