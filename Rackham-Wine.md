# Rackham Wine

`Rackham_Wine/rackham_wine.py` is a headless price monitor for Wine at Rackham's Peak in *Elite: Dangerous*. It scrapes the current sell price from [inara.cz](https://inara.cz), compares it against a configurable threshold, fires a Discord webhook notification the first time the price exceeds that threshold, and resets notification state when the price drops back. A rolling 365-day price history is maintained in a local JSON file.

`Rackham_Wine/wrapper_rackham_wine.sh` is a companion Bash wrapper for running the Python script as a scheduled cron job on a headless Linux host. It uses `xvfb-run` to provide a virtual framebuffer for Selenium's Chrome driver.

---

## Requirements

**Platform:** Linux (designed and tested for cron on a headless Linux host). The Python script will run on any OS with Chrome + chromedriver installed, but the wrapper is Linux-only.

**System packages:**

```bash
# Debian/Ubuntu
sudo apt install chromium-browser chromium-chromedriver xvfb
```

**Python 3.9+:**

```
pip install selenium requests python-dotenv
```

Selenium 4.x is expected (the script uses `webdriver.Chrome` with `Service` constructor, which is the Selenium 4 pattern).

---

## Configuration

All secrets and tuneable values are loaded from a `.env` file in the `Rackham_Wine/` directory. Create it before running:

```
RACKHAM_WEBHOOK=https://discord.com/api/webhooks/<id>/<token>
```

| Variable | Required | Description |
|---|---|---|
| `RACKHAM_WEBHOOK` | Yes | Full Discord webhook URL. The script silently skips Discord notification if this is unset. |

The following values are hardcoded constants at the top of `rackham_wine.py` — edit them directly:

| Constant | Default | Description |
|---|---|---|
| `PRICE_THRESHOLD` | `250000` | Price in credits above which a notification is fired. |
| `INARA_URL` | `https://inara.cz/elite/station-market/230278/` | The inara.cz station market page to scrape. The station ID `230278` corresponds to Rackham's Peak. |
| `CHROMEDRIVER_PATH` | `/usr/bin/chromedriver` | Absolute path to the chromedriver binary. |
| `PRICE_FILE` | `/home/quadstronaut/cron_files/rackham_wine/wine_price_history.json` | **Must be updated** — this path is specific to the original author's machine. Change it to match your deployment. |

---

## Wrapper configuration

`wrapper_rackham_wine.sh` contains placeholder paths that **must be updated** before use:

```bash
SCRIPT_DIR="/foo/bar/cron_files/rackham_wine"   # <-- change to your actual path
```

The `HOME` export and `cd` call both reference `SCRIPT_DIR`, so updating that one variable is sufficient.

The wrapper does not activate a Python virtual environment — it calls `/usr/bin/python3` directly. If your dependencies are installed in a venv, add an `activate` call before the `xvfb-run` line.

---

## Usage

### Run manually

```bash
cd /path/to/Rackham_Wine
python rackham_wine.py
```

The script prints the fetched price, whether it crossed the threshold, and whether a Discord notification was sent.

### Run via cron

Add to crontab (`crontab -e`):

```
*/15 * * * * /path/to/wrapper_rackham_wine.sh
```

This runs every 15 minutes. Adjust the schedule to match your needs and to avoid hitting inara.cz at unreasonable frequency — please scrape responsibly.

Log output goes to `crontab.log` in the script directory (as configured in the wrapper).

---

## How it works

1. Loads `RACKHAM_WEBHOOK` from `.env`.
2. Launches a headless Chrome instance via Selenium, navigates to `INARA_URL`, and locates the Wine row by XPath (`//a[text()='Wine']/ancestor::tr`). The sell price is read from the `data-order` attribute of the second `<td>` cell.
3. Reads `wine_price_history.json`. Handles migration from the old single-record format (`wine_price` key) to the current list-based format (`history` list + `notified_over_250k` flag) automatically.
4. If the current price exceeds `PRICE_THRESHOLD` and `notified_over_250k` is `False`: sends the Discord notification and sets `notified_over_250k = True`.
5. If the price is at or below the threshold: resets `notified_over_250k = False` (re-arms the alert for the next spike).
6. If the price is above the threshold but `notified_over_250k` is already `True`: does nothing (no duplicate alerts).
7. Always appends the current price to the history list and prunes entries older than 365 days, then writes the updated JSON.

The profit estimate in the Discord message is `current_price * 60000` (credits) — this constant is baked into the message string in `main()`.

---

## Files written

| File | Description |
|---|---|
| `wine_price_history.json` | Rolling 365-day price log + notification state. Path set by `PRICE_FILE` constant. |
| `crontab.log` | Redirected stdout/stderr from the wrapper. Grows unbounded — rotate it manually or add logrotate config. |

---

## Troubleshooting

**"WEBHOOK_URL not found. Cannot send message to Discord."**
The `RACKHAM_WEBHOOK` variable is missing from your `.env` file, or the `.env` file is not in the working directory when the script runs. When using cron, the wrapper `cd`s to `SCRIPT_DIR` before running Python, so the `.env` file must be in that directory.

**"The expected 'Wine' row or price element was not found on the page."**
inara.cz changed its page structure, or the XPath is wrong for the current version of the station market page. Open the URL in a browser, inspect the Wine row, and update the XPath in `get_current_price()`.

**"An error occurred while fetching the price: ..."**
Common causes: Chrome or chromedriver not installed, version mismatch between Chrome and chromedriver, or `CHROMEDRIVER_PATH` pointing to the wrong location. Run `chromedriver --version` and `google-chrome --version` (or `chromium-browser --version`) and ensure they match.

**Cron runs but nothing happens / log is empty**
Check that `SCRIPT_DIR` in the wrapper is correct and the `cd` succeeds. A failed `cd` causes the wrapper to exit 1 immediately. Check cron's own mail spool or system journal for errors.

**"Error reading from file" / JSON decode error on `wine_price_history.json`**
The file may be corrupted by a mid-write crash. Delete it — the script creates a fresh empty history on the next run.

**Duplicate alerts**
The `notified_over_250k` flag in `wine_price_history.json` prevents duplicates. If you are seeing duplicates, the JSON file may not be writable, or two instances of the script are running simultaneously against the same file.

---

## Notes on responsible use

inara.cz is a community-maintained resource. The scraper fetches a single page per run. Do not set the cron schedule to run more frequently than once every few minutes. The site has no public API for this data, so be a good citizen with request rate.
