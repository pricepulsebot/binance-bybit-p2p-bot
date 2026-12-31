# Price Pulse: P2P ad repricing bot for Binance and Bybit

[Price Pulse](https://pricepulsebot.com) keeps the P2P ads of Binance and Bybit merchants competitively priced, automatically and around the clock, within the limits each merchant sets. It also handles break mode on Binance and answers order chats with AI.

> **This repository contains documentation only, not source code.** Price Pulse is a hosted service. There is nothing to download or install. The only official addresses are [pricepulsebot.com](https://pricepulsebot.com) and [app.pricepulsebot.com](https://app.pricepulsebot.com).

## What it does

| Feature | How it works |
|---|---|
| Three pricing modes | Follow competitors, keep a set percentage from the market average, or keep a set percentage from the spot price |
| Bait ad filters | Skip ads by order size, payment method, merchant status and price range. Follow or ignore merchants by name |
| Price limits | The bot never prices outside the minimum and maximum you set |
| Price jump check | If a new price would move an ad by more than 20% and competitors' prices don't support it, the bot keeps the current price |
| Auto-break (Binance) | Switches break mode automatically, so ads aren't disabled for staying in break too long |
| AI order chat | Replies in the buyer's language. You choose Off, Draft (you approve each reply) or Auto. It uses only payment details you wrote yourself and never releases crypto |
| Several accounts | Binance and Bybit accounts in one dashboard. The number depends on the plan |
| Analytics | Orders, volume and estimated profit for each fiat currency |

## How to start

1. Create an account at [app.pricepulsebot.com](https://app.pricepulsebot.com). The 10-day trial needs no card.
2. Create an API key on [Binance](https://pricepulsebot.com/help/binance-api-keys) or [Bybit](https://pricepulsebot.com/help/bybit-api-keys) and connect it.
3. Import your P2P ads.
4. Choose a pricing mode, competitors, and your minimum and maximum price.

## API keys and safety

- API keys never need withdrawal permission. Keep it switched off.
- Price Pulse is not an exchange or a wallet. It doesn't hold or move your funds.
- Add the server IP you are given to the key's allowlist.
- Never post an API key or secret in a GitHub issue.

## FAQ

**Is Price Pulse open source?**
No. It is a paid hosted service with a free trial.

**Does it trade for me?**
No. It edits the price and status of your own P2P ads. It doesn't buy or sell on the spot market.

**Does it guarantee first place or profit?**
No. It follows your rules and stays within your limits.

**Which exchanges does it support?**
P2P ads on Binance and Bybit.

## Guides

- [P2P repricing bot: how it sets your price](https://pricepulsebot.com/guides/p2p-repricing-bot)
- [Binance auto-break](https://pricepulsebot.com/guides/binance-p2p-auto-break)
- [Competitor price tracking and bait ads](https://pricepulsebot.com/guides/p2p-competitor-price-tracking)
- [Binance P2P ads not showing](https://pricepulsebot.com/guides/binance-p2p-ads-not-showing)
- [How to check a P2P buyer before you release](https://pricepulsebot.com/guides/check-p2p-buyer-before-release)

## Contact

[Contact page](https://pricepulsebot.com/contact)

Price Pulse is an independent product. It is not affiliated with or endorsed by Binance or Bybit.
