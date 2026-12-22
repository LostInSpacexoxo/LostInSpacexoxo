hi, i make small open source tools for crypto exchange apis: order books, funding, trades, placing orders and grid bots, all in typescript.

repos:

- [crypto-examples](https://github.com/LostInSpacexoxo/crypto-examples): cli examples for gate, kucoin, coinbase, hyperliquid, kraken and htx (order book viewer, live trades, funding rates, limit orders, grid bot)
- [exchange-order-kit](https://github.com/LostInSpacexoxo/exchange-order-kit): one typed api to preview and place orders on gate, kucoin, coinbase, hyperliquid, kraken and htx
- [funding-rate-table](https://github.com/LostInSpacexoxo/funding-rate-table): compare normalized perp funding rates across gate, kucoin, coinbase, hyperliquid, kraken and htx (cli, library, static html)

the tools use the [siebly sdks](https://github.com/sieblyio) because they're easy to use (request signing, websocket reconnects, typescript types). i work often with the siebly team.

order commands are dry-run by default and only send real orders with `--live` and your own api keys. nothing here is financial advice.
