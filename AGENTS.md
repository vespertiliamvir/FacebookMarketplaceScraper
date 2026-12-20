# Agent Runbook — Facebook Marketplace Car Hunt Pipeline

Use this guide when a user asks you to find cars/trucks on Facebook Marketplace and generate an HTML report.

---

## Prerequisites Check (Before Running Anything)

1. Verify Python virtual environment exists and dependencies are installed (`pip install -r requirements.txt`).
2. Verify the dedicated Chrome login profile exists at `~/.facebook_scraper_master_profile`.
   - If missing or expired (Facebook redirects to login), ask the user to run `python setup_login.py` and log into their own Facebook account in the browser window that opens. Never attempt to bypass logins or CAPTCHAs.
3. Ask the user (if not already given) for:
   - **Location(s) & radius** (e.g., `"San Jose, California:60"` or `"Atlanta, Georgia:60;Chattanooga, Tennessee:40"`)
   - **Budget range** (min/max price)
   - **Target vehicles** (default reliable economy cars, reliable pickup trucks, or specific make/model)
   - **Max mileage & year range** (defaults: `max-miles 170000`, `min-year 2008`, `max-year 2024`)

---

## Step-by-Step Pipeline Commands

Store all run artifacts inside `report/data/` (gitignored).

### Step 1 — Price-Slice Search (`report/search_slices.py`)
Facebook ignores location URL parameters and caps searches at ~45–114 results. `search_slices.py` sets the account's Marketplace location via the UI dialog, scrapes narrow price slices, and restores the original location in a `finally` block.

- **General cars (reliable economy hunt):**
  ```bash
  python report/search_slices.py \
    --places "City, State:60" \
    --min 6000 --max 12000 --step 500 \
    --max-miles 170000 --min-year 2010 --max-year 2022 \
    --out report/data/scrape.csv
  ```
- **Pickup trucks only:** add `--category trucks`
- **Specific model(s):** pass `--query "Honda Civic;Toyota Corolla" --exact` (without `--exact`, Facebook mixes in unrelated makes).
- **Tip:** If a `$500` slice returns >100 cards, re-run just that range with `--ranges "8000-8499" --step 250`.

### Step 2 — Pre-Filter Shortlist (`report/shortlist.py`)
Narrows raw search cards before the slower per-listing detail pass:
```bash
python report/shortlist.py report/data/scrape.csv report/data/shortlist.csv \
  --min-price 6000 --max-price 12000 --cap 80
```
- Default keeps reliable cars (Toyota, Honda, Mazda, Scion, Pontiac Vibe, Hyundai Elantra, Lexus ES/IS, 2012+ Subaru).
- Add `--trucks` for reliable half-ton/midsize pickups.
- Add `--models "bronco|4runner|wrangler"` (regex) for custom searches.
- Keep `--cap` around `40–100` (`detail_pass.py` takes ~8–10 seconds per car).

### Step 3 — Listing & Seller Profile Pass (`report/detail_pass.py`)
Opens each shortlisted listing and its seller's Marketplace profile. Resumable: already-saved IDs are skipped.
```bash
python report/detail_pass.py report/data/shortlist.csv report/data/details.json
```
Produces `report/data/details.json` and `report/data/details.profiles.json`.

### Step 4 — Parse Into Structured CSV (`report/parse_details.py`)
```bash
python report/parse_details.py report/data/details.json report/data/parsed.csv
```
Key columns in `parsed.csv`:
`id, title, price, listed, city, miles, trans, owners, clean_title, no_damage, paid_off, seller, ratings, joined, sold_or_gone, desc, url, bait, desc_problem, vin, stars, star_count, active_listings, strengths, reviews, complaints, n_complaints`

### Step 5 — AI Pruning (`report/data/picks.json`)
Read `report/data/parsed.csv` thoroughly and write `report/data/picks.json`.

**What to filter OUT (put in `"rejected"` with a concrete reason):**
- Down-payment bait (`bait == True`, `"$X down"`, `"buy here pay here"`, `"pago inicial"`).
- `sold_or_gone == True`.
- Curbstoners / unlicensed flippers (`active_listings >= 6`, or same seller appearing on multiple listings in the CSV, or duplicate VINs).
- Serious buyer complaints in `reviews` / `complaints` (odometer rollback, hidden engine/transmission issues, title problems, bait-and-switch).
- Unstated or salvage/rebuilt title, severe admitted mechanical defects (`desc_problem`), or suspiciously cheap cars from brand-new (`2025+`) unrated profiles.
- Placeholder mileage (`1,000` or `123,456` when obviously fake) without clarification.

**What to promote to `"top"` (3–6 best cars) and `"backup"` (2–6 runner-ups):**
- Private owners (1–2 active listings, older Facebook join date, clean reviews / high star rating).
- Clean title explicitly stated, realistic mileage, honest maintenance notes.
- Fair-to-strong value for the model year, mileage, and known reliability of that exact generation/engine.

**Exact `picks.json` schema:**
```json
{
  "label": "$6–12k",
  "budget": "$6,000–$12,000",
  "search": "60 mi around Austin, TX · $6–12k · reliable daily drivers · seller reviews checked",
  "date": "2026-12-20",
  "picks": [
    {
      "id": "1234567890123456",
      "tier": "top",
      "headline": "2016 Mazda3 i Touring, 108k mi, clean title, 5.0★ (14)",
      "note": "Private owner (joined 2014, 1 active listing). Recent brakes and tires; honest minor bumper scuff noted. Strong value for mileage and condition."
    },
    {
      "id": "2345678901234567",
      "tier": "backup",
      "headline": "2014 Toyota Corolla LE, 142k mi, clean title",
      "note": "Higher miles and thin description, but solid 4.8★ seller with no complaints. Confirm maintenance history before driving out."
    }
  ],
  "rejected": [
    {
      "id": "3456789012345678",
      "reason": "Down-payment bait ($2,500 down dealer ad) disguised as a $7,500 listing."
    }
  ]
}
```

**Optional enhancements:**
- `--checks report/data/checks.json`: `{ "<listing_id>": ["Model-specific inspection item 1", "Question raised by listing/reviews"] }` — rendered as an expandable "When you go" checklist on each pick card.
- `--best-order report/data/best_order.json` (useful when combining multiple `--run` tabs): `{ "order": [{"id": "...", "why": "..."}] }`.

### Step 6 — Build Self-Contained HTML Report (`report/build_report.py`)
```bash
python report/build_report.py \
  --run report/data/scrape.csv report/data/parsed.csv report/data/picks.json \
  --out report/data/Car_Hunt.html
```
Repeat `--run SCRAPE DETAILS PICKS` to add multiple budget/model tabs into the same HTML report. Add `--checks` and `--best-order` if you created them.

---

## Notes for Maintaining Selectors
Facebook updates Marketplace markup occasionally:
- **Location label:** `LOCATION_LABEL` and `HOME` in `report/search_slices.py`.
- **Search grid cards:** `read_cards()` in `report/search_slices.py` (Facebook removed mileage from grid cards in late 2026; exact mileage is still pulled reliably in `detail_pass.py`).
- **Listing & seller text:** `parse_listing()` and `parse_profile()` in `report/parse_details.py`.
