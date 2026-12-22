# Executive memo

**To:** Regional Operations Director  
**Subject:** Four-week synthetic delivery SLA diagnostic

**Problem.** The decision is where to intervene first to protect the 10-minute promise across Mumbai and Bengaluru. In this synthetic sample, **77.9025%** of **8,734** clean orders met the inclusive `<= 10` minute SLA. The weakest cells are Andheri | Evening in Mumbai (**8.2627%**), Koramangala | Evening in Bengaluru (**30.5785%**) and Whitefield | Lunch in Bengaluru (**51.4986%**).

**Challenge.** The raw extract contained **60** duplicate rows, **266** blank delivery times, **23** impossible delivery values and **42** impossible distances. Duplicates were removed, impossible values replaced with valid-column medians and blank outcomes excluded. The selected-cell comparison prints p = **0.0000** to four decimals, but cells were selected after inspecting the same sample; this post-selection test is not confirmatory. Regression is observational; **cause unknown**.

**Resolution.** Pilot added evening-peak capacity first in Andheri and Koramangala: the final model estimates **7,017.7456 minutes** saved across the sample. The 0.5 km shorter-radius estimate is larger (**9,028.5037 minutes**) but should be assessed second because it may reduce service coverage. The fruits-and-vegetables picking estimate is **2,960.5123 minutes**. Andheri's **+0.9345-minute** mean residual signals an unexplained local pattern, not a proven cause. Randomise eligible store-evening blocks to current-capacity control versus added-capacity test; measure mean delivery time and protect inclusive/strict on-time and missingness guardrails. The Operations Analytics Lead owns pre-registration and the power calculation by **15 January 2027**; the City Operations Manager owns pilot execution. Scale only if the randomised test shows improvement without harming guardrails.
