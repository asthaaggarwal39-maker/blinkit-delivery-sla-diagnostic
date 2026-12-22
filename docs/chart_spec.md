# Chart specification

All values are from committed synthetic project outputs.

## Chart 1 — SLA by cluster and order-time band
- **Question:** Where does the 10-minute promise break, and is weakness concentrated in cluster-hour combinations?
- **Type and rule:** Sorted horizontal bar chart; categorical comparison.
- **Axes:** y = cluster | band; x = on_time_pct (% of orders delivered in <= 10 minutes). Show order count in labels/tooltips.
- **Baseline / lie factor:** Start at zero. A truncated axis exaggerates differences; zero keeps bar lengths proportional. A lie factor > 1 means the visual exaggerates the underlying difference.
- **Colour:** Colour-blind-friendly sequential single-hue palette; increase saturation to emphasise worse on-time performance; no rainbow.
- **Table:** `outputs/part_b_cell_table.csv`, all 24 cells with >=150 orders. Worst three: Andheri | Evening 8.2627% (472); Koramangala | Evening 30.5785% (484); Whitefield | Lunch 51.4986% (367).

## Chart 2 — Delivery-time model coefficients
- **Question:** How are final-model predictors associated with delivery minutes?
- **Type and rule:** Horizontal coefficient plot with zero reference line; relationship/effect-size comparison.
- **Axes:** y = model term; x = OLS coefficient in delivery minutes per one-unit change (items per item; distance per km; binary indicators as 0-to-1 contrasts).
- **Baseline / lie factor:** Include zero and positive/negative values; do not truncate around positive coefficients. Zero is the no-association reference.
- **Colour:** Colour-blind-friendly diverging palette centred on zero; hue for direction, saturation for magnitude; no rainbow.
- **Table:** `outputs/part_c_regression.csv`: items 0.3472; distance_km 2.0674; evening_peak 2.5454; fruits_veg 1.5656 minutes. Standard errors and p-values are in the CSV.

## Chart 3 — Estimated minutes saved by candidate fix
- **Question:** Which candidate intervention has the largest model-sized opportunity?
- **Type and rule:** Sorted horizontal bar chart; comparison of three estimates.
- **Axes:** y = fix name; x = estimated minutes saved over the four-week sample (minutes).
- **Baseline / lie factor:** Start at zero; non-zero baseline exaggerates ranking gaps. These are estimates, not realised savings.
- **Colour:** Colour-blind-friendly sequential hue with saturation increasing with estimate; no rainbow or implication of causal certainty.
- **Table:** `outputs/part_c_results.txt`.

| Candidate fix | Estimated minutes saved |
|---|---:|
| shorter_radius_0_5km | 9,028.5037 |
| evening_peak_capacity | 7,017.7456 |
| fruits_veg_picking | 2,960.5123 |

## Dashboard layout and interaction
Use a tiled dashboard: Chart 1 spans the top row; Charts 2 and 3 sit side by side below. Chart 1 is the primary filter, with cluster and band selections highlighting relevant supporting context. Include city (Mumbai/Bengaluru), cluster and time-band filters and a visible four-week date range. Label Chart 2 as observational association and Chart 3 as full-sample model estimates, not realised savings. A city filter does not establish a city-wide SLA ranking.
