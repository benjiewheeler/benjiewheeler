#### Hello there

[![Twitter follow](https://img.shields.io/twitter/follow/benjie_wh?style=social)](https://twitter.com/benjie_wh)
[![GitHub follow](https://img.shields.io/github/followers/benjiewheeler?style=social)](https://github.com/benjiewheeler)

- I'm Benjie, a mechanical engineer 🔧 and self-taught developer 👨‍💻 from 🇩🇿
- I've been developing cool stuff for over a decade
- I love blockchain tech and the crypto space; I've built trading infrastructure in Go: on-chain indexers, real-time backends and trading bots on Solana and EVM chains

### What I do
- **On-chain indexing**: streaming and backfilling chains (Yellowstone gRPC, websockets, RPC), decoding transactions and logs into trades, prices and positions, stored in databases
- **Trade execution**: building, signing and landing transactions fast, for snipers, copy-trading, limit orders and TP/SL
- **Real-time backends**: REST, WebSocket and gRPC APIs for trading terminals and Telegram bots: live feeds, alerts, wallet trackers, order books and PnL

### What I work with
- **Languages**: Go (main), Rust, TypeScript / JavaScript, SQL
- **Chains**: Solana, EVM (BNB Chain, Polygon, Avalanche & others)
- **Data & infra**: SQL, NoSQL and analytics databases, caching, gRPC, Docker

### Some of my past endeavors
#### Professional Experience
- **pump.vision**: [Lead developer; website & backend] - Trading data aggregator for [@pumpdotfun](https://x.com/pumpdotfun)
- **Nova**: [Backend developer, Jul - Nov 2025] - Trading terminal on Solana & BNB Chain
  <details>
  <summary>What I did</summary>
  <ul>
  <li><b>Limit orders</b>: designed and built the limit order system: a matching engine on the live trade stream, pre-signed transactions on durable nonces and Turnkey signing</li>
  <li><b>Trading backend</b>: built trending and new-pairs feeds, a live event feed, KOL and wallet trackers, price alerts and holder analytics (first buyers, fresh wallets, hold time)</li>
  <li><b>DEX parsers</b>: covered the pump.fun, Raydium and Meteora parsers with tests on real mainnet transactions</li>
  <li><b>Performance</b>: tuned compute units per DEX, kept every active wallet's SOL balance in memory, and replaced polling with websockets</li>
  <li><b>BNB Chain</b>: built the backend from scratch: gRPC API, four.meme / Flap / PancakeSwap / Uniswap parsers, TimescaleDB indexer, sniper, limit orders and rewards</li>
  </ul>
  </details>
- **Kreo**: [Backend developer, Dec 2025 - Feb 2026] - Trading terminal and Telegram bots for prediction markets (Polymarket & Kalshi)
  <details>
  <summary>What I did</summary>
  <ul>
  <li><b>Polymarket indexer</b>: built a ClickHouse indexer for exchange fills and share transfers on Polygon, with live and backfill modes and holder, trader and position queries</li>
  <li><b>Kalshi indexers</b>: built trade indexers on-chain on Solana (DFlow, Jupiter) and off the Kalshi API</li>
  <li><b>Platform merge</b>: merged the Polymarket and Kalshi backends into one service sharing the router, websocket and Telegram bot logic</li>
  <li><b>Trading</b>: added Polymarket CLOB limit orders and reward payouts on Polygon</li>
  <li><b>Real-time data</b>: built live Kalshi order books, Pyth price feeds, whale, smart-money and price alerts, and X account monitoring</li>
  <li><b>Microservices</b>: built a PnL card renderer and an image proxy</li>
  </ul>
  </details>
- **Dawn**: [Backend developer, Nov - Dec 2026] - Multi-chain Telegram trading bot
  <details>
  <summary>What I did</summary>
  <ul>
  <li><b>TON support</b>: added the chain end to end: Privy W5 wallets, deposits and withdrawals, Relay bridging to and from Solana, Omniston and DeDust swaps, launchpad bonding curves, TP/SL, limits, DCA and copy-trading</li>
  <li><b>Copy-trading</b>: improved speed and scalability by scanning each block's swaps once instead of polling every followed wallet</li>
  <li><b>Avalanche</b>: added Arena launchpad and Liquidity Book support</li>
  <li><b>Sniper & EVM</b>: added multi-wallet sniping with per-wallet amounts and staggered buys, and fixed nonce gaps and stalled keys in the EVM gas key pool</li>
  <li><b>PnL & UI</b>: sped up PnL video rendering, and reworked the Telegram wallet, rewards, referral and stats menus</li>
  </ul>
  </details>

#### Freelance
- **PnL Discord Bots**: [Creator] - Custom discord bots for displaying profit-and-loss data for various trading teams (Kawaii Labs, OrbitFlare & others)
- **Trading Bots**: [Creator] - Various custom trading bots for Solana, Raydium and pump.fun & pending sniper detectors

#### Open source
- **[memobench](https://github.com/benjiewheeler/memobench)**: [Creator] - Tool for benchmarking Solana RPC nodes
- **[solvanity_gpu](https://github.com/benjiewheeler/solvanity_gpu)**: [Creator] - GPU-accelerated (OpenCL) Solana vanity address generator
- **[solvanity_rs](https://github.com/benjiewheeler/rust_journey/tree/master/solvanity_rs)**: [Creator] - Rust-based Solana vanity address generator with regex support
- **Older blockchain projects**: [Creator] - Tools and smart contracts on WAX & Banano
  <details>
  <summary>Projects</summary>
  <ul>
  <li><b><a href="https://github.com/benjiewheeler/banano-visualization">banano-visualization</a></b>: Tool for visualizing <a href="https://banano.cc/">banano</a> transactions with D3.js</li>
  <li><b><a href="https://github.com/benjiewheeler/farmers-bot">farmers-bot</a></b>: Bot for automating claiming/farming actions for Farmers World game on WAX blockchain</li>
  <li><b><a href="https://github.com/benjiewheeler/ezstake">ezstake</a></b>: Smart contract for customizable NFT staking using Atomicassets standard on WAX blockchain</li>
  <li><b><a href="https://github.com/benjiewheeler/timely-reward">timely-reward</a></b>: Configurable Time-locked rewards smart contract for WAX Blockchain</li>
  <li><b><a href="https://github.com/benjiewheeler/stakeclaim">stakeclaim</a></b>: Utility to automate voting & claiming rewards daily on the WAX blockchain</li>
  <li><b><a href="https://github.com/benjiewheeler/gift.star">gift.star</a></b>: Smart contract for creating secure claim links for fungible tokens on WAX</li>
  </ul>
  </details>

### Contact me
I'm always looking for the next opportunity to make something cool, I'll be happy to chat!

[![Protonmail Badge](https://img.shields.io/static/v1?message=Email&label=ProtonMail&style=flat&logo=protonmail&color=6d4aff&logoColor=white)](mailto:benjiewheeler@protonmail.com)
[![Discord Badge](https://img.shields.io/static/v1?message=Discord&label=benjie_wh&style=flat&logo=discord&color=5865f2&logoColor=5865f2)](https://discordapp.com/users/789556474002014219)
[![Telegram Badge](https://img.shields.io/static/v1?message=Telegram&label=benjie_wh&style=flat&logo=telegram&color=229ED9)](https://t.me/benjie_wh)
[![X Badge](https://img.shields.io/static/v1?message=Twitter&label=benjie_wh&style=flat&logo=x&color=000000)](https://x.com/benjie_wh)
