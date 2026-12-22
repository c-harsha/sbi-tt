# sbi-tt-rates

Daily-refreshed CSV files of the **SBI TT BUY / TT SELL** reference rates for **USD, EUR, JPY, GBP**, published as raw files in this Git repo. Designed for direct ingestion by Excel ("Data → From Web") and Google Sheets (`=IMPORTDATA`). No analysis layer — you do that in your spreadsheet.

## URLs

Point your spreadsheet at the raw file on GitHub. Replace `c-harsha/sbi-tt` with this repo's path.

| Currency | URL |
|---|---|
| USD | `https://raw.githubusercontent.com/c-harsha/sbi-tt/main/data/usd.csv` |
| EUR | `https://raw.githubusercontent.com/c-harsha/sbi-tt/main/data/eur.csv` |
| JPY | `https://raw.githubusercontent.com/c-harsha/sbi-tt/main/data/jpy.csv` |
| GBP | `https://raw.githubusercontent.com/c-harsha/sbi-tt/main/data/gbp.csv` |

CSV columns: `date, currency, tt_buy, tt_sell`. Dates are `YYYY-MM-DD`. JPY is quoted **per 100 yen**, matching SBI's convention.

### Google Sheets

```
=IMPORTDATA("https://raw.githubusercontent.com/c-harsha/sbi-tt/main/data/usd.csv")
```

### Excel

`Data → From Web →` paste the URL.

## How it works

- **`fetcher.py`** — downloads the upstream SBI TT history, cleans it (rename columns, drop zero-valued rows, ISO date format), writes one CSV per currency to `data/`.
- **`.github/workflows/refresh.yml`** — runs `fetcher.py` daily at 13:30 UTC (19:00 IST) and on every push to `main`. If any CSV changed, it commits and pushes the new files back to this repo. Manual triggers are available from the Actions tab.

Because the upstream file always carries the full history, a successful refresh automatically backfills any days that were missed (e.g. during an Actions outage). No special catch-up logic needed.

## Data source

Upstream: `sahilgupta/sbi-fx-ratekeeper` on GitHub — a public daily mirror of SBI TT rates, since 6 January 2020. SBI's own pages only render one day at a time via JavaScript, so they cannot supply historical bulk. The mirror reproduces SBI's published values verbatim.

Data coverage: every working day from **2020-01-06** onward. No data exists upstream before then.

## Run locally (optional)

The published files refresh on GitHub, so you only need this for development. Uses Python 3.13, the same version as the workflow.

**Windows (PowerShell)**

```powershell
python3.13 -m venv venv
.\venv\Scripts\python.exe -m pip install -r requirements.txt
.\venv\Scripts\python.exe fetcher.py
```

**Linux / macOS**

```bash
python3 -m venv venv
venv/bin/pip install -r requirements.txt
venv/bin/python fetcher.py
```

`.gitattributes` keeps text files on LF line endings on every OS. Keep it: without it, a run on Windows marks every CSV line as changed.

Setting up a new Windows computer? [CLAUDE.md](CLAUDE.md#working-on-windows) has the full checklist and troubleshooting.

## Changelog

### v0.4.4 — current
- The GitHub Actions workflow now uses Python 3.13 instead of 3.12, matching the development machine. No changes to the fetcher, URLs or CSV format.
- Docs: Windows setup now uses Python 3.13 from the Microsoft Store.

### v0.4.3
- Docs only. `CLAUDE.md`: set the Windows project folder to `A:\Documents\Claude\work\sbi-tt-avg`.

### v0.4.2
- Development moved to Windows. No changes to the fetcher, workflow, URLs or data.
- `CLAUDE.md`: added Windows rules for Claude, a setup checklist and troubleshooting, and refreshed the project status.
- `README.md`: added Windows commands for running locally.
- Added `.gitattributes` to keep LF line endings on every OS, so running the fetcher on Windows doesn't mark every CSV line as changed.
- `.gitignore`: added `.claude/settings.local.json`, which holds per-machine settings.

### v0.4.1
- Docs only. No code or data changes.
- Rewrote `CLAUDE.md` as a self-contained guide for setting the project up on a new machine: setup steps, what `git clone` doesn't carry, workflow behaviour, the CSV format contract and troubleshooting.
- Corrected the data notes: SBI publishes on the 1st, 3rd and 5th Saturdays of each month, and the upstream mirror has one Sunday row (2026-09-27), which is passed through as-is.
- Clarified that the pre-v0.4.0 code is not in this repo's git history. This changelog is the only record of it.

### v0.4.0
- Switched the publishing surface from a self-hosted Flask server to **GitHub Pages-style raw URLs** backed by a daily GitHub Actions workflow.
- Removed: Flask server, Dockerfile, docker-compose, GitLab CI pipeline, in-container scheduler. The repo no longer needs any infrastructure.

### v0.3.0
- Project pivoted from averages to raw CSV publishing.
- Added Flask server publishing `/usd.csv`, `/eur.csv`, `/jpy.csv`, `/gbp.csv`, `/all.csv`.
- Multi-arch (linux/amd64 + linux/arm64) Docker image; GitLab CI build/test/publish pipeline.
- Docker Compose example.

### v0.2.0
- Streamlit web UI with time-frame selector, per-currency tabs, latest-rate panel, Excel download.
- Local CSV cache + daily scheduler.

### v0.1.0
- Initial CLI in `sbi_forex.py`: calendar-aligned weekly / monthly / quarterly / yearly averages, styled Excel export, optional Gmail SMTP delivery.
