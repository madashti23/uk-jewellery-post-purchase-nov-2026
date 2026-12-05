# UK Jewellery Post-Purchase CX Study — Summary Dataset (November 2026)

**Canonical study & full analysis:** [https://rewuu.com/blog/uk-jewellery-nov-2026](https://rewuu.com/blog/uk-jewellery-nov-2026)  
**License:** Creative Commons Attribution 4.0 International (CC BY 4.0)  
**Study edition:** Updated 5 December 2026 (November 2026 review window: 1–30 November 2026 UTC)

## Overview

This public, anonymised summary dataset accompanies the [Rewuu UK Jewellery Post-Purchase CX Study (November 2026)](https://rewuu.com/blog/uk-jewellery-nov-2026). It aggregates **9,518** publicly visible Trustpilot reviews published between **1 and 30 November 2026 (UTC)** across **8 named UK jewellery chains** (**8,145** reviews) and **13 independent UK jewellery stores** with 30+ November reviews each (**1,373** reviews).

**Privacy & anonymisation:** Only aggregated summary counts, percentages, and store-level star scores are included—no raw Trustpilot review text, reviewer names, review URLs, or timestamps are present anywhere in this package. Named store figures cover only the 8 UK chains and the Top 5 ranked UK independents; the remaining 8 independent stores are combined into a single anonymised row.

---

## Key Findings (5 December 2026 Study)

- **Total base:** **9,518** November 2026 public Trustpilot reviews (**8,145** across 8 UK chains; **1,373** across 13 independent UK stores).
- **Retailer fault dominates 1–2 ★ reviews:** **92.0%** of chain 1–2 ★ reviews (900 of 978) and **96.7%** (97% rounded) of independent 1–2 ★ reviews (89 of 92) stem from retailer-caused faults rather than pure courier failures.
- **Arrival & support issues lead early complaints:** **43.0%** of chain 1–2 ★ reviews (421 of 978) and **48.9%** (49% rounded) of independent 1–2 ★ reviews (45 of 92) involve arrival, checkout, wrong/missing items, or unreachable support.
- **The 3–4 ★ blind spot:** **31.1%** (31% rounded) of all 1–4 ★ chain retailer faults (406 of 1,306) and **36.4%** (36% rounded) of all 1–4 ★ independent retailer faults (51 of 140) appear inside 3–4 ★ reviews rather than 1–2 ★ reviews.
- **Chain reply cliff above 2 ★:** Chain public reply rates drop sharply from **92.3%** (92% rounded) on 1–2 ★ reviews to **37.2%** (37% rounded) on 3 ★ reviews and **31.0%** (31% rounded) on 4 ★ reviews, whereas independent stores reply to **75.0%** of 1–2 ★, **95.0%** of 3 ★, and **84.2%** of 4 ★ reviews.
- **Gift packaging drives chain 3–4 ★ flaws:** **41.6%** (42% rounded) of chain 3–4 ★ reviews citing a flaw (186 of 447) involve gift packaging and presentation (such as missing boxes or multiple gifts packed into one box).
- **Missing order context in independent replies:** **20.3%** (20% rounded, 1 in 5) of independent 1–2 ★ public replies (14 of 69) ask the customer for a missing order number, compared with **1.8%** (16 of 903) for chains.
- **Top 5 vs. other 8 independents:** The Top 5 ranked UK independents total **386** November reviews with **7** 1–2 ★ reviews (**1.8%**), compared with **987** November reviews and **85** 1–2 ★ reviews (**8.6%**) across the other 8 anonymised independents.

---

## Date Window & Methodology

- **Review window:** 1–30 November 2026 (UTC). Public Trustpilot profiles were recorded between 3 and 5 December 2026.
- **Inclusion criteria:** Every publicly visible 1 ★, 2 ★, 3 ★, and 4 ★ review published in November 2026 (UTC), alongside full November 1–5 ★ review totals, across 21 UK jewellery profiles with at least 30 November reviews (8 named chains = 8,145 reviews; 13 independent stores = 1,373 reviews). Independent stores with fewer than 30 November reviews were excluded.
- **Definition of "Retailer Fault":** Applied identically to both chains and independents: a 1–4 ★ review citing a flaw is counted as a **retailer fault** unless it describes *only* a pure courier or lost-parcel failure with no product, checkout, packaging, policy, or support fault by the store. Among the 8 chains' 1–2 ★ reviews, 76 pure courier failures and 2 positive-text star-score errors were excluded (leaving 900 of 978). Among the 13 independents' 1–2 ★ reviews, 3 pure courier failures were excluded (leaving 89 of 92).

---

## Data Dictionary

This package is structured as a recurring monthly time-series benchmark: future monthly releases will append rows to these tables using the same schema, keyed by `month` (`YYYY-MM`).

### 1. `uk_jewellery_chains_nov_2026.csv`
One row per named UK chain (8 rows) plus one `All 8 Chains (Total)` summary row per month.

| Column | Description |
|---|---|
| `month` | Reporting month in `YYYY-MM` format (e.g., `2026-11`). |
| `brand` | Name of the UK jewellery chain, or `All 8 Chains (Total)`. |
| `segment` | Retail positioning / segment description. |
| `nov_reviews` | Total publicly visible November 2026 Trustpilot reviews (1–5 ★). |
| `share_1_2_star_pct` | Percentage of all November 2026 reviews that are 1–2 ★ (`1–2 ★ count / nov_reviews * 100`). |
| `retailer_fault_1_2_star_pct` | Percentage of 1–2 ★ reviews classified as retailer faults (excluding pure courier failures and star-score errors). |
| `arrival_support_1_2_star_pct` | Percentage of 1–2 ★ reviews in the "Arrival & support issues" category. |
| `reply_rate_1_2_star_pct` | Percentage of 1–2 ★ reviews with a public brand reply. |
| `reply_rate_3_star_pct` | Percentage of 3 ★ reviews with a public brand reply. |
| `reply_rate_4_star_pct` | Percentage of 4 ★ reviews with a public brand reply. |
| `retailer_fault_1_4_star_pct` | Percentage of all November 2026 reviews (`nov_reviews`) that contain a 1–4 ★ retailer fault. |
| `source_url` | Canonical study URL (`https://rewuu.com/blog/uk-jewellery-nov-2026`). |

### 2. `uk_jewellery_independents_summary_nov_2026.csv`
Five rows for the named Top 5 ranked UK independents, plus aggregated rows for `Top 5 Independents (Combined)`, `Other 8 Independents (Anonymised)`, and `All 13 Independents (Total)` per month.

| Column | Description |
|---|---|
| `month` | Reporting month in `YYYY-MM` format (e.g., `2026-11`). |
| `rank` | Rank among the 13 independent stores (`1`–`5`), or group label (`Top 5`, `6-13`, `All 13`). |
| `store_or_group` | Store name (for Top 5 only) or anonymised group name. |
| `nov_reviews` | Total publicly visible November 2026 Trustpilot reviews (1–5 ★). |
| `negatives_1_2_star` | Count of November 2026 1–2 ★ reviews. |
| `share_1_2_star_pct` | Percentage of November 2026 reviews that are 1–2 ★ (`negatives_1_2_star / nov_reviews * 100`). |
| `trustpilot_score` | Overall public Trustpilot star score (out of 5.0) at capture for the named Top 5 stores; blank for combined groups. |
| `source_url` | Canonical study URL (`https://rewuu.com/blog/uk-jewellery-nov-2026`). |

### 3. `uk_jewellery_benchmark_findings_nov_2026.csv`
Compact long-form table of headline benchmark metrics comparing UK chains and independents.

| Column | Description |
|---|---|
| `month` | Reporting month in `YYYY-MM` format (e.g., `2026-11`). |
| `metric` | Machine-readable metric identifier. |
| `group` | Retailer cohort (`All 21 UK Retailers`, `UK Chains (8)`, or `UK Independents (13)`). |
| `value` | Numeric metric value. |
| `unit` | Unit of measurement (e.g., `reviews`, `pct_of_1_2_star_reviews`, `pct_of_1_4_star_retailer_faults`). |
| `notes` | Exact numerator/denominator and context for the metric. |
| `source_url` | Canonical study URL (`https://rewuu.com/blog/uk-jewellery-nov-2026`). |

---

## Citation

If you use this dataset in articles, reports, or benchmarks, please attribute **Rewuu** and link to the canonical study URL:

### Markdown
```markdown
Source: [Rewuu UK Jewellery Post-Purchase CX Study (November 2026)](https://rewuu.com/blog/uk-jewellery-nov-2026), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
```

### HTML
```html
Source: <a href="https://rewuu.com/blog/uk-jewellery-nov-2026">Rewuu UK Jewellery Post-Purchase CX Study (November 2026)</a>, licensed under <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.
```

### BibTeX
```bibtex
@misc{rewuu_uk_jewellery_nov_2026,
  author       = {Rewuu},
  title        = {UK Jewellery Post-Purchase CX Study (November 2026): Summary Dataset},
  year         = {2026},
  month        = dec,
  howpublished = {\url{https://rewuu.com/blog/uk-jewellery-nov-2026}},
  note         = {9,518 public November 2026 Trustpilot reviews across 8 UK chains and 13 UK independents. Licensed under CC BY 4.0.}
}
```

---

## License Scope, Non-Affiliation & Contact

- **License scope:** The [CC BY 4.0](LICENSE) license covers Rewuu's aggregated summary dataset, methodology, and analysis only—not Trustpilot's underlying reviews—and does not imply Trustpilot endorsement.
- **Non-affiliation:** This dataset is independent research published by **Rewuu** based on publicly visible Trustpilot profiles recorded between 3 and 5 December 2026. Rewuu is not affiliated with, endorsed by, or sponsored by Trustpilot or any named retailer in this study.
- **Corrections & contact:** For corrections, methodology questions, or updates, please contact **hello@rewuu.com**.
