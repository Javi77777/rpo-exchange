# RPO Exchange

Peer-to-peer RPO / USDT trading, crypto-only. Wallet to wallet — no middleman, no account.

**Live demo:** https://javi77777.github.io/rpo-exchange/

## Status: demo front-end

Offers, escrow and trades are simulated in the browser (localStorage). No real crypto moves. On-chain escrow on the RPO network (Cosmos SDK, chain `rpo-testnet-1`, denom `urpo`) is coming soon.

## Features

- Order book for RPO / USDT: sell offers and buy offers, with price, amount, total and maker.
- Create an offer (buy or sell) at your own price — wallet required.
- Accept an offer: trade moves into escrow (simulated), then either side confirms receipt to complete it.
- My offers & trades: cancel open offers, track escrow/completed trades.
- Hero stats: last price, active offers, demo volume — all from the order book and completed trades.
- Wallet connect: MetaMask / Rabby (EVM, BNB Chain) and Phantom / Solflare / MetaMask (Solana).
- Seed offers included so the book is never empty. "Reset demo data" restores them.

## Notes

- Prices come only from makers' offers. There is no fixed or official RPO price.
- Single static file (`index.html`), no external libraries, no CDN, no fonts, no images.
- Crypto-only: no bank, no fiat.
