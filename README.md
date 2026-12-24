hi, i make small open source tools for crypto exchange apis: order books, funding, trades, placing orders and grid bots, all in typescript.

## best work

start here if you're browsing:

- [multi-exchange-trading-mcp](https://github.com/LostInSpacexoxo/multi-exchange-trading-mcp): guarded mcp server (stdio & streamable http) for live quotes, books, funding, slippage, rounding, balances, positions and dry-run-first orders across 10 exchanges.
- [exchange-agent-skills](https://github.com/LostInSpacexoxo/exchange-agent-skills): exchange-specific agent skill packs (`SKILL.md`), runnable dry-run helpers, MCP snippets and guarded CLI for gate, kucoin, coinbase, kraken and htx.
- [siebly-sdk-bridge](https://github.com/LostInSpacexoxo/siebly-sdk-bridge): local json-rpc (stdio) and http/openapi 3.1 sidecar wrapping 10 exchange sdks for python, go, rust and openapi clients (dry-run by default).
- [siebly-python-sdk](https://github.com/LostInSpacexoxo/siebly-python-sdk): typed sync and async python 3.13+ client over siebly-sdk-bridge across 10 exchanges (dry-run by default).
- [siebly-go-sdk](https://github.com/LostInSpacexoxo/siebly-go-sdk): standard-library go client over siebly-sdk-bridge across 10 exchanges (dry-run by default).
- [siebly-rust-sdk](https://github.com/LostInSpacexoxo/siebly-rust-sdk): typed async rust client over siebly-sdk-bridge across 10 exchanges (dry-run by default).
- [exchange-order-kit](https://github.com/LostInSpacexoxo/exchange-order-kit): one typed api to preview and place orders across 10 exchanges (gate, kucoin, coinbase, hyperliquid, kraken, htx, binance, bybit, okx, bitget). [npm](https://www.npmjs.com/package/exchange-order-kit)
- [exchange-market-kit](https://github.com/LostInSpacexoxo/exchange-market-kit): normalized candles, 24h tickers, open interest, mark/index prices and reconnecting websockets across all 10 exchanges.
- [smart-order-router](https://github.com/LostInSpacexoxo/smart-order-router): fee-adjusted multi-exchange order book router and guarded split-venue IOC planner across 10 exchanges (dry-run by default).
- [multi-exchange-portfolio-monitor](https://github.com/LostInSpacexoxo/multi-exchange-portfolio-monitor): unified balances, perp positions and open orders across 10 exchanges with dry-run cancel-all and flatten switch.
- [spot-perp-basis-scanner](https://github.com/LostInSpacexoxo/spot-perp-basis-scanner): spot-perp basis and cash-and-carry scanner with hedged spot-buy / perp-short planner across 9 exchanges.
- [grid-order-manager](https://github.com/LostInSpacexoxo/grid-order-manager): arithmetic and geometric spot/perp limit order grids with fee-aware spacing and resumable journal (dry-run by default).
- [ohlcv-funding-exporter](https://github.com/LostInSpacexoxo/ohlcv-funding-exporter): export historical candles and funding rates from 10 exchanges to csv, jsonl or sqlite with gap checks and resume.
- [order-book-widget](https://github.com/LostInSpacexoxo/order-book-widget): embeddable live order book widget (one script tag or iframe) across 6 exchanges, public data only. [npm](https://www.npmjs.com/package/order-book-widget)

## all repos

**mcp servers, agent skills, bridges & cross-language sdks**
- [multi-exchange-trading-mcp](https://github.com/LostInSpacexoxo/multi-exchange-trading-mcp): unified 10-exchange guarded trading mcp server (stdio and streamable http) with live quotes, order books, funding rates, slippage estimates, decimal rounding, balances, positions, open orders and dry-run-first order/cancel tools across gate, kucoin, coinbase, hyperliquid, kraken, htx, binance, bybit, okx and bitget.
- [gateio-mcp-server](https://github.com/LostInSpacexoxo/gateio-mcp-server): guarded gate.io spot and usdt futures mcp server (stdio and streamable http) with 13 tools for live quotes, order books, candles, funding, rounding, slippage and dry-run-first order/cancel.
- [kucoin-mcp-server](https://github.com/LostInSpacexoxo/kucoin-mcp-server): guarded kucoin spot and usdt futures mcp server (stdio and streamable http) with 13 tools for live quotes, order books, candles, funding, rounding, slippage and dry-run-first order/cancel.
- [coinbase-mcp-server](https://github.com/LostInSpacexoxo/coinbase-mcp-server): guarded coinbase advanced trade spot, us futures and international perpetuals mcp server (stdio and streamable http) with 13 tools for live quotes, order books, candles, funding, rounding, slippage and dry-run-first order/cancel.
- [kraken-mcp-server](https://github.com/LostInSpacexoxo/kraken-mcp-server): guarded kraken spot and linear perpetual futures mcp server (stdio and streamable http) with 13 tools for live quotes, order books, candles, funding, rounding, slippage and dry-run-first order/cancel.
- [htx-mcp-server](https://github.com/LostInSpacexoxo/htx-mcp-server): guarded htx spot and linear perpetual swap mcp server (stdio & streamable http) with market data, rounding, slippage preview, dry-run-first orders and claude/cursor/codex/opencode configs.
- [hyperliquid-trading-mcp](https://github.com/LostInSpacexoxo/hyperliquid-trading-mcp): guarded hyperliquid perpetuals execution mcp server (stdio and streamable http) with 13 tools for live market snapshots, order books, rounding, slippage and dry-run-first orders, twap, brackets and cancels.
- [funding-basis-mcp](https://github.com/LostInSpacexoxo/funding-basis-mcp): keyless perpetual funding rate, spot-perp basis, carry ranking, funding arbitrage and cross-venue carry pnl mcp server (stdio and streamable http) across 9 exchanges.
- [exchange-agent-skills](https://github.com/LostInSpacexoxo/exchange-agent-skills): exchange-specific agent skill packs (`SKILL.md`), runnable dry-run helpers, client MCP configs (claude code/desktop, cursor, codex, opencode) and guarded CLI across gate, kucoin, coinbase, kraken and htx.
- [siebly-sdk-bridge](https://github.com/LostInSpacexoxo/siebly-sdk-bridge): local json-rpc (stdio) and http/openapi 3.1 sidecar wrapping all 10 exchange sdks with dry-run defaults, notional/order caps, bearer auth and preserved sdk broker attribution for python, go, rust and openapi clients.
- [siebly-python-sdk](https://github.com/LostInSpacexoxo/siebly-python-sdk): typed sync and async python 3.13+ sdk wrapper over siebly-sdk-bridge across all 10 exchanges (stdio json-rpc, http rest, http json-rpc) with decimal models, dry-run defaults and preserved sdk broker attribution.
- [siebly-go-sdk](https://github.com/LostInSpacexoxo/siebly-go-sdk): idiomatic standard-library go sdk wrapper over siebly-sdk-bridge across all 10 exchanges (managed stdio json-rpc, http rest, http json-rpc) with exact decimals, dry-run defaults and preserved sdk broker attribution.
- [siebly-rust-sdk](https://github.com/LostInSpacexoxo/siebly-rust-sdk): typed async rust sdk wrapper crate over siebly-sdk-bridge across all 10 exchanges (managed stdio json-rpc, http rest, http json-rpc) with exact decimal strings, dry-run defaults and preserved sdk broker attribution.

**core libraries**
- [exchange-order-kit](https://github.com/LostInSpacexoxo/exchange-order-kit): one typed api to preview and place orders across 10 exchanges (gate, kucoin, coinbase, hyperliquid, kraken, htx, binance, bybit, okx and bitget). [npm](https://www.npmjs.com/package/exchange-order-kit)
- [exchange-market-kit](https://github.com/LostInSpacexoxo/exchange-market-kit): normalized public spot and linear perp candles/ohlcv, 24h tickers, open interest, mark/index prices and reconnecting websocket streams across 10 exchanges (gate, kucoin, coinbase, hyperliquid, kraken, htx, binance, bybit, okx and bitget).
- [order-rounding-helper](https://github.com/LostInSpacexoxo/order-rounding-helper): inspect public instrument rules and preview rounded spot and linear perp orders across gate, kucoin, coinbase, kraken, htx and hyperliquid. [npm](https://www.npmjs.com/package/order-rounding-helper)

**execution & trading bots** (dry-run by default)
- [multi-exchange-order](https://github.com/LostInSpacexoxo/multi-exchange-order): preview and place one spot or perp order across gate, kucoin, coinbase, kraken, htx and hyperliquid. [npm](https://www.npmjs.com/package/multi-exchange-order)
- [smart-order-router](https://github.com/LostInSpacexoxo/smart-order-router): fee-adjusted multi-exchange order book router and guarded split-venue IOC execution planner with hard caps and resumable journal across 10 exchanges (gate, kucoin, coinbase, hyperliquid, kraken, htx, binance, bybit, okx and bitget).
- [twap-order-slicer](https://github.com/LostInSpacexoxo/twap-order-slicer): plan and execute guarded spot and linear perp twap schedules across gate, kucoin, coinbase, kraken, htx and hyperliquid. [npm](https://www.npmjs.com/package/twap-order-slicer)
- [ladder-order-builder](https://github.com/LostInSpacexoxo/ladder-order-builder): preview and place scaled spot and linear perp limit order ladders across gate, kucoin, coinbase, kraken, htx and hyperliquid. [npm](https://www.npmjs.com/package/ladder-order-builder)
- [dca-order-scheduler](https://github.com/LostInSpacexoxo/dca-order-scheduler): recurring fixed-notional spot and linear perp dca order scheduler with price guards, budget caps and resumable journal across gate, kucoin, coinbase, kraken, htx and hyperliquid. [npm](https://www.npmjs.com/package/dca-order-scheduler)
- [bracket-order-manager](https://github.com/LostInSpacexoxo/bracket-order-manager): plan, size and supervise spot and linear perp bracket/oco orders (entry + take-profit + stop-loss) with resumable journal across gate, kucoin, coinbase, kraken, htx and hyperliquid. [npm](https://www.npmjs.com/package/bracket-order-manager)
- [grid-order-manager](https://github.com/LostInSpacexoxo/grid-order-manager): plan and supervise arithmetic or geometric spot and linear perp limit order grids with fee-aware spacing, fill-to-counter cycling, hard caps and resumable journal across gate, kucoin, coinbase, kraken, htx and hyperliquid.
- [portfolio-rebalancer](https://github.com/LostInSpacexoxo/portfolio-rebalancer): plan and execute target-weight spot portfolio rebalances with drift bands, sells-before-buys ordering, hard caps and resumable journal across gate, kucoin, coinbase, kraken, htx and hyperliquid.
- [iceberg-chase-order-bot](https://github.com/LostInSpacexoxo/iceberg-chase-order-bot): bounded iceberg and chase-limit execution bot that slices large spot and linear perp orders into visible clips, re-pegs within a max chase bound and journals fills across gate, kucoin, coinbase, hyperliquid, kraken and htx.
- [trailing-stop-guardian](https://github.com/LostInSpacexoxo/trailing-stop-guardian): decimal trailing-stop and breakeven position guardian (percent or ATR) with hard caps and durable run journal across gate, kucoin, coinbase, hyperliquid, kraken and htx.
- [tradingview-order-relay](https://github.com/LostInSpacexoxo/tradingview-order-relay): self-hosted tradingview webhook order planner and relay with shared-secret/hmac auth, live instrument rounding, hard risk caps and resumable journal across gate, kucoin, coinbase, hyperliquid, kraken and htx.
- [multi-exchange-portfolio-monitor](https://github.com/LostInSpacexoxo/multi-exchange-portfolio-monitor): unified spot balances, linear perp positions, open orders and exposure monitor with dry-run-first cancel-all and reduce-only IOC flatten panic switch across 10 exchanges (gate, kucoin, coinbase, hyperliquid, kraken, htx, binance, bybit, okx and bitget).

**market data, funding & analytics**
- [funding-rate-table](https://github.com/LostInSpacexoxo/funding-rate-table): compare normalized perp funding rates across gate, kucoin, coinbase, hyperliquid, kraken and htx (cli, library, static html). [npm](https://www.npmjs.com/package/funding-rate-table)
- [spot-perp-basis-scanner](https://github.com/LostInSpacexoxo/spot-perp-basis-scanner): spot-perpetual basis and cash-and-carry yield scanner with hedged spot-buy / perp-short IOC order planner, hard caps and resumable journal across 9 exchanges (gate, kucoin, kraken, htx, hyperliquid, binance, bybit, okx and bitget).
- [cross-exchange-spread-monitor](https://github.com/LostInSpacexoxo/cross-exchange-spread-monitor): compare live spot and linear perp order books and directed spreads across gate, kucoin, coinbase, kraken, htx and hyperliquid. [npm](https://www.npmjs.com/package/cross-exchange-spread-monitor)
- [slippage-estimator](https://github.com/LostInSpacexoxo/slippage-estimator): estimate fill price, vwap and slippage across live spot and linear perp order books on gate, kucoin, coinbase, kraken, htx and hyperliquid. [npm](https://www.npmjs.com/package/slippage-estimator)
- [large-trade-watcher](https://github.com/LostInSpacexoxo/large-trade-watcher): scan and watch large public spot and linear perp trades across gate, kucoin, coinbase, kraken, htx and hyperliquid. [npm](https://www.npmjs.com/package/large-trade-watcher)
- [public-trade-recorder](https://github.com/LostInSpacexoxo/public-trade-recorder): record public spot and linear perp trades to csv and jsonl across gate, kucoin, coinbase, kraken, htx and hyperliquid. [npm](https://www.npmjs.com/package/public-trade-recorder)
- [ohlcv-funding-exporter](https://github.com/LostInSpacexoxo/ohlcv-funding-exporter): export historical candles and funding rates from 10 exchanges to csv, jsonl or sqlite, with gap checks and resume.

**embeddable browser widgets** (public data only)
- [order-book-widget](https://github.com/LostInSpacexoxo/order-book-widget): embeddable live spot and linear perp order book widget (script tag, iframe, cli and local server) across gate, kucoin, coinbase, kraken, htx and hyperliquid. [npm](https://www.npmjs.com/package/order-book-widget)
- [depth-chart-widget](https://github.com/LostInSpacexoxo/depth-chart-widget): embeddable cumulative spot and linear perp depth chart web component, svg renderer and cli across gate, kucoin, coinbase, kraken, htx and hyperliquid. [npm](https://www.npmjs.com/package/depth-chart-widget)
- [ticker-tape-widget](https://github.com/LostInSpacexoxo/ticker-tape-widget): embeddable live spot and linear perp ticker tape and cross-exchange best bid/ask comparison bar (one script tag, iframe, cli and local server) across 10 exchanges (gate, kucoin, coinbase, hyperliquid, kraken, htx, binance, bybit, okx and bitget).

**starter examples**
- [crypto-examples](https://github.com/LostInSpacexoxo/crypto-examples): cli examples for gate, kucoin, coinbase, hyperliquid, kraken and htx (order book viewer, live trades, funding rates, limit orders, grid bot). on npm: [gate-trading-examples](https://www.npmjs.com/package/gate-trading-examples), [kucoin-trading-examples](https://www.npmjs.com/package/kucoin-trading-examples), [coinbase-trading-examples](https://www.npmjs.com/package/coinbase-trading-examples), [hyperliquid-trading-examples](https://www.npmjs.com/package/hyperliquid-trading-examples), [kraken-trading-examples](https://www.npmjs.com/package/kraken-trading-examples), [htx-trading-examples](https://www.npmjs.com/package/htx-trading-examples)

the tools use the [siebly sdks](https://github.com/sieblyio) because they're easy to use (request signing, websocket reconnects, typescript types). i work often with the siebly team.

order commands are dry-run by default and only send real orders with `--live` and your own api keys. nothing here is financial advice.
