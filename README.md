# EQUILYTICS

End-of-day research for Indian equities. Explore market breadth, follow sector rotation and take a stock idea from screening to trade review.

[**Open interactive demo**](https://equilytics-portfolio.pages.dev/dashboard/demo) · [Product tour](https://equilytics-portfolio.pages.dev/)

[![Market overview showing index performance, market breadth and sector rotation in demo mode](assets/market-overview.png)](https://equilytics-portfolio.pages.dev/dashboard/demo)

## A session in the workspace

An index can rise while most of its stocks fall. Start in **Markets** and compare the index return with the advance–decline count. Switch to **Sector Rotation** to see which groups are gaining strength, then open a sector to inspect its constituents.

Use the **Screener** to shortlist a stock and check its price history. Set an entry and stop, size a practice position and record a partial exit. The **Trading Journal** keeps the trade history alongside your review.

The public demo covers **500 fictional securities across 12 sectors**, with 800 chart sessions per security. It uses a fixed simulation. Watchlists, practice trades and notes stay in your browser. Backtests and forward tests illustrate the research workflow and provide no evidence of investment returns.

## Engineering decisions

| Challenge | Implementation |
| --- | --- |
| Reproducing a market snapshot | The Python pipeline stages updates in DuckDB and verifies rebuilt tables using row counts and hashes. |
| Handling historical corrections | Incremental processing saves calculation state between sessions. Changes to earlier prices trigger a replay so later indicators reflect the correction. |
| Keeping sector comparisons consistent | A stable constituent order prevents small floating-point differences when the same data arrives in different partitions. |
| Preserving raw inputs | Lossless compression reduced a 17.79 GB archive to 1.30 GB. All 111,974 files were reconstructed and compared byte for byte. |

## Architecture

The private research application uses Python, FastAPI, DuckDB and Parquet. Its Next.js and TypeScript interface uses D3 and Lightweight Charts for interactive analysis.

The public demo runs as a separate static build on Cloudflare Pages. GitHub Actions publishes the demo without bundling private databases, personal records or research files.

[Akshat Sharma](https://github.com/Akshat1322) · This repository documents the project. The application source remains private.
