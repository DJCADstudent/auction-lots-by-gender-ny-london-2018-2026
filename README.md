# Auction lots by gender, New York and London, 2018 to 2026

Lot-level results from contemporary art auctions at Christie's, Phillips and Sotheby's in New York and London, March 2018 to November 2026, with each artist's gender, nationality, birth year and number of Instagram followers as of November 2026. This data was built for a student essay that tests whether work by women sells at a higher hammer price relative to its estimate than work by men in the same sale.

**Status** Provisional.

**No warranty** This is a student project made for an essay. It is provided as is, with no warranty of any kind, and the author accepts no responsibility for errors or for any use made of it. Check anything you rely on against the auction houses' own records.

**Licence** None. The auction records remain the property of the houses that published them and are gathered here for study and research purposes only.

## What is here

| Folder | Contents |
|---|---|
| `docs/` | `scope.md` says which sales are included and why. `analysis_rules.md` says which numbers can be used for what, with the reason for each rule. |
| `data/out/panel/` | `lots_all.parquet`, one row per lot across all three houses, and the summary and regression tables built from it. |
| `data/out/full/`, `midseason/`, `phillips/`, `sothebys/` | The lot table, sales log and artist table for each house and tier, with the checks run on each. |
| `data/out/instagram/` | Follower counts by artist, each with the date it was read. |
| `data/reference/` | Every decision made by hand, each with its basis. Fee schedules, corrections, name aliases, gender decisions, excluded lots. |
| `code/` | The Python scripts that collected and built the data. |

## Opening the data

The lot tables are Parquet files. To open:

- **Python** `import pandas as pd` then `lots = pd.read_parquet("data/out/panel/lots_all.parquet")`.
- **R** `lots <- arrow::read_parquet("data/out/panel/lots_all.parquet")`.
- **No code** Excel reads parquet files through Data > Get Data > From File > From Parquet.
- **To a spreadsheet** In Python, `lots.to_csv("lots_all.csv", index=False)`.

The small tables and the reference files are CSV.

### Preview

This preview shows six of the 45,884 lots and 14 of the 130 columns in `data/out/panel/lots_all.parquet`, two from each house's core sales, as a sample of the data.

| house | sale_date | sale_location | lot_number | artist_name_std | gender_final | creation_year | medium | currency | estimate_low | estimate_high | hammer_used | margin_mid | status |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Christie's | 2022-10-14 | London | 336 | Tayeba Begum Lipi | female | 2014 | steel and razor blades | GBP | 8,000 | 12,000 | 6,000 | 0.6 | sold |
| Christie's | 2024-11-22 | New York | 879 | Cindy Sherman | female | 1980 | gelatin silver print | USD | 80,000 | 120,000 | 120,000 | 1.2 | sold |
| Phillips | 2019-05-15 | New York | 427 | Paul McCarthy | male | 2003 | Cibachrome print on aluminum | USD | 12,000 | 18,000 | 12,000 | 0.8 | sold |
| Phillips | 2026-03-07 | London | 138 | P. S. Krøyer | male | 1874 | oil on canvas | GBP | 25,000 | 35,000 | 25,000 | 0.8333 | sold |
| Sotheby's | 2019-05-17 | New York | 229 | Jan Schoonhoven | male | 1971 | acrylic on papier-mâché relief on board | USD | 100,000 | 150,000 | 150,000 | 1.2 | sold |
| Sotheby's | 2019-05-17 | New York | 273 | Willem de Kooning | male | 1975 | charcoal on vellum mounted to paper | USD | 40,000 | 60,000 | 40,000 | 0.8 | sold |

**Why `margin_mid` matters** It is the hammer price divided by the middle of the house's estimate, and it is the main measure in the essay. The estimate is what the house's specialists expected the lot to fetch, and the hammer is what bidders paid. A value of 1.2 means the lot sold 20% above expectation, and 0.8 means 20% below. Because it is a ratio, a £10,000 print and a $10 million painting can be compared directly, which raw prices do not allow. Comparing the margin for women and men within the same sale shows whether the houses expected too little or too much of one group, with the sale's date, city, house and mood held equal.

**Not every lot in the table is in the analysis** The analysis uses only work made in 1945 or later as a way to focus on post-war and contemporary art.

## Sources

- **Christie's** The live site's sale and lot pages, at [christies.com](https://www.christies.com).
- **Phillips** [Internet Archive](https://web.archive.org) copies of sale pages from [phillips.com](https://www.phillips.com), with detail for some lots read from the live site.
- **Sotheby's** The live site's sale and lot pages, at [sothebys.com](https://www.sothebys.com).
- **Artist gender and nationality** [Wikidata](https://www.wikidata.org), with gaps resolved manually. Gender is never inferred from a name.
- **Exchange rates** Federal Reserve H.10, [US dollars per pound](https://www.federalreserve.gov/releases/h10/hist/dat00_uk.htm).

`provenance`, `capture_stamp` and the `_source` columns record the origin of each row and field.

## Related data

- **Wang, Gates, Resch and Barabási, "Quantifying institutional gender inequality in contemporary visual art", Nature Communications, 2026** Replication data at [doi:10.7910/DVN/ZTWCZR](https://doi.org/10.7910/DVN/ZTWCZR).
- **Fraiberger, Sinatra, Resch, Riedl and Barabási, "Quantifying reputation and success in art", Science, 2018** Replication data at [doi:10.7910/DVN/PGICDM](https://doi.org/10.7910/DVN/PGICDM).

## Running the code

These commands rebuild the combined panel, the regression table, the analysis tables and the figure from the per-house lot tables in this repository. They also write CSV copies of the lot tables, which git ignores.

```
python -m venv .venv
.venv/bin/pip install -r code/requirements.txt
.venv/bin/python code/derived_columns.py
.venv/bin/python code/build_panel.py
.venv/bin/python code/regressions.py
.venv/bin/python code/analysis.py
.venv/bin/python code/figure_half_year.py
```

The collection scripts are included to record the method. The web pages saved during collection are too numerous to be in this repository.

## Care in use

- The gender files name living people. A label of trans or non-binary is recorded only where the artist has used it publicly of themselves (rule 7.4), so those counts may be an undercount.
- Read `docs/analysis_rules.md` before comparing houses. Unsold lots, hammer prices and catalogue detail are not equally reliable across houses and years.
