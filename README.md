# QuantJournal V1

QuantJournal reads completed MES trades from the Futures Trades Notion page, independently calculates one-contract gross results, and publishes a private dashboard, numbered reports, and an aggregate performance page in the Quantitative Statistics Journal.

## One-time connection

1. Connect the private GitHub repository to a Render Python web service. Use the commands in `render.yaml`. The free service is suitable for testing and pauses polling when Render puts it to sleep.
2. In [Notion integrations](https://www.notion.so/my-integrations), create an internal integration with read, insert, and update content capabilities. In the menu of each Notion journal page, add the integration under **Connections**.
3. In the service's **Environment** tab, set `NOTION_API_KEY` to the integration secret. Set `TRADING_JOURNAL_ID` to the Futures Trades page ID and `STATISTICS_JOURNAL_ID` to the separate Quantitative Statistics Journal page ID. Set `APP_PASSWORD` to a long, unique password. Keep the secret and password out of GitHub and chat.
4. Open the Render HTTPS URL. Sign in as `quantjournal` with `APP_PASSWORD`. Wait for **Last successful sync** to show a timestamp, then open a trade and compare its R, dollar result, and numbered Notion report to the source. Use **Sync Notion** and refresh to check a manual run. The public health endpoint checks the web process only.

New Dot entries use the same connection automatically. The source journal is read-only. The app writes only identified QuantJournal reports under the destination including a performance page refreshed on sync with all-time, weekly, and monthly metrics. It reserves sequence numbers already in use, including existing manually created numbered pages.

## Trade format

Dot's existing layout uses direct child pages of Futures Trades. Each entry needs a section with these values. The heading and fields can be separate Notion blocks or separate lines within a block. An incomplete or inconsistent entry appears under **Excluded / pending** and is checked again each sync.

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

## Local checks

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m unittest -v
ENABLE_SYNC=0 APP_PASSWORD=local-test python -m flask --app app run
```

Visit http://127.0.0.1:5000 for the local dashboard. Use the Render HTTPS URL for real credentials. To test actual Notion writes, point the integration at a separate test destination first.

## Calculation and sync behavior

Results use MES quarter-point prices, $5 per point, and a 0.011 tolerance for reported R. They pool simulated and actual trades, before commissions and slippage. Win rate includes breakevens in the denominator. Profit factor and closed-trade drawdown are measured in R. The weekly and monthly summaries use the current Eastern Time calendar periods.

Run one service instance and one Gunicorn worker from the repository root. Gunicorn starts the Notion poller after the worker initializes, including when app preloading is enabled. The application polls five minutes after each run finishes and serializes syncs on the same host. Reports are keyed by source page ID. Invalidated reports retain their link and show **Excluded** until a valid source returns. The dashboard rebuilds from Notion on restart. A failed sync leaves the last successful dashboard visible and shows the error. A subsequent run reconciles partial writes. If old and new Render instances overlap during deployment, Notion writes are not transactional across hosts. Any duplicate found on a later sync is marked excluded and the dashboard links to one canonical report.

V1 supports the existing direct-child-page journal layout. AI diagnostics and historical backtesting are outside this application.
