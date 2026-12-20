# AI Pruning Prompt (For Free Web Chats: Gemini / ChatGPT / Claude)

After running `search_slices.py`, `shortlist.py`, `detail_pass.py`, and `parse_details.py`, attach **`report/data/parsed.csv`** to any AI chat and paste the prompt below.

Save the AI's JSON response as **`report/data/picks.json`**, then run:
```bash
python report/build_report.py --run report/data/scrape.csv report/data/parsed.csv report/data/picks.json --out report/data/Car_Hunt.html
```

---

## Copy-Paste Prompt

```text
You are helping me buy a used vehicle from Facebook Marketplace. I have attached `parsed.csv`, which contains scraped vehicle listings plus each seller's Marketplace profile ratings, active listing counts, and buyer reviews.

My search details:
- Location: [YOUR CITY & RADIUS, e.g. Austin, TX (60 mi)]
- Budget: [YOUR BUDGET, e.g. $6,000–$12,000]
- What I want: [e.g. reliable daily driver / pickup truck / specific model]
- Date: [TODAY'S DATE, YYYY-MM-DD]

Please analyze EVERY row in `parsed.csv` and return ONLY valid JSON matching the exact schema below (no markdown commentary outside the JSON block).

Rules for your analysis:
1. REJECT listings (put in "rejected" with a clear 1-sentence reason) if:
   - `bait` is True or description mentions down payment / buy-here-pay-here / financing-only pricing.
   - `sold_or_gone` is True.
   - Seller looks like a flipper/curbstoner (`active_listings` >= 6, same seller has multiple cars, or duplicate VIN).
   - `complaints` / `reviews` show red flags (lied about mileage/condition, engine/transmission issues, title issues, shady dealer).
   - Salvage/rebuilt/missing title, admitted serious mechanical problems (`desc_problem`), or suspiciously underpriced from a brand-new unrated profile.
2. PICK the best 3–6 cars as `"tier": "top"` and 2–6 solid runner-ups as `"tier": "backup"`.
   - Favor private owners (low active listings, established Facebook join year, good star rating, no complaints), explicit clean title, realistic mileage, and strong reliability for that exact model year/generation.
   - In `"note"`, summarize why it stands out AND any caveats/questions to verify before driving out.
3. Use exact string listing IDs from the `id` column. Do not invent IDs or details not present in the CSV.

Required JSON schema:
{
  "label": "[Short tab title, e.g. $6–12k]",
  "budget": "[Budget string, e.g. $6,000–$12,000]",
  "search": "[1-line summary of city, radius, budget, and vehicle type]",
  "date": "[YYYY-MM-DD]",
  "picks": [
    {
      "id": "1234567890123456",
      "tier": "top",
      "headline": "YYYY Make Model Trim, XXk mi, clean title, 5.0★ (12)",
      "note": "2–3 concise sentences on why this is a strong pick, seller trustworthiness, and anything to double-check."
    }
  ],
  "rejected": [
    {
      "id": "9876543210987654",
      "reason": "1 concise sentence explaining why this listing was rejected."
    }
  ]
}
```
