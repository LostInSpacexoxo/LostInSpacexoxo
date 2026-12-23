hi, i make small open source tools for crypto exchange apis: order books, funding, trades, placing orders and grid bots, all in typescript.

repos:

- [crypto-examples](https://github.com/LostInSpacexoxo/crypto-examples): cli examples for gate, kucoin, coinbase, hyperliquid, kraken and htx (order book viewer, live trades, funding rates, limit orders, grid bot). on npm: [gate-trading-examples](https://www.npmjs.com/package/gate-trading-examples), [kucoin-trading-examples](https://www.npmjs.com/package/kucoin-trading-examples), [coinbase-trading-examples](https://www.npmjs.com/package/coinbase-trading-examples), [hyperliquid-trading-examples](https://www.npmjs.com/package/hyperliquid-trading-examples), [kraken-trading-examples](https://www.npmjs.com/package/kraken-trading-examples), [htx-trading-examples](https://www.npmjs.com/package/htx-trading-examples)
- [exchange-order-kit](https://github.com/LostInSpacexoxo/exchange-order-kit): one typed api to preview and place orders on gate, kucoin, coinbase, hyperliquid, kraken and htx. [npm](https://www.npmjs.com/package/exchange-order-kit)
- [funding-rate-table](https://github.com/LostInSpacexoxo/funding-rate-table): compare normalized perp funding rates across gate, kucoin, coinbase, hyperliquid, kraken and htx (cli, library, static html). [npm](https://www.npmjs.com/package/funding-rate-table)
- [multi-exchange-order](https://github.com/LostInSpacexoxo/multi-exchange-order): preview and place one spot or perp order across gate, kucoin, coinbase, kraken, htx and hyperliquid (dry-run by default). [npm](https://www.npmjs.com/package/multi-exchange-order)
- [twap-order-slicer](https://github.com/LostInSpacexoxo/twap-order-slicer): plan and execute guarded spot and linear perp twap schedules across gate, kucoin, coinbase, kraken, htx and hyperliquid (dry-run by default). [npm](https://www.npmjs.com/package/twap-order-slicer)
- [ladder-order-builder](https://github.com/LostInSpacexoxo/ladder-order-builder): preview and place scaled spot and linear perp limit order ladders across gate, kucoin, coinbase, kraken, htx and hyperliquid (dry-run by default).
- [slippage-estimator](https://github.com/LostInSpacexoxo/slippage-estimator): estimate fill price, vwap and slippage across live spot and linear perp order books on gate, kucoin, coinbase, kraken, htx and hyperliquid.
- [order-rounding-helper](https://github.com/LostInSpacexoxo/order-rounding-helper): inspect public instrument rules and preview rounded spot and linear perp orders across gate, kucoin, coinbase, kraken, htx and hyperliquid.
- [cross-exchange-spread-monitor](https://github.com/LostInSpacexoxo/cross-exchange-spread-monitor): compare live spot and linear perp order books and directed spreads across gate, kucoin, coinbase, kraken, htx and hyperliquid.
- [large-trade-watcher](https://github.com/LostInSpacexoxo/large-trade-watcher): scan and watch large public spot and linear perp trades across gate, kucoin, coinbase, kraken, htx and hyperliquid.
- [public-trade-recorder](https://github.com/LostInSpacexoxo/public-trade-recorder): record public spot and linear perp trades to csv and jsonl across gate, kucoin, coinbase, kraken, htx and hyperliquid.
- [order-book-widget](https://github.com/LostInSpacexoxo/order-book-widget): embeddable live spot and linear perp order book widget (script tag, iframe, cli and local server) across gate, kucoin, coinbase, kraken, htx and hyperliquid.
- [depth-chart-widget](https://github.com/LostInSpacexoxo/depth-chart-widget): embeddable cumulative spot and linear perp depth chart web component, svg renderer and cli across gate, kucoin, coinbase, kraken, htx and hyperliquid.
- [dca-order-scheduler](https://github.com/LostInSpacexoxo/dca-order-scheduler): recurring fixed-notional spot and linear perp dca order scheduler with price guards, budget caps and resumable journal across gate, kucoin, coinbase, kraken, htx and hyperliquid (dry-run by default).
- [bracket-order-manager](https://github.com/LostInSpacexoxo/bracket-order-manager): plan, size and supervise spot and linear perp bracket/oco orders (entry + take-profit + stop-loss) with resumable journal across gate, kucoin, coinbase, kraken, htx and hyperliquid (dry-run by default).

the tools use the [siebly sdks](https://github.com/sieblyio) because they're easy to use (request signing, websocket reconnects, typescript types). i work often with the siebly team.

order commands are dry-run by default and only send real orders with `--live` and your own api keys. nothing here is financial advice.
