# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository. It is written to be self-contained: a fresh clone on a new machine plus this file should be enough to pick the project back up.

## Purpose

Publish daily SBI TT BUY / TT SELL reference rates (USD, EUR, JPY, GBP) as raw CSV files in this Git repo, served via `raw.githubusercontent.com` URLs for Excel / Google Sheets ingestion. The repo is intentionally **infrastructure-free**: GitHub Actions does the cron, and the repo itself is the publishing surface.

## Repo identity

| Thing | Value |
|---|---|
| GitHub repo | `c-harsha/sbi-tt` (public, so raw URLs work without auth) |
| Remote (SSH) | `git@github.com:c-harsha/sbi-tt.git` |
| Default branch | `main` (only branch) |
| Development machine | Windows (moved from Debian Linux in December 2026) |
| Local folder | `A:\Documents\Claude\work\sbi-tt-avg` (Git Bash: `/a/Documents/Claude/work/sbi-tt-avg`). It was `~/sbi-tt-avg` on the Linux machine. |
| Project name in README | `sbi-tt-rates` |
| Current version | v0.4.4 (see README changelog) |

## Working on Windows

Development happens on native Windows. No WSL or Docker is needed. The daily job does not depend on this computer: it runs on GitHub's Ubuntu runners, whether the PC is on or off.

### Rules for Claude

- **Interpreter:** always call the venv's Python by path. Git Bash: `venv/Scripts/python.exe`. PowerShell: `.\venv\Scripts\python.exe`. The Linux path `venv/bin/python` does not exist here.
- **Shell:** with Git for Windows installed, Claude Code has a Bash tool (Git Bash) and usually a PowerShell tool as well. Match the syntax to the tool: Unix syntax and forward slashes in Bash, PowerShell syntax in PowerShell.
- **Don't activate the venv.** Calling `python.exe` by path avoids PowerShell's execution-policy error on `Activate.ps1`.
- **Python 3.13 comes from the Microsoft Store.** Create the venv with `python3.13`, and use the venv path after that. The `py` launcher may not be installed, so don't rely on it. Don't install a second Python.
- **Line endings:** `.gitattributes` keeps every text file LF. Don't remove it. pandas writes CRLF on Windows, so without it every line of `data/*.csv` would show as changed. After a local run, git may print `CRLF will be replaced by LF`. That warning is harmless.
- **Encoding:** pass `encoding="utf-8"` when opening text files in Python. Older Python versions on Windows default to cp1252, and the docs contain non-ASCII characters.
- **`refresh.yml` stays Linux.** Its `run:` steps execute in bash on `ubuntu-latest`. Don't convert them to Windows syntax.
- **No Task Scheduler job.** GitHub Actions is the only scheduler.

### Setup checklist (fresh Windows computer)

GitHub holds everything needed. No files have to be copied from the Linux machine.

**1. Install the tools** (PowerShell, no administrator window needed; approve any prompts)

```powershell
winget install --id Git.Git -e
winget install --id GitHub.cli -e
irm https://claude.ai/install.ps1 | iex
```

Python 3.13 is installed separately, from the Microsoft Store. The last line installs the Claude Code CLI. Skip it if you only want the desktop app, from https://claude.com/download. Close PowerShell and open a new window so the new commands are found, then check:

```powershell
git --version
gh --version
python3.13 --version
```

The project uses Python 3.13 both here and in CI. If `python3.13` isn't found, try `python --version`, then `py -3.13 --version`, and use whichever reports 3.13.

**2. Set the git identity.** Use the same name and email as the existing commits. `git log -1 --format="%an <%ae>" 6ef1bc6` on any clone shows them.

```powershell
git config --global user.name "Harsha"
git config --global user.email "<same email as the existing commits>"
```

**3. Sign in to GitHub**

```powershell
gh auth login
```

Choose GitHub.com, then SSH, then generate a new SSH key and let `gh` upload it, then sign in with the browser as `c-harsha`. Check it:

```powershell
ssh -T git@github.com
```

Answer `yes` to the first-time host question. The expected reply is `Hi c-harsha! You've successfully authenticated, but GitHub does not provide shell access.` Create a new key on this computer; don't copy keys or tokens from the old one.

**4. Clone** into `A:\Documents\Claude\work\sbi-tt-avg`. The last argument of `git clone` sets the folder name, because the GitHub repo is called `sbi-tt`. If `A:\Documents` is synced by OneDrive or a similar tool, exclude this folder: syncing `.git` and `venv` causes locked files.

```powershell
mkdir A:\Documents\Claude\work -Force
cd A:\Documents\Claude\work
git clone git@github.com:c-harsha/sbi-tt.git sbi-tt-avg
cd sbi-tt-avg
```

**5. Create the Python environment**

```powershell
python3.13 -m venv venv
.\venv\Scripts\python.exe -m pip install -r requirements.txt
```

**6. Verify**

```powershell
.\venv\Scripts\python.exe fetcher.py
git diff --stat
gh run list --limit 5
```

- `fetcher.py` prints four lines like `USD: wrote 1660 rows to ...\data\usd.csv, latest = 2026-12-19`.
- `git diff --stat` shows nothing, or only a few lines per CSV: new rates, or same-date rows that swapped places (see "Known issue" under Domain notes). CRLF warnings are harmless. Thousands of changed lines means the line-ending rule isn't working. Either way, finish with `git restore data/` and let the workflow publish the data.
- `gh run list` shows recent runs as `success`.

**7. Open it in Claude**

- **Desktop app:** open the **Code** tab, choose the local environment, and select `A:\Documents\Claude\work\sbi-tt-avg` as the project folder. Ordinary chats in the app don't work inside the folder or load this file.
- **CLI:** run `claude` from inside the `sbi-tt-avg` folder.

Claude reads this `CLAUDE.md` automatically. To confirm, ask: "What does this project do, and is the daily refresh healthy?"

### What does not come with the clone

| Item | What to do |
|---|---|
| `venv/` | Recreate it (step 5). A Linux venv cannot run on Windows. |
| `.claude/settings.local.json` | Start fresh. The old one held Linux paths and stale entries. It is gitignored. |
| Claude Code memory | Nothing to copy; it was empty. This file holds the project knowledge. |
| Claude Code plugins and global settings | Optional; reinstall any you want. The project needs none. |
| `gh` sign-in, SSH keys | Create new ones (step 3). |

There are no secrets, `.env` files or local services.

### Retiring the Linux checkout

Before deleting it, `git status` should be clean and `git log --branches --not --remotes` should print nothing. The Linux checkout can also stay as a spare: pull before editing on either machine, and push when done.

### Windows troubleshooting

| Symptom | Fix |
|---|---|
| `git` or `gh` is not recognised | Open a new terminal. If it persists, rerun the matching `winget install`. |
| `python3.13` is not recognised, or `python` opens the Microsoft Store | Check that Python 3.13 is installed in the Store app, and that its entries are on under Settings > Apps > Advanced app settings > App execution aliases. |
| `Activate.ps1 cannot be loaded because running scripts is disabled` | Don't activate; call `.\venv\Scripts\python.exe` directly. |
| `Permission denied (publickey)` | Rerun `gh auth login` with SSH, or clone over HTTPS: `gh auth setup-git`, then `git clone https://github.com/c-harsha/sbi-tt.git sbi-tt-avg`. |
| `detected dubious ownership in repository` | Can happen if `A:` is a network or external drive. Run the `git config --global --add safe.directory ...` command that git prints. |
| Every line in `data/*.csv` shows as changed | Check that `.gitattributes` exists, then run `git restore data/`. |
| `ReadTimeout` from `fetcher.py` | Usually a temporary network problem reaching GitHub. Run it again. The script rewrites whole files, so a rerun is always safe. |
| `git push` rejected (non-fast-forward) | The bot pushed first. Run `git pull --rebase`, then push again. |

## Always pull before editing

The bot commits to `main` almost every day (`data: refresh YYYY-MM-DD`), so a local checkout falls behind quickly. Before changing anything:

```bash
git pull --rebase
```

Bot commits only ever touch `data/`, so rebasing code changes on top of them won't conflict unless you also edited `data/`. Don't edit it by hand; let the workflow regenerate it. If a local run left changes there, run `git restore data/` before pulling.

## State as of 2026-12-22

- Workflow is healthy: the most recent scheduled runs all succeeded, mostly in 18 to 26 seconds.
- Latest published row: `2026-12-19` (USD 91.90 / 92.75). Upstream had nothing newer when checked on 2026-12-22.
- Row counts: USD, EUR and GBP have 1660 rows each; JPY has 1659 (one upstream zero row dropped).
- `fetcher.py` and `requirements.txt` are unchanged since the initial commit `6ef1bc6`. v0.4.1 to v0.4.3 changed only docs and git config files, and v0.4.4 moved the workflow from Python 3.12 to 3.13. Every other commit is a bot data refresh.

## Files

```
.
├── fetcher.py                     # download + clean + write data/*.csv
├── requirements.txt               # pandas, requests (unpinned)
├── .github/workflows/refresh.yml  # daily cron + commit-back
├── data/
│   ├── usd.csv
│   ├── eur.csv
│   ├── jpy.csv
│   └── gbp.csv
├── README.md                      # user-facing: URLs, Sheets/Excel usage, changelog
├── CLAUDE.md                      # this file
├── .gitattributes                 # LF line endings on every OS (needed on Windows)
└── .gitignore                     # __pycache__/, *.pyc, venv/, .streamlit/, .claude/settings.local.json
```

`.streamlit/` in `.gitignore` is a leftover from v0.2.0 and harmless.

## `fetcher.py`

- `CURRENCIES = ["USD", "EUR", "JPY", "GBP"]`: the only list to edit when adding or removing a currency.
- `UPSTREAM_URL`: format string for the sbi-fx-ratekeeper raw CSVs.
- `_clean(raw_csv_text, currency)`:
  - renames upstream `DATE` / `TT BUY` / `TT SELL` to `date` / `tt_buy` / `tt_sell`
  - parses dates with `errors="coerce"` and drops unparseable rows and NaNs
  - drops rows where either rate is `<= 0` (early upstream rows stored as `0`)
  - formats dates as ISO `YYYY-MM-DD`, inserts a `currency` column, sorts by date
- `refresh(currency)`: fetches with a 30 s timeout, cleans, and writes `data/<code>.csv`. Returns `(path, row_count, latest_date)`.
- `refresh_all()`: calls `refresh` for every currency.
- `combined_csv()`: **unused**. Left over from the v0.3.0 Flask `/all.csv` endpoint. Safe to delete, or reuse if a combined `data/all.csv` is ever wanted.

Behaviour to preserve:

- **Idempotent, full-history rewrite.** Every run downloads the whole upstream history and rewrites each file from scratch. That means there's no incremental state, and any missed days backfill on the next successful run. Don't add "append only new rows" logic.
- **No HTTP status check.** `requests.get(...).text` is used directly. If upstream ever returns an error page, `_clean` will probably raise (missing columns) and the workflow fails loudly, which is the desired outcome. Keep it failing loudly rather than writing an empty CSV.

## Output CSV contract (don't break it)

Spreadsheets point at these URLs. Changing column names, order, date format or file paths breaks every consumer silently.

```
date,currency,tt_buy,tt_sell
2020-01-06,USD,71.65,72.5
```

- Columns, in this order: `date, currency, tt_buy, tt_sell`
- `date` is ISO `YYYY-MM-DD`
- `currency` is the uppercase code; file names are lowercase (`usd.csv`)
- Rates are as published, with no rounding (pandas drops trailing zeros, e.g. `72.5`)
- One file per currency under `data/`

Public URLs:

```
https://raw.githubusercontent.com/c-harsha/sbi-tt/main/data/usd.csv
https://raw.githubusercontent.com/c-harsha/sbi-tt/main/data/eur.csv
https://raw.githubusercontent.com/c-harsha/sbi-tt/main/data/jpy.csv
https://raw.githubusercontent.com/c-harsha/sbi-tt/main/data/gbp.csv
```

Renaming the repo, renaming the branch or making the repo private would break these URLs.

## Workflow (`.github/workflows/refresh.yml`)

- Triggers: `schedule` (`30 13 * * *` = 13:30 UTC = 19:00 IST), `push` to `main`, and `workflow_dispatch`. The push trigger means code changes regenerate `data/` immediately.
- In practice GitHub delays scheduled runs heavily: recent runs started between about 17:50 and 22:30 UTC. That's fine because the data is only needed by the next morning. Don't "fix" it by adding more cron entries.
- Steps: checkout → `setup-python@v5` (3.13, pip cache) → `pip install -r requirements.txt` → `python fetcher.py` → commit and push `data/` only if `git status --porcelain data/` is non-empty.
- Auth: the default `GITHUB_TOKEN` with `permissions: contents: write`. There are no secrets to manage.
- Commit author: `github-actions[bot]` (`41898282+github-actions[bot]@users.noreply.github.com`). Message: `data: refresh <UTC date>`.
- `concurrency: refresh-rates` with `cancel-in-progress: true` keeps runs from piling up.
- Bot pushes made with `GITHUB_TOKEN` don't re-trigger the `push` workflow (GitHub's built-in loop protection), so there's no infinite loop.
- GitHub auto-disables scheduled workflows after 60 days with no repo activity. The daily bot commits count as activity, so this shouldn't happen. If the data ever stops updating, check the Actions tab for a "disabled" banner first.

## Common tasks

The `git` and `gh` commands are the same in Git Bash and PowerShell, except where noted.

```bash
# Run locally (PowerShell: .\venv\Scripts\python.exe fetcher.py)
venv/Scripts/python.exe fetcher.py

# Check recent workflow runs
gh run list --limit 10

# See logs of a failed run
gh run view <run-id> --log-failed

# Trigger a refresh manually
gh workflow run refresh-rates

# Peek at the latest published values without pulling
git fetch
git show origin/main:data/usd.csv | tail -3   # PowerShell: | Select-Object -Last 3
```

**Add a currency:** append its code to `CURRENCIES` in `fetcher.py`, check that `SBI_REFERENCE_RATES_<CODE>.csv` exists upstream, then commit and push. The push trigger produces `data/<code>.csv` within a minute. Add its URL to README's table too.

**Remove a currency:** remove it from `CURRENCIES` **and** `git rm data/<code>.csv`. The fetcher never deletes files.

**Record a change:** for any code or docs change, add an entry at the top of the README changelog, move the `— current` label onto it, and bump the version in the Repo identity table above. Bot data refreshes don't get changelog entries.

## Data source

`sahilgupta/sbi-fx-ratekeeper` on GitHub is a public daily mirror of SBI TT rates going back to 2020-01-06. SBI's own pages serve only one day at a time via JavaScript, so they can't supply historical data in bulk. The mirror reproduces SBI's values verbatim.

```
https://raw.githubusercontent.com/sahilgupta/sbi-fx-ratekeeper/main/csv_files/SBI_REFERENCE_RATES_{USD|EUR|JPY|GBP}.csv
```

This is a single third-party dependency. If it stops updating, our CSVs stop updating too: the workflow still succeeds, it just reports "No changes." Symptom: the latest date in `data/usd.csv` is more than 3 to 4 days old outside a holiday stretch. There's no automatic alert for this.

## Domain notes

- TT BUY and TT SELL are tracked independently. Never collapse them to a mid rate.
- JPY is quoted **per 100 yen**, matching SBI. Don't rescale.
- SBI publishes on Indian banking days, which **include the 1st, 3rd and 5th Saturdays** of each month (2nd and 4th Saturdays are bank holidays). Sundays and bank holidays are skipped, and the CSV simply has no row for those dates. Don't fill gaps.
- Known upstream oddity: all four currencies have a row for **Sunday 2026-09-27**. It is passed through as-is. Don't special-case it unless upstream corrects it.
- Some early upstream rows are stored as `0`, and `_clean` drops them. That's why JPY has one row fewer than the others.

### Known issue: dates with two rows

As of 2026-12-22, 12 dates appear twice in every CSV because upstream recorded two rate publications that day: 2024-06-04, 2024-09-20, 2024-11-26, 2025-01-22, 2025-02-14, 2025-03-07, 2025-04-09, 2025-05-22, 2025-07-24, 2025-11-21, 2025-12-19 and 2026-07-14. So 1660 USD rows cover 1648 distinct dates.

- `_clean` drops the time of day before sorting, and `sort_values("date")` uses pandas' default sort, which is not stable. The two rows can therefore swap places between machines or runs. The values don't change, but it creates noise in `git diff` and in some bot commits.
- A spreadsheet lookup that takes the first match for one of these dates can return either rate.
- Not fixed yet. `sort_values("date", kind="stable")` would keep upstream order. Keeping only one row per date would change the published data, so ask the user before doing that.

## Dependencies

`requirements.txt` is unpinned (`pandas`, `requests`). Versions on the Linux machine (Python 3.13.5) were pandas 3.0.3, numpy 2.4.6 and requests 2.34.2. CI installs the latest on every run. If a future pandas release breaks `_clean`, pin the last good version in `requirements.txt`.

## Tests

None. To verify a change, run `fetcher.py` locally and run `git diff --stat data/`. A code-only change (no intended data change) should produce an empty diff, apart from CRLF warnings on Windows, any rates published upstream since the last bot commit, and swapped same-date rows (see "Known issue" under Domain notes). Run `git restore data/` afterwards.

## Deliberately out of scope

Averaging, charting, Excel export, email delivery, web UI, self-hosted serving and containerisation. All of these existed in v0.1.0 to v0.3.0 (`sbi_forex.py`, Streamlit app, Flask `server.py`, Dockerfile, docker-compose, GitLab CI). That code is **not** in this repo's git history: the repo was re-initialised at v0.4.0 with a single initial commit. The README changelog is the only record. Any of those features would have to be rebuilt from scratch, and doing so would contradict the project's infrastructure-free goal.
