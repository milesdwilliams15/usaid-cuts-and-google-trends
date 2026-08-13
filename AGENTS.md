# usaid-cuts-and-google-trends

Research project asking: did recipients of US foreign aid notice the 2025
USAID cuts (as reflected in Google search interest)?

## Project layout

- `01_code/` — Quarto analysis scripts (run in order)
  - `_clean_data.qmd` — builds the merged analysis dataset
  - `_analysis.qmd` — exploration, figures, and regression models
- `02_data/` — raw and processed data (see below)
- `03_output/` — saved figures (PNG, via the `saveit()` helper in `_analysis.qmd`)
- `04_report/` — manuscript (`_manuscript.qmd`), bibliography (`_ref.bib`), uses
  `_template.docx` (in project root) as the Quarto docx reference doc
- `00_misc/` — miscellaneous/scratch

## Data files (`02_data/`)

| File | Description |
|---|---|
| `_analysis_data.csv` | **Final merged dataset**, one row per country, produced by `_clean_data.qmd`. Output of the pipeline below. |
| `gtrends_usaid_2025.csv` | Google Trends search interest for "USAID" by country, 2025 |
| `gtrends_doge_2025.csv` | Google Trends search interest for "DOGE" by country, 2025 |
| `gtrends_corruption_2025.csv` | Google Trends search interest for "corruption" by country, 2025 |
| `gtrends_democracy_2025.csv` | Google Trends search interest for "democracy" by country, 2025 |
| `gtrends_usaid_doge_pct_2025.csv` | Relative search interest, USAID vs. DOGE, by country, 2025 |
| `gtrends_usaid_2004-2025.csv` | Monthly global Google Trends hits for "USAID", 2004–2025 (time series, used for the trend-line figure) |
| `merged_usaid_trends_24-25.csv` | Intermediate merge of USAID-related trends data |
| `us_foreign_aid_country_8-7-2026.csv` | US foreign assistance obligations/disbursements by country (from foreignassistance.gov), current version used in cleaning |
| `us_foreign_aid_country.csv` | Earlier/alternate version of the foreign aid data |
| `wb_internet_users_2024.csv` | World Bank internet usage % by country, 2024 |
| `_metadata.qmd` | Placeholder metadata/codebook doc (executive summary + variable definitions not yet filled in) |

Google Trends hit columns use `"<1"` for near-zero values and need cleaning
(coerced to `0`); percentage columns are stored as strings with a `%` suffix.

## Data cleaning pipeline (`_clean_data.qmd`)

1. Load Google Trends CSVs (USAID, DOGE, USAID-vs-DOGE %), US foreign aid data,
   `globalmacrodata::gmd()` (population, real GDP, 2024–2025), ATOP alliance
   data via `peacesciencer` (US dyads, 2018 values imputed to 2025), US troop
   deployment data via `troopdata` (2025), and World Bank internet usage.
2. Clean Google Trends hits (`<1` → 0, NA → 0) and percentages (strip `%`),
   rescale `doge_hits` relative to `usaid_hits` using the pct columns.
3. Add COW country codes (`countrycode::countrycode()`) to all sources for
   merging; merge is done via `ccode`, not country name strings.
4. Aggregate US foreign aid to country-year: `obligations_*`
   (`transaction_type_id == 2`) and `disbursed_*` (`transaction_type_id == 3`)
   summed separately for 2024 and 2025.
5. Left-join macro, alliance, troop, and internet data onto the aid + trends
   data, keyed on `ccode`.
6. Output: `02_data/_analysis_data.csv`, one row per country (`ccode` is the
   deduplication key; verified no duplicates).

## Analysis (`_analysis.qmd`)

- Key outcome variable: `usaid_hits` (Google Trends index for "USAID"),
  typically transformed with `asinh()` due to skew (money/troop variables are
  also `asinh`-transformed).
- Key predictors: aid `disbursed_2024`/`obligations_2024`, `troops_ad`,
  `atop_defense` (US alliance), `gdp_2024`, `pop_2024`, `pct_users` (internet
  penetration).
- Models fit with `lm()` and bootstrap-robust SEs
  (`sandwich::vcovBS(R = 10000)`), tidied with `socsci::tidy_coeftest()`.
  Some models are restricted to `pct_users > 50`.
- Uses `coolorrr` for theming/palette, `ggregtab` for regression table plots,
  `ggrepel` for the time-series annotation, `sjPlot` is loaded but not
  obviously used yet.
- Figures are saved to `03_output/` via a local `saveit(name, ht, wd)` helper
  wrapping `ggsave()`.

## Conventions

- Country merges always go through COW codes (`ccode`) via `countrycode`, not
  raw country name strings.
- Quarto docs render to `format: html` (analysis/cleaning) or
  `format: docx` with `reference-doc: _template.docx` (metadata/report).
