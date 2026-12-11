# GeckoPay — Superteam Earn submission (Consumer Apps, paste-ready)

Link to your Submission:
https://cashbags.github.io/geckopay/

Public GitHub repository:
https://github.com/cashbags/geckopay

Project name and one-line pitch:
GeckoPay — Pay any USD bill with any Solana token at live CoinGecko rates.

What role does CoinGecko API play in your project?
CoinGecko is the core: simple/price powers live USD/IDR/EUR conversion and the ticker; GeckoTerminal onchain token info and pools power the safety verdict (mint/freeze authority, holders, logos, deepest-pool liquidity, price impact) for Smart Pay, the 3-second Companion check for any ticker or mint, and live Split Blink quotes. Attributed in-app, no API key in frontend or repo, no mock prices.

How does your app use Solana?
Entirely Solana mainnet: pay with SOL/USDC/JUP/BONK/SKR or check any Solana mint, read-only Phantom connect with live SOL balance, shareable Solana payment links. Review only — the app never signs for the user.

Team members' X handles:
@damaidams

Any feedback on building with CoinGecko API?
Simple price plus onchain info/pools made a grounded consumer payment flow possible. Friction: public rate limits from mobile IPs, and keeping an Analyst key out of a static frontend needs a proxy pattern for hackathon builders.

Anything Else?
Demo video: [upload docs/demo.mp4, paste public link]
