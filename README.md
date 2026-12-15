# @dwlf/indicators

Zero-dependency technical indicators for Node.js, browsers, and workers.

**Pure math — candles in, values out.** No market data, no side effects, no runtime dependencies.

## Install

```bash
npm install @dwlf/indicators
# or
pnpm add @dwlf/indicators
```

## Quick Start

```typescript
import { DSS, Bollinger, EMA } from '@dwlf/indicators';
import type { Candle } from '@dwlf/indicators';

const candles: Candle[] = [
  { t: 1700000000, o: 100, h: 105, l: 98, c: 103, v: 1000 },
  // ...
];

// Compute indicators — all functions take (candles, optionalParams)
const ema8 = EMA.computeEMA(candles, { length: 8 });
const dss = DSS.computeDSS(candles, { length: 10, smooth1: 9, signal: 5 });
const bb = Bollinger.computeBollingerBands(candles, { length: 20, standardDeviation: 2 });

// Detect events
const dssEvents = DSS.detectEvents(candles);
const { overbought, oversold } = DSS.resolveDssLevels(); // the 80/20 lines the level events cross
const emaEvents = EMA.detectEvents(candles, { length: 8 });
```

## Indicators

| Module | Description |
|--------|-------------|
| `DSS` | Double Smoothed Stochastic (Bressert) |
| `DSSState` | Streaming DSS state tracking |
| `Bollinger` | Bollinger Bands (upper, middle, lower, %B, bandwidth) |
| `ATR` | Wilder Average True Range and ATR% of close; `atr.regime.expansion` / `atr.regime.contraction` events when the ATR% percentile over a trailing window (default 100 bars) reaches the top (80) or bottom (20) band, once per episode until it returns past the reset percentile (50) |
| `RSI` | Wilder Relative Strength Index; `rsi.exit.overbought` / `rsi.exit.oversold` when RSI closes back inside 70 / 30, and `rsi.midline.bullish` / `rsi.midline.bearish` on a close across 50 |
| `ADX` | Wilder DMI / ADX (`+DI`, `-DI`, `ADX`); `adx.trend.started.bullish` / `.bearish` when ADX rises to 25 (direction from the DIs), `adx.trend.faded` when it then falls below 20, and `adx.di.cross.bullish` / `.bearish` when the DIs cross while ADX is at least 20 |
| `Divergence` | Price vs any oscillator (`LinePoint[]`) at pivots you supply: regular and hidden, bullish and bearish, as `<prefix>.divergence.<kind>.<direction>`, stamped at the bar the later pivot becomes knowable. See `docs/divergence.md` |
| `LevelInteraction` | How price interacts with levels you supply (horizontal, sloped or zone): formed, approached, tested, rejected, broken, retested, flipped, reclaimed, expired, ATR-scaled and stamped at the bar they become knowable. See `docs/level-interaction.md` |
| `EMA` | Exponential Moving Average with event detection |
| `SMA` | Simple Moving Average; price crosses (`sma.cross.above` / `.below`), golden and death crosses (`detectCrossoverEvents`), and close-confirmed `sma.reclaimed` / `sma.lost` (`detectReclaimEvents`: 2 closes at least half an ATR beyond the average, by default) |
| `EMACloud` | EMA cloud/ribbon (alignment, cloud hit) |
| `Swing` | Swing high/low detection. Formed and higher/lower high/low events are stamped at the bar the pivot becomes knowable (`lookback` bars after it); the pivot is `payload.pivotIndex` / `payload.pivotTime`. Breaks and sweeps are stamped at their own bar |
| `SwingBreak` | Swing break detection |
| `SwingSweep` | Liquidity sweep detection |
| `Fib` | Fibonacci retracement levels |
| `Trendline` | Trendline detection |
| `BreachDetection` | Trendline breach detection |

## Math Utilities

Low-level building blocks, also exported:

```typescript
import { ema, sma, atr, trueRange, rsi, rollingHighest, rollingLowest, standardDeviation } from '@dwlf/indicators';
```

## API Pattern

Every indicator follows the same pattern:

```typescript
// Compute raw values
const result = Module.computeX(candles, params?);

// Detect events (crossovers, threshold breaches, etc.)
const events = Module.detectEvents(candles, params?);

// Get event metadata (what events this indicator can emit)
const definitions = Module.getEventDefinitions();
```

## BYOC: Bring Your Own Candles

This library is intentionally data-source agnostic. Provide candles in the standard OHLCV format:

```typescript
type Candle = {
  t: number;  // timestamp (unix seconds or ms)
  o: number;  // open
  h: number;  // high
  l: number;  // low
  c: number;  // close
  v?: number; // volume (optional)
};
```

## Used By

This is the same indicator math that powers [DWLF](https://dwlf.co.uk) — a market intelligence platform for traders. The event detection, strategy engine, and cycle analysis that sit on top of these indicators are available via the DWLF platform.

## License

MIT
