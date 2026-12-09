# investor-strategy

A bilingual (Arabic / English) investment strategy questionnaire that returns a
different allocation for each macro path across Saudi and US markets, futures
included. Runs as a Telegram Mini App and degrades to a normal web page.

Open `index.html` — it is self-contained, no build step, no server code.

## What it does

Nine questions (capital and base currency, horizon, risk tolerance, maximum
acceptable drawdown, money needed within a year, monthly income draw, income
versus growth, markets, futures in or out), then:

- a base allocation across Saudi and US sleeves: equities, index futures,
  single-stock futures, sukuk, Treasuries, REITs, gold and crude futures, cash;
- five macro paths (oil-led risk-on, global growth scare, higher for longer,
  oil slump, inflation shock), each with its own tilted allocation, its
  12-month return, the worst dip inside it, and a flag when that dip breaches
  the drawdown the investor said they could sit through;
- what stays in every path, futures notional against a 25% cap, the risks, the
  assumptions and a disclaimer.

Everything is a scenario with reasoning. Nothing here recommends buying or
selling anything.

## Files

    index.html        the built app (single file, what Pages serves)
    src/App.tsx       screens, questionnaire, output, language switch
    src/engine.ts     allocation, factor model, the five paths, drawdowns
    src/strings.ts    every user-visible string, English and Arabic
    src/kit.tsx       stand-ins for the hosted-file components
    snapshot.json     end-of-day data behind the page (sample values today)

## Rebuilding after a source change

    npm i react@18 react-dom@18 esbuild
    node build.mjs        # writes index.html

## Data

End-of-day only, never a live feed: the page reads the snapshot bundled at
build time, so nothing calls a data API while someone is using it. The values
in `snapshot.json` are illustrative and the page says so.

Sources and their state as observed on 2026-12-09:

| Source | State | Note |
| --- | --- | --- |
| Saudi Exchange end-of-day | blocked | HTTP 403 to a direct fetch from a datacentre IP |
| Twelve Data (US) | needs key | HTTP 401 without an API key |
| CME daily settlements | blocked | HTTP 403, scripted access refused |

## Limits

- No fees, financing, roll cost, zakat or tax are modelled.
- Volatility per sleeve is a stated assumption, not measured from the snapshot yet.
- Nothing is stored: the investor's answers live in the page for the session.
