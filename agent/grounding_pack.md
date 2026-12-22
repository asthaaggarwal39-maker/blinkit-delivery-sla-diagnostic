# Grounding pack

## Fixed project facts

1. Generated raw extract: **9,060 rows** — `outputs/fingerprint.txt`.
2. De-duplicated raw table: **9,000 rows**, after removing **60** exact duplicates — `outputs/part_a_results.txt`.
3. Data defects: **266** blank delivery times, **23** impossible delivery values and **42** impossible distance values — `outputs/part_a_results.txt`.
4. Clean analytical sample: **8,734 orders** over **28 dates** — `outputs/part_a_results.txt`.
5. Inclusive on-time rate (`delivery_min <= 10`): **77.9025%**; strict rate (`delivery_min < 10`): **65.0905%** — `outputs/part_a_results.txt`.
6. Mean delivery time: **8.7362 minutes**; median: **9.0000 minutes** — `outputs/part_a_results.txt`.
7. Three lowest cluster-band cells: Andheri | Evening (**8.2627%**), Koramangala | Evening (**30.5785%**) and Whitefield | Lunch (**51.4986%**) — `outputs/part_b_results.txt`.
8. Selected three cells contain **1,323 orders** — `outputs/part_b_results.txt`.
9. Test 1: remaining orders vs selected bottleneck orders; means **8.1374** and **12.0907** minutes, p = **0.0000** at four-decimal display; printed decision reject H0 — `outputs/part_b_results.txt`.
10. Test 2: Thane vs Powai; p = **0.2697**, fail to reject H0 — `outputs/part_b_results.txt`.
11. Final model uses **8,734** rows and has R² **0.6790** — `outputs/part_c_results.txt`.
12. Model-sized fix estimates: shorter_radius_0_5km (**9,028.5037** minutes), evening_peak_capacity (**7,017.7456**) and fruits_veg_picking (**2,960.5123**) — `outputs/part_c_results.txt`.
13. Andheri is the only flagged residual cluster (> +0.5 minutes), mean residual **+0.9345 minutes** — `outputs/part_c_results.txt`.
14. Riders per open order and evening_peak correlate at **−0.9607**; full-model riders coefficient **+0.2662** — `outputs/part_c_results.txt`.

## Decision guidelines

- Treat <= 10 as the North Star definition; show < 10 only as a stricter guardrail.
- Rank bottleneck cells by on-time percentage ascending, retaining the minimum 150-order filter.
- Treat Test 1 cautiously because the worst cells were selected after inspecting the same sample (post-selection bias).
- A non-significant Test 2 does not prove Thane and Powai are equal.
- Label minutes-saved values as model estimates, not guaranteed savings or causal effects.
- Treat Andheri residual as evidence of an omitted cluster-specific factor, not proof of a particular cause.
- Weigh severity, feasibility, service-coverage effects and guardrails; do not select solely on aggregate minutes.
- Require a randomised pilot and human operational approval before scaling.

## Guardrails

- No PII may be pasted into the assistant. Remove names, phone numbers, full addresses, payment details and identifiable order references before cloud processing.
- Do not infer or disclose real Blinkit performance from this synthetic dataset.
- Do not claim causal impact from observational regression or group comparisons.
- Do not invent unavailable measures such as rider headcount, store staffing, weather, traffic or exact queue duration.
