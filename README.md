# GeckoPay — Smart Solana Payments and Wallet Companion

Pay any USD bill with any Solana token at live CoinGecko rates. Merchant
receives exact USDC value; you pay from the token already in your wallet.

**Live:** https://cashbags.github.io/geckopay/

Built for Superteam Earn × CoinGecko Long Tail, Consumer Apps track.

## Three tabs

- **Smart Pay** — enter a USD bill, pick SOL / USDC / JUP / BONK / SKR
  (real CoinGecko logos), see the exact token amount, deepest-pool
  liquidity, estimated price impact and a plain-language safety verdict
  before you sign. Review only: GeckoPay never signs or sends a
  transaction for you.
- **Companion** — 3-second safety check for any ticker, token name or
  Solana mint, plus read-only Phantom connect with live SOL balance.
- **Split Blink** — shareable payment link with live SOL / USDC / BONK
  quotes that update from CoinGecko rates.

## CoinGecko API at the core

- `GET api.coingecko.com/api/v3/simple/price` — live USD/IDR/EUR rates
  and 24h change for the ticker and currency conversion.
- GeckoTerminal onchain `tokens/{mint}/info` and `/pools` — mint/freeze
  authority, holder concentration, logos, deepest-pool liquidity, price.
- GeckoTerminal `search/pools?network=solana` — resolve any ticker/name.
- DexScreener/Jupiter are labelled fallbacks for price/liquidity only if
  CoinGecko is unreachable from the visitor's browser. No mock prices,
  no API key in the frontend or repo. Attribution in-app.

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Team

Damai Darmawan — solo builder. Not financial advice.
