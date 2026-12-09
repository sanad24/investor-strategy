# investor-strategy

A Telegram Mini App (and plain web page) that turns nine questions about an
investor into five macro-path scenarios across the Saudi and US markets.

The page shows, for each macro path, how a portfolio would be split across
asset classes and markets, the reasoning behind that split, the drawdown that
path implies, and the risks attached to it. It never says buy or sell: the
output is a set of scenarios for a conversation, not a recommendation.

## Files

    index.html      the whole app: markup, styles and the bundled script
    snapshot.json   end-of-day market data the page is built from
    README.md       this file

## Languages

Arabic (right-to-left, default) and English, switchable on every screen
without losing answers. Arabic is hand-written, not machine translated.

## Data

End-of-day only. The page never calls a market data API while in use; the
numbers come from `snapshot.json`, which is bundled at build time. The values
in the committed snapshot are illustrative sample values and the page labels
them as such. Sources intended for the nightly snapshot:

| Source | State | Note |
| --- | --- | --- |
| Saudi Exchange end-of-day | blocked | HTTP 403 to a direct fetch from a datacentre IP |
| Twelve Data (US) | needs key | HTTP 401 without an API key |
| CME daily settlements | blocked | HTTP 403, scripted access refused |

## Telegram

The page loads the Telegram WebApp SDK and calls ready()/expand() when it runs
inside Telegram. Outside Telegram it works as a normal web page. The SDK only
populates initData inside Telegram, so that part can only be checked by
opening the page from the bot.

## Limits

- No fees, commissions, financing, roll costs, zakat or tax are modelled.
- Futures are modelled as margined notional exposure capped at 25% of capital.
- It does not know about debts, other assets, or the investor's tax position.
