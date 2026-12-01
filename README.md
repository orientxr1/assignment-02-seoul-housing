# Population Change, Ageing, Youth Migration and Apartment Markets in Seoul, 2020–2024

A district-level panel analysis of Seoul's 25 districts, asking how demographic change lines up with
apartment prices and recorded transaction volume.

**Status:** completed · **Authors:** CUI YI and LI ZHI (Class D, Pair 06) · **Course:** CISC7204 Data Science, University of Macau
**Assignment 02** (paired project proposal, Pair 06 — analysis notebook, published as submitted)

---

## Research question

Across Seoul's 25 districts from 2020 to 2024, how are **population change**, **ageing**, and **youth net
migration** associated with:

1. **median apartment price per square metre**, and
2. **annual transaction count**?

The design is deliberately descriptive. With 125 district-year observations built from 25 districts
observed five times, the point is to measure the strength and direction of association honestly, not to
claim that demographic change *causes* prices to move.

---

## Dataset and usage permissions

| Item | Detail |
|---|---|
| Housing transactions | `train.parquet` — 233,565 Seoul apartment transactions, 2020–2024, with district code, deal year, deal amount, exclusive area |
| Demographic panel | `mois_components_yearly.parquet` — 3,435 rows (229 regions × 15 years), incl. 5-year population CAGR, ageing ratio, youth net migration, density |
| Boundary file | `sigungu_2025_keis229_simplified.geojson` — 229 district boundaries (2025 basis, simplified) |
| Designation list | `depopulation_areas_89.parquet` — the 89 areas designated in 2021 by the Ministry of the Interior and Safety |
| Original sources | KOSIS resident-registration population; MOIS published indicators; public statistical boundary data; Korean real-estate transaction data (Kaggle) |
| Nature of the demographic panel | An **educational reconstruction** of KOSIS/MOIS domains — proxy inputs and weights, not the unpublished official regional scores |
| Personal data | **None.** District-level aggregates only — no addresses, names, or unit-level records |
| Terms of use | Follows the terms of each providing agency (KOSIS, MOIS, Kaggle dataset licence); attribution is given in `datasets/README.md` |

The four files the notebook actually reads are committed so the analysis is reproducible offline.
Prices are in units of **KRW 10,000**; price per square metre makes differently sized homes comparable.

---

## Methods and tools

**Stack:** Python 3 · pandas · pyarrow · geopandas · matplotlib · seaborn · scipy

**Design decisions that matter:**

- **Median, not mean, price per m².** A handful of luxury transactions would drag a district mean upward;
  the median describes the typical trade.
- **A checked crosswalk.** Housing files carry 5-digit district codes, the demographic panel carries
  province–district names, so both are harmonised to a shared `key`. The merge asserts a **100 % match
  rate (125/125 rows, 25 districts)** instead of silently dropping rows.
- **Three views of the same correlation.** Pooled district-years, year-demeaned district-years (removes
  city-wide annual shocks), and district means (each district counted once). A finding that survives all
  three is not an artefact of one summarisation choice.
- **No p-values.** The same 25 districts recur five times, so 125 points are not 125 independent
  observations. Rank correlations are reported as effect sizes; significance tests would overstate
  precision.
- **CRS validation before mapping.** The GeoJSON declares EPSG:4326 but carries metre-like coordinates;
  the bounds are tested and the layer reinterpreted as EPSG:5179 before reprojection.

---

## Key findings

Spearman rank correlation, pooled district-years (n = 125):

| Predictor | Median price per m² | Transaction count |
|---|---|---|
| 5-year population CAGR | +0.193 | +0.040 |
| **Ageing ratio** | **−0.437** | **−0.340** |
| Youth net migration (per 1,000) | +0.108 | −0.222 |

1. **Ageing is the only indicator with a clear, consistent association** — and it strengthens once
   city-wide annual shocks are removed: **−0.672** with price (year-demeaned and district means alike)
   and **−0.486 / −0.496** with transaction count. Older districts are cheaper per square metre *and*
   trade less.
2. **Population growth barely moves prices (+0.193).** Districts that grew faster were not meaningfully
   more expensive, and growth has essentially no relationship with transaction volume (+0.040).
3. **Youth net migration does not show the expected positive link to market activity.** Its association
   with price is weak (+0.108) and with transaction count it is *negative* (−0.222, strengthening to
   −0.345 across district means). Plausible reading: young in-movers rent, and the districts that attract
   them are not the high-turnover ones — a hypothesis this dataset cannot test.
4. **A negative result that matters:** Seoul contains **0 of the 89 designated depopulation areas**, so
   any "designated vs non-designated" comparison inside Seoul is undefined. The notebook checks this
   before building the comparison rather than reporting an empty group as a finding.

---

## Limitation

**All of this is association, and the panel is dependent by construction.** 125 district-years are 25
districts seen five times; year-demeaning removes additive annual shocks but does not model
within-district dependence, and no confounder is controlled — income, interest rates, transport links,
housing supply, building quality, and the changing mix of sold units all plausibly affect both price and
demographic composition. Housing conditions may also influence migration, so the direction of the arrow
is unidentified.

Two further constraints: transaction counts are raw activity counts, **not normalised by housing stock or
population**, so a large district mechanically records more trades; and the demographic indicators are
educational reconstructions with proxy choices, so the ageing ratio is a course-defined construct rather
than an official MOIS score. Results characterise this supplied Seoul dataset and nothing beyond it.

---

## Repository structure

```
assignment-02-seoul-housing/
├── CISC7204-ClassD-Pair06-Korea-Analysis.ipynb   # the submitted notebook, unchanged
├── requirements.txt
├── datasets/
│   ├── train.parquet                     # Seoul apartment transactions
│   ├── mois_components_yearly.parquet    # demographic panel
│   ├── depopulation_areas_89.parquet     # 2021 designation list
│   ├── sigungu_2025_keis229_simplified.geojson
│   ├── README.md                         # file-by-file description and caveats
│   └── supplied_README.ko.md             # the original Korean data note
└── images/
    ├── fig_price_panels.png
    └── fig_transactions_panels.png
```

---

## Visualisations

**Figure 1 — demographic indicators against median price per m².** Each point is a district-year,
coloured by year; lines are visual guides without confidence bands.

![Demographic indicators and apartment prices](images/fig_price_panels.png)

**Figure 2 — the same three indicators against transaction count.** The ageing panel is the steepest,
and it slopes down.

![Demographic indicators and transaction counts](images/fig_transactions_panels.png)

---

## How to run

```bash
git clone https://github.com/orientxr1/assignment-02-seoul-housing.git
cd assignment-02-seoul-housing

python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt

jupyter notebook CISC7204-ClassD-Pair06-Korea-Analysis.ipynb
```

Run all cells top to bottom. The notebook resolves `datasets/` relative to the repository root, asserts every
merge and every required column, writes a `reproducibility_manifest.json` with SHA-256 hashes of the input
files plus package versions, and saves both figure sets into `outputs/` (the copies under
`images/` are the ones rendered in this README).

**Tested with:** Python 3.14.6, pandas 3.0.3, pyarrow 23.0.1, geopandas, seaborn 0.13.2, scipy 1.18.0.

---

## What I would do next

- Replace the three descriptive views with a district fixed-effects panel model (or clustered standard
  errors), so dependence is modelled rather than acknowledged.
- Normalise transaction counts by housing stock, turning "volume" into a turnover rate.
- Repeat the design outside Seoul, where the 89 designated depopulation areas actually exist, so the
  designation comparison becomes testable.
- Add a lag structure: demographic change in year *t* against prices in *t+1*, since housing markets
  respond with delay.
