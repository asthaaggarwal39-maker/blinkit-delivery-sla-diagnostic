# Project build and validation status

## What has been run locally

The deterministic generator and all three analysis scripts were executed successfully in this order:

```bash
python3 generate_data.py
python3 code/part_a.py
python3 code/part_b.py
python3 code/part_c.py
```

The generator reproduced the required fingerprint:
- orders_raw.csv rows = 9060
- sum of items = 37016
- sum of store_id = 59229

## Reproduced headline outputs

Part A:
- Raw rows: 9,060; exact duplicates removed: 60; rows after deduplication: 9,000.
- Blank delivery times: 266; impossible delivery values: 23; impossible distances: 42.
- Clean rows: 8,734 across 28 dates.
- Inclusive on-time rate (delivery_min <= 10): 77.9025%; strict rate (< 10): 65.0905%.
- Mean delivery time: 8.7362 minutes; median: 9.0000 minutes.

Part B:
- Andheri | Evening: 8.2627%.
- Koramangala | Evening: 30.5785%.
- Whitefield | Lunch: 51.4986%.
- Fourth-lowest cell, Powai | Evening: 70.1717%.
- Test 1: p-value prints as 0.0000 at four decimals; reject H0 at alpha 0.05, with post-selection bias caveat.
- Test 2 (Thane versus Powai): p = 0.2697; fail to reject H0.

Part C:
- Full-model R²: 0.6792; final-model R²: 0.6790; n = 8,734.
- Rider-per-open-order / evening-peak correlation: -0.9607.
- Estimated minutes-saved ranking: shorter radius by 0.5 km, 9,028.5037; evening capacity, 7,017.7456; fruits-and-vegetables picking, 2,960.5123.
- Andheri is the only cluster flagged above +0.5 minutes mean residual: +0.9345.

## Important scope and submission status

These figures are from a deterministic **synthetic** dataset and are not actual Blinkit operating results. The analysis outputs and written Part A-C drafts were locally regenerated and checked against the scripts.

**This repository does not yet contain the full project file tree.** The README is committed; this status note records the local validation. The source scripts, generated outputs and supporting documentation still need to be committed as individual repository files.

**Part D is not complete:** the brief requires two real runs in separate fresh free-tier assistant chats, with exact prompts and verbatim replies, followed by a verification log based on the guided reply. Those interactions cannot be truthfully fabricated. The existing agent files are templates/specification material, not evidence that those two runs occurred.

Do not submit this repository as a completed 100-mark Decision Pack until the full file tree is committed and Part D's two runs and verification log are genuinely completed.
