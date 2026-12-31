# EQUILYTICS

An end-of-day research workspace for Indian equities. Follow a market move from the index to an individual stock, then review the trade you planned.

[**Explore the interactive demo**](https://equilytics-portfolio.pages.dev/dashboard/demo) · [Website and product tour](https://equilytics-portfolio.pages.dev/)

The demo runs without a login. It uses **500 fictional securities across 12 sectors**, with **800 trading sessions per security**. Prices, trades and research results are simulated.

[![EQUILYTICS market dashboard in Demo Mode, showing the Nifty 50 chart, market breadth and sector rotation](assets/market-overview.png)](https://equilytics-portfolio.pages.dev/dashboard/demo)

## How broad was the rally?

A rising index can hide weakness in most of its constituents. EQUILYTICS brings index returns, participation and individual price histories into the same workspace so you can check which stocks actually moved.

| Question | Where to look |
| --- | --- |
| Who participated? | Compare advances and declines in **Markets**, inspect constituents in **Sector Explorer**, then replay leadership changes in **Sector Rotation**. |
| Which ideas deserve a closer look? | Filter unproven setups in the **Screener**, inspect the candles and technical levels in **Stock Research**, and save a shortlist in **Watchlist**. |
| Did I follow my plan? | Size a practice trade in **Positions**, record a partial exit and review the completed trade in **Trading Journal**. |
| Would the idea hold up? | Compare historical entries with a random baseline in **Backtests**, follow new signals in **Forward Testing** and draft a question in **Research Log**. |

Your watchlist, practice trades and notes stay in your browser. **Settings** lets you adjust preferences or reset the demo.

## Two ways to run the workspace

**Public demo.** A deterministic Python simulation generates one shared price and volume history. The charts, scanner results and practice books use the same securities. GitHub Actions publishes a static Next.js and TypeScript build to Cloudflare Pages. The demo loads longer chart histories on demand and needs no connection to the private API.

**Private application.** Python stages end-of-day inputs in DuckDB, applies corporate actions and calculates indicators and sector metrics. FastAPI serves the research interface. The frontend uses D3 and Lightweight Charts for interactive analysis. Source code, market datasets, personal records and private research stay outside this repository.

## Engineering decisions

**When is yesterday’s state still valid?** A split or bonus issue can change earlier adjusted prices. The incremental pipeline checks a fingerprint of prior inputs and calculation state before resuming. A mismatch triggers historical replay. In isolated tests, I compared incremental output with a full rebuild in both directions, preserving duplicates and excluding only ingestion timestamps.

**Can the original inputs be recovered?** Lossless compression reduced a historical archive from **17.79 GB to 1.30 GB**, a **92.71%** reduction measured in bytes. I decompressed all **111,974 files** and compared each byte stream with its original.

**What keeps the demo consistent?** Automated checks reconcile chart prices with sector constituents, moving averages, scanner matches and practice fills. Browser tests follow a stock from screening through position sizing, partial sale, closure and journal review.

## Research discipline

The private research process records hypotheses and decision criteria before measuring outcomes. It uses information available at the decision date, compares entries with same-day random alternatives and resamples whole months to estimate uncertainty. Reserved evaluation periods are locked against reuse.

The public replays illustrate that workflow. They do not establish investment performance or provide trading recommendations.

[Akshat Sharma](https://github.com/Akshat1322) · Project showcase · Application source is private.
