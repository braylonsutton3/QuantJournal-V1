# QuantJournal V1.0

**Notion-to-statistics dashboard for a paper futures journal**

QuantJournal V1.0 reads completed MES trade entries from a Notion journal, validates the reported trade math against prices, calculates normalized one-contract performance statistics, and publishes numbered reports and an aggregate summary to a separate Notion statistics journal. It also provides a password-protected web dashboard.

V1.0 is the baseline implementation. The later [QuantJournal V1.1 repository](https://github.com/braylonsutton3/QuantJournal-V2-) adds performance calendars and read-only research browsing. If both services are configured against the same journals, only one should publish reports.

## Capabilities

- Reads direct child trade pages from a configured Futures Trades Notion page.
- Parses a `QuantJournal Statistical Data` section and validates required fields, price ticks, stop/target direction, risk, target R, realized R, dollar P&L, and outcome.
- Excludes incomplete, inconsistent, duplicate, or non-executed observation entries from statistics and displays their status.
- Publishes one numbered report per source trade and refreshes an aggregate performance page on sync.
- Displays all-time, current Eastern Time week, and current Eastern Time month statistics, plus cumulative R and gross P&L charts.
- Supports manual **Sync Notion** and background polling while the Render service is awake.

## Calculation model

Prices must be in MES quarter-point increments. The application uses **$5 per MES point** and normalizes the calculations to one contract. For each trade, it derives risk from entry and original stop, target distance from entry and original target, and realized result from entry and executed exit. It checks the journal's reported values against these calculations, including a 0.011 tolerance for reported R.

The dashboard reports trade count, win rate, cumulative R, gross P&L, expectancy in R, profit factor in R, maximum drawdown in R, and win/loss/breakeven counts. Breakeven trades remain in the win-rate denominator. Weekly and monthly periods follow the Eastern Time calendar. Simulated and actual journaled trades are pooled; commissions and slippage are excluded.

## Notion entry format

Create a direct child page under the Futures Trades page. Include one `QuantJournal Statistical Data` section with all required fields. The heading and values may be separate Notion blocks or lines in one block.

```text
QuantJournal Statistical Data
Trade date: 2026-12-09
Entry time (ET): 18:18
Session: Asia
Direction: Long
Entry price: 7287.00
Original stop-loss price: 7278.50
Original take-profit price: 7303.50
Executed exit price: 7291.00
Initial risk in points: 8.50
Initial risk in dollars: $42.50
Original target R: 1.94R
Realized R (+/-): +0.47R
Realized dollar amount (+/-): +$20.00
Outcome: Win
```

The source journal is read-only. Entries with missing or inconsistent values appear under **Excluded / pending** and are reconsidered on later syncs.

## Deploy on Render

1. Create a Python web service from this repository. The commands and environment variable names are also listed in `render.yaml`.
2. Create a Notion internal integration with **Read content**, **Insert content**, and **Update content** capabilities. Connect it to the Futures Trades and Quantitative Statistics Journal pages.
3. Set these variables in Render's **Environment** settings:

   | Variable | Purpose |
   | --- | --- |
   | `NOTION_API_KEY` | Notion integration secret |
   | `TRADING_JOURNAL_ID` | Futures Trades parent page ID |
   | `STATISTICS_JOURNAL_ID` | Quantitative Statistics Journal parent page ID |
   | `APP_PASSWORD` | Unique password for the dashboard |

4. Keep the default username `quantjournal` and sign in with the configured password. Wait for **Last successful sync** to update, then compare a report and the summary with their source journal entries. Use **Sync Notion** to request a manual sync.

Keep credentials in Render; do not commit them. The `/health` endpoint reports web-process availability only and does not confirm a successful Notion sync. The Render free service can sleep, pausing background polling until it wakes.

### Single-publisher deployment

V1.0 polls by default when its required Notion variables are configured. If V1.0 and V1.1 use the same journals, set `ENABLE_SYNC=0` on the legacy V1.0 service and let V1.1 be the sole publisher. Avoid running overlapping publisher instances during deployment: Notion writes are not transactional across hosts.

## Run locally

Requires Python 3.9 or later.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m unittest -v
ENABLE_SYNC=0 APP_PASSWORD=local-test python -m flask --app app run
```

Open [http://127.0.0.1:5000](http://127.0.0.1:5000). Keep real Notion credentials out of local examples and source control. To test Notion writes, use a separate test destination.

## Sync and recovery behavior

The dashboard rebuilds its in-memory view from Notion when the process starts. A failed sync leaves the last successful results visible and reports the error. The next sync reconciles partial writes. Reports are associated with source page IDs; invalid entries are marked excluded while retaining their report link. Sequence numbering accounts for existing numbered pages.

The service is configured for one instance and one Gunicorn worker. Syncs are serialized on that host, and polling waits five minutes after each run completes. Host-local locking helps prevent overlapping syncs within one service. It does not provide a cross-host transaction if Render instances overlap during deployment.

## Scope and limitations

- MES trade statistics only; results are normalized to one contract.
- Input comes from the existing Notion page layout; V1.0 supports direct child trade pages.
- No broker connection, order placement, live market data, or execution verification.
- No historical candle backtesting, AI diagnostics, or strategy validation.
- Gross values exclude commissions, fees, spread, slippage, and other execution costs.
- Render's health check does not validate Notion connectivity or data freshness.
- Background polling pauses while the free Render service sleeps.

## Repository contents

| Path | Purpose |
| --- | --- |
| `app.py` | Flask dashboard, Notion sync, field validation, calculations, and report publishing |
| `templates/` | Dashboard and trade-detail pages |
| `gunicorn.conf.py` | Gunicorn worker startup configuration |
| `render.yaml` | Render service definition |
| `requirements.txt` | Python dependencies |
| `test_app.py` | Unit tests |

## Disclaimer

For educational and paper-trading journal research. Futures trading involves substantial risk. Calculated historical statistics do not predict future results and are not a guarantee of achievable execution or limited losses.
