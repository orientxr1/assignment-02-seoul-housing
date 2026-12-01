# Data — Seoul housing transactions and district demographics

All files are the ones **actually read by `CISC7204-ClassD-Pair06-Korea-Analysis.ipynb`**, which resolves
the data folder as `datasets/` relative to the repository root. Two further files supplied with the
course package (`population_age_sex.parquet` and `capital_youth_migration_monthly.parquet`) and a
reference PDF are **not** included, because the notebook does not read them — keeping the repository to
exactly what the analysis consumes.

The original Korean data note is preserved as [`supplied_README.ko.md`](supplied_README.ko.md).

## Files

| File | Rows | Contents |
|---|---:|---|
| `train.parquet` | 233,565 | Seoul apartment transactions, 2020–2024: `district_code`, `deal_year`, `deal_amount_10k_krw`, `exclusive_area_m2` (and derived price per m²) |
| `mois_components_yearly.parquet` | 3,435 | district × year panel (229 regions × 15 years, 2011–2025): `population_cagr_5y_pct`, `aging_ratio_pct`, `youth_net_migration_per_1000`, `population_density_per_km2` |
| `depopulation_areas_89.parquet` | 89 | districts designated as depopulation areas in 2021 (Ministry of the Interior and Safety) |
| `sigungu_2025_keis229_simplified.geojson` | 229 | district boundaries on the 2025 basis, simplified; join key `시도\|시군구` |

## Sources and processing

- **Population**: KOSIS resident-registration population (age × sex), assembled into a teaching panel.
- **Designations**: the MOIS 2021 list of 89 depopulation areas.
- **Boundaries**: public statistical boundary data, simplified to the 2025 district basis — for teaching
  maps, not for surveying.
- **Composite indicators**: reconstructed from public data to correspond to the eight MOIS indicator
  domains and their weights — **proxy inputs, not the official unpublished regional scores**.
- **Youth migration**: KOSIS internal-migration tables, filtered to ages 20–39 in Seoul, Incheon and
  Gyeonggi.
- **Housing transactions**: Korean real-estate transaction data (Kaggle), Seoul subset, 2020–2024.

## Terms of use

Use follows the terms of each providing agency (KOSIS, MOIS, Kaggle dataset licence). Attribution belongs
to those providers; this repository only repackages the course-supplied files so the analysis can be
reproduced offline. No personal data: every row is a district-level aggregate or an already-anonymised
transaction record without address, name, or unit identifier.

## Caveats carried into the analysis

1. `aging_ratio_pct` and the other composite indicators are **educational reconstructions**; report the
   ageing ratio as a construct defined for this course, not as an official MOIS score.
2. The housing data cover **Seoul only** — 25 districts, not all of Korea.
3. `population_cagr_5y_pct` is a five-year growth measure, not a one-year loss rate.
4. The GeoJSON declares EPSG:4326 but stores metre-like coordinates; the notebook reinterprets it as
   EPSG:5179 and verifies the bounds before mapping.
5. Annual median prices shift with the **mix of sold properties**; area adjustment does not control for
   quality or location within a district.
