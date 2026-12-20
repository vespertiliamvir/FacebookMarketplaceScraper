# Facebook Marketplace Car Hunt Scraper

Scrape Facebook Marketplace vehicles in narrow price slices, re-read every promising listing and seller profile (star rating, active listings, buyer complaints), let an AI prune scams/flippers/junk, and generate a **single self-contained HTML report** with embedded photos and a printable viewing checklist.

---

## How the Pipeline Works

Facebook limits vehicle searches to ~45–114 results and hides real mileage, title status, and seller reviews until you open each listing and seller profile. This pipeline works around that in 6 steps:

1. **Slice Search (`report/search_slices.py`)** — Searches Marketplace in narrow price slices (e.g. `$250`–`$500` steps) across one or more cities/radii, restoring your Facebook location when done.
2. **Shortlist Filter (`report/shortlist.py`)** — Filters down to reliable models (or `--trucks` / custom `--models` regex) and drops obvious salvage, rebuilt, not-running, and financing-bait wording.
3. **Detail + Seller Pass (`report/detail_pass.py`)** — Opens each shortlisted listing page (for real mileage, title status, owners, full description) and each seller's Marketplace profile (star rating, active listing count, buyer reviews). Resumable if interrupted.
4. **Parse & Flag (`report/parse_details.py`)** — Extracts structured fields into `parsed.csv` and flags down-payment bait, VIN duplicates, complaint keywords in reviews, and admitted mechanical issues.
5. **AI Pruning (`picks.json`)** — An AI reads `parsed.csv` (typically only 20–100 KB), filters out curbstoners/flippers/red flags, ranks the best `top` and `backup` cars with plain-English notes, and explains each rejection. *(Note: Edmunds automated price lookups are disabled because Edmunds blocks scrapers; AI market judgment replaces it.)*
6. **HTML Report (`report/build_report.py`)** — Downloads and embeds listing photos (so they never expire) into one standalone `.html` file you can open in any browser or send to a friend.

---

## First-Time Setup (5 Minutes)

**Requirements:** Python 3.10+ and Google Chrome installed.

```bash
git clone -b revamp-2026 https://github.com/vespertiliamvir/FacebookMarketplaceScraper.git
cd FacebookMarketplaceScraper

python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# macOS / Linux:
# source .venv/bin/activate

pip install -r requirements.txt
```

### Log Into Facebook Once
```bash
python setup_login.py
```
This opens a dedicated Chrome profile (`~/.facebook_scraper_master_profile` — separate from your regular Chrome). Log into your Facebook account, pass any 2FA, wait for the feed to load, then press **Enter** in the terminal.

---

## Two Ways to Run a Car Hunt

### Option A: Let an AI Coding Agent Run Everything (Easiest)
Open Claude Code, Codex, Antigravity, Cursor, or Gemini CLI inside this folder and say:

> *"Find me reliable daily drivers under 160,000 miles within **60 miles of Austin, Texas**, budget **$6,000–$12,000**, and build the HTML report in `report/data/Car_Hunt.html`."*

*(Most AI coding agents auto-load `AGENTS.md` / `CLAUDE.md` / `GEMINI.md` automatically. If yours doesn't, add "Read `AGENTS.md` first.")*

The agent will run the scraper scripts, read `parsed.csv`, generate `picks.json` (and optional per-car `checks.json`), and build the final `.html` file for you.

---

### Option B: Run Manually + Free Web AI Chat ($0)
If you don't use a CLI coding agent, run 4 short commands and drop the CSV into free **Gemini**, **ChatGPT**, or **Claude** in your browser:

```bash
# 1. Scrape narrow price slices (adjust city, radius, min/max price, year)
python report/search_slices.py --places "Austin, Texas:60" --min 6000 --max 10000 --step 500 --max-miles 170000 --min-year 2010 --max-year 2021 --out report/data/scrape.csv

# 2. Filter to reliable models (add --trucks for pickups, or --models "bronco|wrangler" for specific models)
python report/shortlist.py report/data/scrape.csv report/data/shortlist.csv --min-price 6000 --max-price 10000 --cap 80

# 3. Re-read each shortlisted listing + seller profile (takes ~8–10 sec per car, resumable)
python report/detail_pass.py report/data/shortlist.csv report/data/details.json

# 4. Parse into a clean CSV
python report/parse_details.py report/data/details.json report/data/parsed.csv
```

**5. Prune with free AI:**
Open `AI_PRUNE_PROMPT.md`, paste the prompt into Gemini / ChatGPT / Claude along with `report/data/parsed.csv`, and save the AI's JSON output to `report/data/picks.json`.

**6. Build the HTML report:**
```bash
python report/build_report.py --run report/data/scrape.csv report/data/parsed.csv report/data/picks.json --out report/data/Car_Hunt.html
```
Open `report/data/Car_Hunt.html` in your browser!

---

## Project Layout

```text
├── setup_login.py          # One-time Facebook login into dedicated Chrome profile
├── requirements.txt        # Python dependencies (Selenium, pandas, Pillow, etc.)
├── AGENTS.md               # Auto-loaded runbook for AI coding agents (Codex, Cursor, etc.)
├── CLAUDE.md / GEMINI.md   # Auto-load pointers to AGENTS.md for Claude Code & Gemini/Antigravity
├── AI_PRUNE_PROMPT.md      # Copy-paste prompt for free web AI chats
├── report/
│   ├── search_slices.py    # Price-slice Marketplace scraper
│   ├── shortlist.py        # Reliable-model / truck / custom-regex pre-filter
│   ├── detail_pass.py      # Listing page + seller profile/review scraper
│   ├── parse_details.py    # Regex parser + bait/complaint/VIN detector
│   └── build_report.py     # Self-contained HTML report generator
└── scraper/                # Legacy interactive scraper modules (main.py)
```

---

## Troubleshooting

- **Login wall or expired session:** Re-run `python setup_login.py` and log in again.
- **`location label not found`:** Facebook periodically tweaks Marketplace's location header DOM. Check `LOCATION_LABEL` and `HOME` in `report/search_slices.py`.
- **Specific model search returning unrelated cars:** Pass `--exact` with `--query` (e.g., `--query "Toyota Tacoma" --exact`) or use `--category trucks` for pickups.
- **Keep scraped data private:** `report/data/` is gitignored so seller names, reviews, and photos stay strictly on your machine.

---

## Disclaimer
Personal use only. Respect Facebook's Terms of Service, keep scrape rates reasonable, and always verify vehicle title, VIN, and condition with an independent pre-purchase inspection.
