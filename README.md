# German Auction Catalogues at Scale, 1901–1945

Data and code for the DH2027 short paper *German Auction Catalogues at Scale: Market Concentration and the Exclusion of Auction Houses, 1901–1945*.

The dataset is built from the catalogue records of [German Sales](https://www.arthistoricum.net/themen/portale/german-sales), the digitisation project for German-language auction catalogues. For each catalogue we harvested the MODS record from the K10plus union catalogue (via its PPN) and added consigning collections and, where available, the number of lots from the METS files.

Restricted to 1901–1946, the dataset contains 11,759 dated catalogues and 802 corporate-body records, reconciled to 790 houses.

## Setup

```bash
conda env create -f environment.yml
conda activate auction-catalogues
cd code
jupyter lab 260923_Scraping_Analysis.ipynb
```

Run the notebook from `code/`. It reads from `data/` and writes the dataset to `data/` and figures and tables to `results/`.

## Structure

```
code/      notebook
data/      inputs, the dataset and the reconciliation logs
results/   figures and the tables behind them
```

## Pipeline

`code/260923_Scraping_Analysis.ipynb` runs top to bottom:

1. **Scraping:** fetches MODS records for the PPNs in `ppns.csv` and writes the raw XML to `data/catalogue_records/` and one JSON file per catalogue to `data/metadata_json/`. `downloaded_ppns.txt` lists the PPNs already fetched, so the scraper can be resumed. These folders are not in the repository. You don't need to rerun this step: without `metadata_json/`, the notebook starts from `combined_metadata.json`, which contains the same records.
2. **Lots and collections:** reads the METS files (cached in `data/mets_cache/`) and writes `lose.csv`.
3. **Graph:** combines the metadata into `combined_metadata.json`, normalises years and place names, and writes `nodes.csv` and `edges.csv`.
4. **Analysis:** reconciles houses, then computes market concentration (HHI) per five-year window and runs the city and Munich comparisons.

## Files

### Inputs (`data/`)

| File | Content |
|---|---|
| `ppns.csv` | PPNs of all German Sales catalogues |
| `downloaded_ppns.txt` | PPNs already fetched (resume log) |
| `combined_metadata.json` | Extracted MODS metadata for all catalogues, years normalised |
| `lose.csv` | Number of lots and consigning collections per catalogue (from METS) |

### Dataset (`data/`)

| File | Content |
|---|---|
| `nodes.csv` | Nodes: `Katalog`, `Korporation`, `Person`, `Sammlung`, `Verlagsort`, `Schlagwort` |
| `edges.csv` | Edges from catalogues (`source`) to the other nodes (`target`); `relation` is one of `Mitwirkende/r`, `Verlagsort`, `Sammlung`, `Schlagwort` |
| `place-names.csv` | Normalised places of publication, the number of catalogues for each (1901–1946), and the raw spellings merged into each one |

All CSV files use `;` as the separator and are UTF-8 encoded with a BOM.

### Reconciliation logs (`data/`)

| File | Content |
|---|---|
| `house_merge_log.csv` | GND records merged into a single house (same name and city, or a documented renaming) |
| `verlag_fallback_log.csv` | Catalogues attributed to a house through the publisher field because no corporate body is named |

### Figures and their data (`results/`)

| Figure | Image | Data |
|---|---|---|
| Fig. 1: Dataset overview | `dataset_overview.png` | `dataset_catalogues_per_year.csv` |
| Fig. 2: Market concentration (HHI) by five-year window | `hhi_over_time.png` | `market_concentration_hhi.csv` |
| Fig. 3: Share of Munich's largest house vs. other large centres | `munich_vs_cities_cr1.png` | `munich_vs_cities_cr1.csv`, `city_metrics.csv` |
| Fig. 4: Munich catalogues per year by house | `munich_catalogues_stacked.png` | `munich_catalogues_stacked.csv`, `munich_yearly.csv` |

## Known issues

- In `PLACE_LOOKUP`, a missing value after `"Münster i. W."` makes Python join it to the next key. As a result, `Münster i. W.` (1 catalogue) and `Nürnberg-A` (6 catalogues) are not merged into `Münster` and `Nürnberg`. The effect on the reported results is negligible.
- The data describes the market as documented in digitised catalogues, not the market as it existed. A house that disappears from the data has not necessarily closed.

## Data sources

Catalogue metadata: K10plus union catalogue (GBV/SWB) and German Sales (Heidelberg University Library).

## Licence

- **Code** (`code/`, `environment.yml`): [MIT](LICENSE)
- **Data and figures** (all other files): [CC BY 4.0](LICENSE-DATA)
