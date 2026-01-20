# Bitcoin/Ethereum Up/Down Strategy - Deep Analysis

## Executive Summary

This is a **market-neutral complete-set arbitrage strategy** for Polymarket's Bitcoin and Ethereum Up/Down binary markets. The strategy profits from pricing inefficiencies where the sum of UP + DOWN prices is less than 100 cents, not from predicting market direction.

**Key Insight**: ~90% of profitability comes from **execution edge** (paying below mid-price) rather than directional prediction.

---

## Strategy Overview

### Core Concept: Complete-Set Arbitrage

In a binary market, UP + DOWN must always equal 100 cents at resolution. The strategy exploits moments when:
- `bid_UP + bid_DOWN < 100 cents` → **Arbitrage opportunity**
- Edge = `100 cents - (bid_UP + bid_DOWN)`

**Example**: If UP bids at 48 cents and DOWN bids at 50 cents:
- Complete-set cost = 98 cents
- Edge = 2 cents (2%)
- If you buy both at these prices, you're guaranteed 100 cents at resolution = 2 cents profit

### Market Universe

The strategy trades **4 market types**:

| Market Type | Slug Pattern | Timeframe | Max Lifetime |
|------------|--------------|-----------|--------------|
| BTC 15m | `btc-updown-15m-*` | 15 minutes | 900 seconds |
| ETH 15m | `eth-updown-15m-*` | 15 minutes | 900 seconds |
| BTC 1h | `bitcoin-up-or-down-*` | 1 hour | 3600 seconds |
| ETH 1h | `ethereum-up-or-down-*` | 1 hour | 3600 seconds |

**Best Performer**: 15min-BTC markets generate ~70% of total PnL.

---

## Trading Logic Flow

### 1. Market Discovery & Filtering

- **Discovery**: Polls active markets every 30 seconds
- **Time Window**: Only trades within configured `min-seconds-to-end` to `max-seconds-to-end`
- **Data Requirements**: Must have **both** UP and DOWN top-of-book (TOB) data
- **Staleness Check**: TOB data older than 2 seconds is rejected

### 2. Edge Detection

**Complete-Set Edge Calculation**:
```
edge = 100 cents - (quote_price_UP + quote_price_DOWN)
```

**Minimum Edge Threshold**: 
- Default: `0.001` (0.1%) - very aggressive, near-zero filtering
- Strategy quotes both sides aggressively; edge emerges from spread capture

**Why Near-Zero Threshold?**
- Top traders don't pre-filter by edge
- Edge comes from **inventory skewing** and **spread capture**, not strict filtering
- Aggressive quoting increases fill probability

### 3. Pricing Strategy (Maker Mode)

**Default Mode**: Maker (limit orders at bid)

**Price Calculation**:
1. Read `bestBid` and `bestAsk` from TOB
2. Calculate `mid = (bestBid + bestAsk) / 2`
3. Calculate `spread = bestAsk - bestBid`
4. Apply inventory skew (see below)
5. **Wide Spread Handling** (spread ≥ 20 cents):
   - Quote near mid to avoid "1 cent bid" traps
   - `entry = mid - tickSize * max(0, improve-ticks - skewTicks)`
   
   **What is a "1 Cent Bid Trap"?**
   
   When the order book has a very wide spread (e.g., best bid = 1 cent, best ask = 99 cents), quoting at the best bid creates a "trap":
   - The bid is so far from fair value (mid ≈ 50 cents) that it will **never fill**
   - Your order sits on the book indefinitely, consuming capital without generating trades
   - The market is effectively illiquid at that price level
   
   **Example**: 
   - Best bid: 1 cent, Best ask: 99 cents (spread = 98 cents)
   - Mid-price: 50 cents
   - If you quote at 1 cent bid: Order sits unfilled (seller would never accept 1 cent when fair value is 50 cents)
   - Solution: Quote near mid (50 cents) to have a realistic chance of filling
   
   **Why This Matters**: In illiquid markets, blindly following "quote at best bid" logic can result in zero fills. The strategy detects wide spreads (≥ 20 cents) and shifts to mid-price quoting to maintain fill probability.
6. **Normal Spread**:
   - `entry = min(bestBid + tickSize * effectiveImproveTicks, mid)`
7. Round down to tick size
8. Never cross: if `entry >= bestAsk`, set `entry = bestAsk - tickSize`

**What is a "Tick"?**

A **tick** is the minimum price increment allowed by the exchange. It's the smallest unit by which you can adjust an order price.

**For Polymarket**:
- **Tick size**: Can be **1 cent**, **0.5 cents** (half-cent), or **0.1 cents** depending on the market
  - 1 cent tick: Valid prices are 0, 1, 2, 3 cents... (e.g., 45, 46, 47 cents)
  - 0.5 cent tick: Valid prices are 0, 0.5, 1.0, 1.5 cents... (e.g., 97.5, 98.0, 98.5 cents)
  - 0.1 cent tick: Valid prices are 0, 0.1, 0.2, 0.3 cents... (e.g., 45.1, 45.2, 45.3 cents)
- Prices must be multiples of the tick size (e.g., 45.5 cents is invalid if tick = 1 cent)
- The exchange enforces this to maintain orderly price discovery
- The strategy fetches the actual tick size per token from the exchange API

**Examples**:
- If best bid = 48 cents and tick size = 1 cent:
  - 1 tick improvement = 48 + 1 = **49 cents**
  - 2 tick improvement = 48 + 2 = **50 cents**
  - 0 ticks (default) = quote at **48 cents** (best bid)

- If best bid = 97.5 cents and tick size = 0.5 cents:
  - 1 tick improvement = 97.5 + 0.5 = **98.0 cents**
  - 2 tick improvement = 97.5 + 1.0 = **98.5 cents**
  - 0 ticks (default) = quote at **97.5 cents** (best bid)

- If best bid = 45.1 cents and tick size = 0.1 cents:
  - 1 tick improvement = 45.1 + 0.1 = **45.2 cents**
  - 2 tick improvement = 45.1 + 0.2 = **45.3 cents**
  - 0 ticks (default) = quote at **45.1 cents** (best bid)

**In the Formula**:
- `tickSize * effectiveImproveTicks` = how many cents to improve the bid
- If `improve-ticks = 0` and `skewTicks = 0`: Quote at best bid (no improvement)
- If `improve-ticks = 1`: Quote 1 cent above best bid
- The `min(..., mid)` ensures you never quote above mid-price

**Why Round to Tick Size?**
- Exchange rejects orders with invalid price precision
- Example: 45.5 cents is invalid if tick = 1 cent → must round to 45 cents or 46 cents
- Strategy rounds **down** to ensure order is accepted (conservative)

**Improve Ticks**: Default `0` (quote at best bid, no improvement)

### 4. Inventory Skewing (Hedging Mechanism)

**Purpose**: Balance UP/DOWN positions to maintain market neutrality

**How It Works**:
- Track per-market inventory: `inv_up_shares` and `inv_dn_shares`
- Calculate `imbalance = inv_up_shares - inv_dn_shares`
- If `imbalance > 0` (too much UP):
  - **Favor DOWN**: Raise DOWN bid, lower UP bid
- If `imbalance < 0` (too much DOWN):
  - **Favor UP**: Raise UP bid, lower DOWN bid

**Skew Calculation**:
```
abs_imbalance = |imbalance|
scale = clamp(abs_imbalance / imbalance_shares_for_max_skew, 0..1)
skew_ticks = round(scale * max_skew_ticks)
```

**Default Config**:
- `max-skew-ticks: 0` (disabled by default)
- `imbalance-shares-for-max-skew: 5000`

### 5. Position Sizing

**Discrete Time-to-End Sizing** (derived from 44k+ trade analysis):

#### BTC 15m (`btc-updown-15m-*`)
| Time to End | Shares |
|------------|--------|
| < 60s | 11 |
| 60-180s | 13 |
| 180-300s | 17 |
| 300-600s | 19 |
| ≥ 600s | 20 |

#### ETH 15m (`eth-updown-15m-*`)
| Time to End | Shares |
|------------|--------|
| < 60s | 8 |
| 60-180s | 10 |
| 180-300s | 12 |
| 300-600s | 13 |
| ≥ 600s | 14 |

#### BTC 1h (`bitcoin-up-or-down-*`)
| Time to End | Shares |
|------------|--------|
| < 60s | 9 |
| 60-180s | 10 |
| 180-300s | 11 |
| 300-600s | 12 |
| 600-900s | 14 |
| 900-1200s | 15 |
| 1200-1800s | 17 |
| ≥ 1800s | 18 |

#### ETH 1h (`ethereum-up-or-down-*`)
| Time to End | Shares |
|------------|--------|
| < 60s | 7 |
| 60-300s | 8 |
| 300-600s | 9 |
| 600-900s | 11 |
| 900-1200s | 12 |
| 1200-1800s | 13 |
| ≥ 1800s | 14 |

**Key Pattern**: Size **increases** as market approaches expiration (more liquidity near end)

**Bankroll Caps** (if enabled):
- `max-order-bankroll-fraction`: Cap per order (default 0.02 = 2% of bankroll)
- `max-total-bankroll-fraction`: Cap total exposure (default 0.5 = 50% of bankroll)

### 6. Top-Up Mechanisms (Hedge Completion)

Two mechanisms ensure complete pairs when one leg fills:

#### A) End-of-Market Top-Up
**Trigger Conditions**:
- `seconds_to_end <= top_up_seconds_to_end` (default: 120s)
- `|imbalance| >= top_up_min_shares` (default: 80 shares)
- Spread ≤ `taker_mode_max_spread` (default: 1 cent)

**Action**: Buy lagging leg at **best ask** (taker) to complete the pair

#### B) Fast Top-Up (After Recent Fill)
**Trigger Conditions**:
- `|imbalance| >= fast_top_up_min_shares` (default: 30 shares)
- Cooldown passed since last top-up (default: 45s)
- Lead leg filled within last 3-120 seconds
- Lagging leg hasn't filled since lead fill
- Hedged edge still acceptable: `100 cents - (lead_fill_price + lagging_ask) >= min_edge`

**Action**: Buy lagging leg at **best ask** to quickly complete pair

**Why Fast Top-Up?**
- Observed behavior: 88.9% of opposite-leg fills occur within 60s
- Median pairing time: ~10 seconds
- Reduces unhedged exposure window

### 7. Taker Mode (Optional)

**Default**: Disabled (`taker-mode-enabled: false`)

**When Enabled**:
- Triggers when `complete_set_edge < taker_mode_max_edge` (default: 0.4 cents = 0.4%)
- Both legs must have spread ≤ `taker_mode_max_spread` (default: 1 cent)
- Crosses spread (buys at ask) instead of maker quoting
- Chooses leg with better hedged edge or based on inventory imbalance

---

## Performance Characteristics

### Historical Performance (Sample Period)

**Data**: 44,093 trades, 39,864 resolved
- **Total Notional**: ~32,496,700 cents (~$324,967)
- **Realized PnL**: ~689,800 cents (~$6,898, fee-excluded)
- **Win Rate**: ~50% (market-neutral, as expected)

### PnL Decomposition

**Critical Finding**: ~90% of PnL comes from **execution edge**, not direction

| Component | Value | % of Total |
|-----------|-------|------------|
| **Actual PnL** | 111,567 cents ($1,115.67) | 100% |
| **Directional Alpha** | 7,399 cents ($73.99) | 6.6% |
| **Execution Edge** | 104,168 cents ($1,041.68) | 93.4% |

**Interpretation**:
- Strategy doesn't predict direction well
- Profitability comes from **paying below mid-price** (spread capture)
- Any bot that crosses spread or has stale data will fail

### Market Breakdown

| Market | Trades | PnL | Win Rate |
|--------|--------|-----|----------|
| 15min-BTC | ~70% | ~70% | ~50% |
| 15min-ETH | ~20% | ~15% | ~50% |
| 1hour-BTC | ~8% | ~10% | ~50% |
| 1hour-ETH | ~2% | ~5% | ~50% |

### Complete-Set Behavior

**Paired Trading Evidence**:
- **98.6%** of conditions have both UP and DOWN trades
- **88.9%** of opposite-leg fills occur within 60 seconds
- Median pairing time: **~10 seconds**
- On-chain analysis: **62.7%** of trades have paired opposite-outcome fills in same transaction

**PnL Split by Routing**:
- Complete-set-like fills: **+38 cents/trade**, 52.7% win rate
- Non-paired fills: **-44 cents/trade**, 45.5% win rate

**Conclusion**: Strategy is fundamentally **complete-set arbitrage**, not directional betting.

---

## Risk Management

### Position Limits

1. **Per-Order Cap**: `max-order-bankroll-fraction * bankroll_usd`
2. **Total Exposure Cap**: `max-total-bankroll-fraction * bankroll_usd`
3. **Global Cap**: `max-order-notional-usd` (from risk config)

**Exposure Calculation**:
- Open orders (remaining notional)
- Unhedged positions: `|imbalance| * 50 cents` (assumes 50 cent mid-price)

### Circuit Breakers

- **Bankroll Threshold**: If effective bankroll < `bankroll-min-threshold`, skip market evaluation
- **Stale Data**: Cancel orders if TOB data > 2 seconds old
- **Outside Window**: Cancel orders if `seconds_to_end` outside configured window

### Order Management

- **Max Order Age**: Cancel orders older than 300 seconds
- **Replace Cooldown**: Don't replace orders more frequently than `min-replace-millis` (default: 500ms)
- **One Order Per Token**: Maintain at most one working order per token

---

## Implementation Details

### Timing & Refresh Rates

- **Strategy Tick**: Every `refresh-millis` (default: 500ms)
- **Position Refresh**: Every ~5 seconds (for bankroll/exposure calculation)
- **Order Polling**: At most every 1 second
- **Market Discovery**: Every 30 seconds

### Data Flow

1. **Market Discovery** → Active markets list
2. **WebSocket TOB** → Real-time order book (100-300ms lag)
3. **Position Snapshot** → Current inventory per market
4. **Bankroll Service** → Effective bankroll (with smoothing)
5. **Quote Calculator** → Entry prices + sizes
6. **Order Manager** → Place/cancel/replace orders
7. **Fill Handler** → Update inventory on fills

### Key Services

- **GabagoolDirectionalEngine**: Main strategy loop
- **QuoteCalculator**: Price/size calculations
- **OrderManager**: Order lifecycle management
- **PositionTracker**: Inventory tracking
- **BankrollService**: Bankroll management with smoothing

---

## Configuration Parameters

### Core Settings

```yaml
enabled: true
refresh-millis: 500
min-seconds-to-end: 0
max-seconds-to-end: 3600
improve-ticks: 0  # Quote at best bid
```

### Complete-Set Arbitrage

```yaml
complete-set-min-edge: 0.001  # Near-zero: aggressive quoting
complete-set-max-skew-ticks: 0  # Inventory skew (disabled by default)
complete-set-top-up-enabled: true
complete-set-top-up-seconds-to-end: 120
complete-set-top-up-min-shares: 80
```

### Fast Top-Up

```yaml
complete-set-fast-top-up-enabled: false  # Disabled by default
complete-set-fast-top-up-min-shares: 30
complete-set-fast-top-up-min-seconds-after-fill: 3
complete-set-fast-top-up-max-seconds-after-fill: 120
complete-set-fast-top-up-cooldown-millis: 45000
```

### Taker Mode

```yaml
taker-mode-enabled: false  # Disabled by default
taker-mode-max-edge: 0.004  # 0.4 cents
taker-mode-max-spread: 0.01  # 1 cent
```

### Bankroll Management

```yaml
bankroll-usd: 500  # 50,000 cents
bankroll-min-threshold: 50  # 5,000 cents
max-order-bankroll-fraction: 0.02  # 2% per order (1,000 cents = $10)
max-total-bankroll-fraction: 0.5   # 50% total exposure (25,000 cents = $250)
```

---

## Critical Insights & Warnings

### ⚠️ Market-Neutral, Not Directional

**Important**: The strategy is **market-neutral complete-set arbitrage**, not directional betting.

**Evidence**:
- UP/DOWN profitability flips across market regimes
- During down-trending periods, DOWN appears more profitable (sample bias)
- During up-trending periods, UP would appear more profitable
- Both legs are quoted with **equal base sizing** (adjusted only by inventory skew)

**Implementation Note**: Directional-bias logic was removed from codebase. Strategy quotes UP and DOWN equally.

### ⚠️ Execution Edge is Everything

**90% of PnL comes from execution**, not direction:
- Must get fills at or below mid-price
- Stale market data = death
- Crossing spread = guaranteed loss
- Need fast, reliable WebSocket TOB data

### ⚠️ Data Quality Limitations

**Current Limitations**:
- TOB lag: median ~62 seconds (historical data)
- Only ~47% of trades have both UP/DOWN TOB captured
- Live WebSocket reduces lag to 100-300ms

**For High-Fidelity Replication**:
- Need both outcomes' TOB at decision time
- Need order lifecycle data (cancels, unfilled quotes)
- Need data across different market regimes

### ⚠️ Sample-Period Bias

**Warning**: Initial analysis showed DOWN more profitable than UP, but this was **sample-period dependent**:
- Observation period: BTC dropped ~5%
- DOWN outcomes more likely to resolve in-the-money
- In up-trending markets, pattern would reverse

**Recommendation**: Collect data across:
1. Up-trending crypto periods
2. Down-trending crypto periods  
3. Sideways/choppy periods

Only if directional pattern persists **across all regimes** should it be considered a real signal.

---

## Strategy Strengths

1. **Market-Neutral**: Not exposed to directional risk
2. **High Win Rate**: ~50% (as expected for complete-set)
3. **Consistent Execution**: Discrete sizing schedules reduce variance
4. **Fast Hedging**: Top-up mechanisms minimize unhedged exposure
5. **Scalable**: Bankroll-aware sizing allows growth

## Strategy Weaknesses

1. **Execution-Dependent**: Requires excellent fill quality
2. **Data-Sensitive**: Stale TOB data breaks the strategy
3. **Liquidity-Dependent**: Needs active markets with tight spreads
4. **Capital-Intensive**: Complete-set requires buying both legs
5. **Competitive**: Other arbitrageurs compress edges

---

## Recommendations for Live Trading

### Starting Small (20,000 cents / $200 Bankroll)

```yaml
bankroll-usd: 200
max-order-bankroll-fraction: 0.05   # 1,000 cents ($10) per order max
max-total-bankroll-fraction: 0.50   # 10,000 cents ($100) total exposure max
refresh-millis: 750                 # Slower refresh (reduce intensity)
min-replace-millis: 10000           # Less frequent order updates
```

### Monitoring Priorities

1. **Fill Quality**: Track `(mid - fill_price) / mid` per trade
2. **TOB Lag**: Alert if > 500ms
3. **Inventory Imbalance**: Alert if `|imbalance| > threshold`
4. **Complete-Set Edge**: Monitor average edge per market
5. **Exposure**: Track total exposure vs bankroll

### Optimization Opportunities

1. **Dynamic Sizing**: Adjust based on observed fill rates
2. **Spread-Based Filtering**: Skip markets with very wide spreads
3. **Volatility Adjustments**: Reduce size in high-volatility periods
4. **Series Allocation**: Weight toward 15min-BTC (best performer)
5. **Top-Up Timing**: Fine-tune fast top-up triggers based on fill patterns

---

## Conclusion

This is a sophisticated **market-neutral complete-set arbitrage strategy** that profits from Polymarket pricing inefficiencies. The strategy's success depends critically on:

1. **Execution quality** (paying below mid-price)
2. **Fast, reliable market data** (WebSocket TOB)
3. **Proper hedging** (complete-set pairs)
4. **Discrete, time-aware sizing** (series-specific schedules)

The strategy is **not** about predicting Bitcoin direction—it's about capturing small edges from market microstructure and pricing inefficiencies. Success requires excellent execution infrastructure and disciplined risk management.

---

*Analysis based on reverse-engineering of 44,093 trades from target user's Polymarket activity. Strategy implementation in `strategy-service/src/main/java/com/polybot/hft/polymarket/strategy/GabagoolDirectionalEngine.java`.*

