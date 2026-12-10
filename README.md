# Where Should Los Angeles Plant Trees First?

BSAN 6100 Spatial Analysis Project: a tract-level analysis of tree canopy, heat, asthma, air pollution and social vulnerability in the City of Los Angeles, used to find where new trees are needed most.

## How to run

Run the notebooks in order, top to bottom:

1. `notebooks/01_data_prep.ipynb` builds `outputs/la_tracts_analysis.gpkg` (1,110 tracts) from the raw files in `data/`.
2. `notebooks/02_analysis.ipynb` builds the priority score, Moran's I, Gi* hot spots, LISA, the comparison with the City index and the sensitivity tests. It writes maps to `outputs/figures/` and tables to `outputs/tables/`.

**Google Colab:** the data folder must be in Drive at `MyDrive/Spatial Analysis Project/data`.
**Locally:** run from the `notebooks/` folder. Paths resolve to the project root. Needs `geopandas pyogrio esda libpysal mapclassify contextily matplotlib-scalebar`.

`data/ca_geojson/ca_tes.geojson` (Tree Equity Score, 104 MB) is too large for GitHub. Get it from the shared Drive folder or treeequityscore.org.

## Folders

| Folder | Contents |
|---|---|
| `data/` | Raw inputs used by the notebooks |
| `outputs/figures/` | Maps and the processing flowchart for the paper and slides |
| `outputs/tables/` | Result tables (hot spots, top tracts, data sources, etc.) |
| `outputs/results_summary.txt` | Key numbers for the paper |
| `archive/unused_data/` | Files from an earlier topic idea, not used in the analysis (not part of the submission) |
| `tasks.md` | Team task tracker |
