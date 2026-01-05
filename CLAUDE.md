# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

PolyHFT is a high-frequency trading bot for Polymarket prediction markets. It implements 10 trading strategies (1 beta) including hedging, arbitrage, market making, liquidity provision, and spread scalping. The bot is written in Python and uses a modular, strategy-based architecture.

**Key Characteristics:**
- Paper trading mode by default (safe testing without real money)
- Multi-strategy execution with independent risk controls
- Real-time WebSocket support for market data
- Cross-exchange hedging with Hyperliquid perpetuals
- Comprehensive risk management and position tracking

## Development Commands

### Running the Bot

```bash
# Paper trading (recommended for testing, no API keys needed)
python main.py --paper

# Paper trading with debug logging
python main.py --paper --log-level DEBUG

# Live trading (requires API credentials in .env)
python main.py

# Custom config file
python main.py --config path/to/config.yaml

# Watch trades in real-time
tail -f logs/trades.log
```

### Testing

```bash
# Run all tests
pytest tests/ -v

# Run specific test file
pytest tests/test_micro_spreads.py -v
pytest tests/test_risk_manager.py -v

# Run with coverage
pytest tests/ --cov=src --cov-report=html

# Run integration tests
python test_bot_integration.py
```

### Utility Scripts

```bash
# Scan for spread opportunities
python scan_spread_opportunities.py

# Check market data validity
python check_market_data.py

# Test Telegram notifications
python test_telegram.py

# Quick test all strategies
./quick_test.sh

# Run bot and watch trades
./run_and_watch.sh
```

## Architecture

### Core Design Patterns

**TradingBot (Orchestrator)** → Main entry point that coordinates all components
- Located in `src/bot.py`
- Initializes all strategies, risk manager, order coordinator, and state manager
- Runs main trading loop with configurable polling interval
- Handles graceful shutdown and state persistence

**Strategy Pattern** → All strategies inherit from `BaseStrategy`
- Base class: `src/strategies/base_strategy.py`
- Two key methods: `scan_opportunities()` and `execute_trade()`
- Each strategy is independent with its own configuration
- Strategies share a `MarketCache` singleton to reduce API calls by 90%

**Risk Management** → Centralized, multi-layered risk controls
- `RiskManager` (src/risk/risk_manager.py): Validates all trades against limits
- `PositionTracker` (src/risk/position_tracker.py): Tracks open positions and P&L
- Enforces: position size, per-market exposure, per-strategy exposure, total exposure, stop-loss, max drawdown

**Order Coordination** → Prevents duplicate/conflicting orders
- `OrderCoordinator` (src/core/order_coordinator.py): Manages order lifecycle
- Detects duplicate orders (same market, outcome, side, price, size)
- Tracks order status: PENDING, PARTIALLY_FILLED, FILLED, CANCELLED, FAILED

**State Persistence** → Automatic save/restore for seamless restarts
- `StateManager` (src/core/state_manager.py): Saves positions, orders, profitability
- Atomic writes (temp file → rename) to prevent corruption
- Restores state on bot restart

**Market Cache** → Shared cache with parallel fetching
- `MarketCache` (src/utils/market_cache.py): 5-second TTL cache
- Parallel price fetching (up to 10 concurrent requests)
- Reduces API calls by 90%, critical for HFT strategies

### Exchange Adapters

The bot uses an adapter pattern for exchange integrations:
- `BaseExchange` (src/exchanges/base_exchange.py): Abstract interface
- `PolymarketAdapter` (src/exchanges/polymarket/adapter.py): REST + WebSocket support
- `PolymarketClient` (src/api/polymarket_client.py): Legacy REST-only client (still supported)
- `PerpdexClient` (src/api/perpdex_client.py): Hyperliquid integration for hedging

**WebSocket Support:**
- Enabled via `websocket.enabled: true` in config
- Real-time orderbook updates (faster than REST polling)
- Automatic fallback to REST on connection failure
- Critical for market making and HFT strategies

### Configuration System

Configuration is loaded from YAML with environment variable overrides:
- `ConfigLoader` (src/utils/config_loader.py): YAML parser with env var support
- Main config: `config/config.yaml` (use `config.yaml.example` as template)
- Environment variables: `.env` file (use `.env.example` as template)
- Bands config for market making: `config/bands.json`

**Important:** `config/config.yaml` and `.env` are gitignored. Never commit credentials.

### Logging System

Multi-logger setup with three separate log files:
- `logs/bot.log`: Complete activity log (everything)
- `logs/trades.log`: Trade executions only (clean, terminal output)
- `logs/errors.log`: Errors and warnings only

Setup via `setup_multi_logger()` in `src/utils/logger.py`

## Strategy Architecture

All 10 strategies follow the same pattern:

1. **Inherit from BaseStrategy** with required methods:
   - `scan_opportunities()`: Returns list of opportunity dicts
   - `execute_trade(opportunity)`: Executes trade, returns result dict

2. **Use MarketCache** for fetching markets (passed in constructor):
   ```python
   markets = self.market_cache.get_markets(active=True, limit=500)
   ```

3. **Check Risk Before Trading**:
   ```python
   allowed, reason = self.risk_manager.check_trade_allowed(
       strategy=self.name,
       market_id=market_id,
       size=size,
       price=price,
       side=side
   )
   ```

4. **Register Positions** after successful trade:
   ```python
   self.risk_manager.register_position(position_id, strategy, market_id, ...)
   ```

### Strategy List

1. **Hedging** (hedging.py): Cross-exchange BTC hedging with Hyperliquid
2. **Micro-Spreads** (micro_spreads.py): High-frequency spread capture in low-priced markets
3. **Liquidity** (liquidity.py): Market making with liquidity rewards + price chasing
4. **Single Arbitrage** (single_arbitrage.py): YES+NO < $1.00 risk-free arbitrage
5. **Low Volume Spread** (low_volume_spread.py): Split orders in newly launched markets
6. **Spread Scalping** (spread_scalping.py): Liquid market spread capture with rotating scan
7. **Tail-End** (tail_end_strategy.py): High-probability outcomes >93¢ near expiry
8. **Combinatorial** (combinatorial_arbitrage.py): Correlated market divergence detection
9. **Market Making** (market_making.py) [BETA]: Band-based continuous order management
10. **Legged Arbitrage** (legged_arbitrage.py): Directional scalping (buy cheap leg, wait, hedge)

**Beta Warning:** Market Making strategy is under evaluation. Use with caution.

## Key Implementation Details

### Paper Trading Mode

When `paper_trading: true`:
- No real orders are placed
- All trades are simulated
- Uses real market data for scanning
- Perfect for testing strategies without risk

### Rate Limiting

Built-in rate limiter (`src/api/rate_limiter.py`):
- Default: 100 calls per 60 seconds
- Exponential backoff on rate limit
- Automatic retry with `@backoff` decorator

### Telegram Notifications

Optional Telegram integration (`src/utils/telegram_notifier.py`):
- Auto-detects chat ID on first message
- Sends trade alerts, errors, bot status
- Configure via `telegram.bot_token` in config

### Market Data Validation

Comprehensive validation (`src/utils/market_data_validator.py`):
- Validates market structure, prices, liquidity
- Ensures data integrity before trading
- Can enable verbose logging with `verbose_validation: true`

### Profitability Tracking

Tracks all trades and calculates P&L (`src/utils/profitability_tracker.py`):
- Per-strategy profitability
- Win rate, total P&L, trade count
- Saved to state file for persistence

## Common Development Patterns

### Adding a New Strategy

1. Create new file in `src/strategies/your_strategy.py`
2. Inherit from `BaseStrategy`
3. Implement `scan_opportunities()` and `execute_trade()`
4. Add config section to `config/config.yaml.example`
5. Import and register in `src/bot.py`
6. Create test file in `tests/test_your_strategy.py`

### Testing a Strategy

1. Write unit tests with mock clients
2. Use `pytest` fixtures for common setup
3. Test both successful and failure cases
4. Run in paper mode: `python main.py --paper`
5. Monitor `logs/trades.log` for execution

### Modifying Risk Parameters

All risk parameters are in `config/config.yaml` under `risk:` section:
- `initial_capital`: Starting capital
- `max_position_size`: Max size per trade
- `max_total_exposure`: Total capital at risk
- `max_per_market_exposure`: Max per market
- `max_per_strategy_exposure`: Max per strategy
- `stop_loss_pct`: Stop loss percentage
- `max_drawdown_pct`: Max drawdown before halt
- `max_open_positions`: Max concurrent positions

### API Credentials

**Polymarket:**
- Set `POLYMARKET_API_KEY` and `POLYMARKET_PRIVATE_KEY` in `.env`
- Get credentials from https://polymarket.com

**Hyperliquid (for hedging):**
- Set `HYPERLIQUID_WALLET_ADDRESS` and `HYPERLIQUID_PRIVATE_KEY` in `.env`
- Only needed if hedging strategy is enabled

## Critical Code Locations

- **Main entry point**: `main.py`
- **Bot orchestrator**: `src/bot.py`
- **Strategy base class**: `src/strategies/base_strategy.py`
- **Risk manager**: `src/risk/risk_manager.py`
- **Order coordinator**: `src/core/order_coordinator.py`
- **Market cache**: `src/utils/market_cache.py`
- **Config loader**: `src/utils/config_loader.py`
- **State manager**: `src/core/state_manager.py`

## Important Notes

- Always start with paper trading (`--paper` flag)
- The bot runs in a continuous loop with `polling_interval` seconds between iterations
- State is saved after each trading iteration
- WebSocket is optional but recommended for HFT strategies
- Market Making strategy is BETA - monitor closely
- All timestamps use UTC
- Position IDs format: `{strategy}_{counter}_{timestamp_ms}`
