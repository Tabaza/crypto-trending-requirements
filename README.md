# Crypto trending requirements

Minimum market cap, volume, liquidity and transaction counts that paid trending services ask
for before they place a token on 18 trending lists: DexScreener, GeckoTerminal,
Phantom, Padre, Axiom, GMGN, Solscan, Etherscan, BscScan, BaseScan, RobinScan, RugCheck,
CoinGecko and CoinMarketCap. Covers Solana, Ethereum, BNB Smart Chain, Base, Robinhood Chain,
Arc and Elysium.

Maintained by **[SolanaMaker (Solana Maker)](https://solanamaker.com/)**, the multi-chain guide to Telegram
volume boosters and trending services. Requirements as listed by the services on **2026-12-16**.
Prices are not included: they change often and are shown inside each service.

## Files

| File | Contents |
| --- | --- |
| [`data/trending-requirements.json`](data/trending-requirements.json) | Every trending list with its packages, run times and minimums |
| [`data/trending-requirements.csv`](data/trending-requirements.csv) | The same, one row per package |
| [`data/chains.json`](data/chains.json) | Each network: fee token, main exchanges, mainnet date and guide |

## Requirements at a glance

| Trending list | Option | Runs | Minimum |
| --- | --- | --- | --- |
| [DexScreener Trending](https://solanamaker.com/services/#dexscreener-trending) | Solana | 12h | MCAP $80k+, VOL $300k+ |
| [DexScreener Trending](https://solanamaker.com/services/#dexscreener-trending) | Solana | 24h | MCAP $80k+, VOL $300k+ |
| [DexScreener Trending](https://solanamaker.com/services/#dexscreener-trending) | Ethereum / BSC | 24h | LP $30k+, VOL $150k+ |
| [DexScreener Trending](https://solanamaker.com/services/#dexscreener-trending) | Base | 24h | None |
| [DexScreener Trending](https://solanamaker.com/services/#dexscreener-trending) | Arc / Robinhood Chain | 24h | MCAP $40k+, VOL $100k+ |
| [GeckoTerminal Trending](https://solanamaker.com/services/#geckoterminal-trending) | Full Trending (Search + Pool Page) | 24h | TXs 1,000+, VOL $20k+ / 24h |
| [GeckoTerminal Trending](https://solanamaker.com/services/#geckoterminal-trending) | Pool Page Trending | 24h | TXs 1,000+, VOL $20k+ / 24h |
| [GeckoTerminal Trending](https://solanamaker.com/services/#geckoterminal-trending) | Search Trending | 24h | None |
| [Phantom Trending Searches](https://solanamaker.com/services/#phantom-trending-searches) | Solana, Ethereum, BNB Chain, Base, Arc, Robinhood Chain, Polygon | 24h | MCAP $50k+ |
| [Phantom Chat Trending](https://solanamaker.com/services/#phantom-chat-trending) | Solana | 24h | MCAP $200k+ |
| [Padre Top 1–10](https://solanamaker.com/services/#padre-top) | Solana, top 1–10 | 24h | TXs 500+, VOL $10k+ / 24h |
| [Padre Trending Search](https://solanamaker.com/services/#padre-trending-search) | Solana | 6h / 12h / 24h | TXs 500+, VOL $10k+ / 24h |
| [Axiom Viewers](https://solanamaker.com/services/#axiom-viewers) | Solana, Ethereum, BNB Chain, Base, Robinhood Chain, Arc, HyperEVM, Ink, 1–500 viewers | 12h / 24h | MCAP $20k+ |
| [GMGN Viewers](https://solanamaker.com/services/#gmgn-viewers) | Solana, Ethereum, BNB Chain, Base, Robinhood Chain, Arc, 1–500 viewers | 12h / 24h | Listed on GMGN |
| [Based Bot Most Viewed](https://solanamaker.com/services/#based-bot-most-viewed) | Solana, Ethereum, BNB Chain, Base, Robinhood Chain, HyperEVM, Monad and more | 24h | None |
| [Solscan Trending](https://solanamaker.com/services/#solscan-trending) | Solana, top 1–5 | 24h | None |
| [Etherscan Trending](https://solanamaker.com/services/#etherscan-trending) | Top 1–3 | 24h | None |
| [BscScan Trending](https://solanamaker.com/services/#bscscan-trending) | Top 1–3 | 24h | None |
| [BaseScan Trending](https://solanamaker.com/services/#basescan-trending) | Top 1–3 | 24h | None |
| [RobinScan Trending](https://solanamaker.com/services/#robinscan-trending) | Top 1–3 | 24h | None |
| [RugCheck Most Viewed](https://solanamaker.com/services/#rugcheck-most-viewed) | Solana | 24h | RugCheck: Good |
| [CoinGecko Search](https://solanamaker.com/services/#coingecko-search) | Main Trending list | 24h | Listed on CoinGecko, Rank #1,000 or better |
| [CoinGecko Country](https://solanamaker.com/services/#coingecko-country) | 5 country Trending lists | 24h | Listed on CoinGecko |
| [CoinMarketCap Trending](https://solanamaker.com/services/#coinmarketcap-trending) | Trending top 10 | 4h / 8h / 12h | Listed on CoinMarketCap, VOL $2M+ / 24h |

## What these numbers mean

- A minimum is what a token needs before an order is accepted. Meeting it does not guarantee a spot.
- Lists rank by activity and filter repeated wallets, so the outcome still depends on real trading.
- "None" means the service listed no minimum for that option.
- DEXTools Trending is also sold, with its terms shown inside the bot, so it is not in the table.
- Plain-language explanations of every list: [https://solanamaker.com/insights/trending-services-guide/](https://solanamaker.com/insights/trending-services-guide/)
- Which volume booster fits which chain: [https://solanamaker.com/bots/](https://solanamaker.com/bots/)

## Chains

| Network | Type | Fee token | Main exchanges | Guide |
| --- | --- | --- | --- | --- |
| Solana | Layer 1 | SOL | Pump.fun, PumpSwap, Raydium, Meteora | [Solana volume bot](https://solanamaker.com/insights/solana-volume-bot/) |
| Ethereum | Layer 1 | ETH | Uniswap | [Ethereum volume bot](https://solanamaker.com/insights/ethereum-volume-bot/) |
| BNB Smart Chain | Layer 1 | BNB | PancakeSwap, Four.meme | [BNB Smart Chain volume bot](https://solanamaker.com/insights/bsc-volume-bot/) |
| Base | Ethereum layer 2 | ETH | Uniswap, Aerodrome | [Base volume bot](https://solanamaker.com/insights/base-volume-bot/) |
| Robinhood Chain | Ethereum layer 2 | ETH | Uniswap | [Robinhood Chain volume bot](https://solanamaker.com/insights/robinhood-chain-volume-bot/) |
| Arc | Layer 1 | USDC |  | [Arc volume bot](https://solanamaker.com/insights/arc-volume-bot/) |
| Elysium | Layer 2 for Hyperliquid | HYPE |  | [Elysium volume bot](https://solanamaker.com/insights/elysium-volume-bot/) |

## Cite this data

> SolanaMaker, "Crypto trending requirements", 2026-12-16. https://solanamaker.com/services/

Licensed [CC BY 4.0](LICENSE): reuse it freely with a link to https://solanamaker.com/.
Spotted a change? Open an issue or write to hello@solanamaker.com.

Not financial advice. Some countries treat artificial trading volume as market manipulation;
check the rules where you live.
