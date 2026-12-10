# Project Tasks — Where Should Los Angeles Plant Trees First?

**Course:** BSAN 6100 Spatial Analysis Project
**Deadline:** Thu 2026-12-10, 2:00 PM (submission + presentation, before class)
**Last updated:** 2026-12-09 ~12 PM

Legend: `[ ]` to do · `[~]` in progress · `[x]` done · **P0** must do · **P1** should do · **P2** nice to have

---

## 1. Deliverables checklist (from assignment)

### Team
- [ ] **P0** Slides (PPTX / Google Slides / Canva), 7–10 min, every member presents
- [ ] **P0** Paper (DOCX/PDF), 10–15 pages max, double-spaced, 12 pt, 1" margins
- [ ] **P0** Jupyter notebook(s) that run top to bottom, plus the data files
- [ ] **P2** Tableau Public link (optional)

### Individual
- [ ] **P0** One-page reflection per member (DOCX, 12 pt, 1" margins, double-spaced)

### Paper sections
- [ ] Title + team names
- [ ] Executive summary (≤200 words)
- [ ] Introduction & problem definition (incl. related projects / literature)
- [ ] Data processing: data table (name, description, source URL, rows, columns, geometry type)
- [ ] Data processing: flowchart figure with function names on each step
- [ ] Analysis & results (maps, tables, plain-language interpretation)
- [ ] Call to action (≤200 words), each recommendation tied to a result
- [ ] Limitations
- [ ] References

---

## 2. Critical fixes (P0)

- [ ] Delete or rewrite `notebooks/00_setup_and_data_check.ipynb` (still about the old health care access topic; uses a different study-area rule)
- [ ] Name the decision maker (e.g., StreetsLA Urban Forestry Division / City Forest Officer; partner: City Plants)
- [ ] Verify neighborhood names from `sjoin_nearest`: "Florence-Firestone" is unincorporated LA County, not City of LA; also check "West Vernon" / "Vernon Central"
- [ ] Save the City Tree Canopy Priority Equity Index to `data/` (right now it is pulled live from ArcGIS)
- [ ] Remove unused data before submission: `HRSA_health_centers.csv`, `ACSDP5Y2022...csv`, `ad_viz_plotval_data.csv`, `Homeless_Shelters_and_Services/`, `admin_dist_SDE_DIST_DRP_CITY_COMM_BDY.../`
- [ ] Notebook paths are Colab-only (`/content/drive/...`); document the run order (01 → 02) and environment
- [ ] Restart and run all once, cleanly, before submitting
- [ ] Data table: add source URLs, replace "Instructor (Brightspace)" with the original source (LA GeoHub), add analysis-ready row counts
- [ ] Build the flowchart figure (draw.io / Canva / Mermaid)

## 3. Quick analysis wins (P1, ~15–30 min each)

- [ ] Use `holc_D_share` (redlining): hot spots vs. cold spots
- [ ] Add `EP_AGE17`, `EP_AGE65` to the hot-spot vs. cold-spot table (people most vulnerable to heat)
- [ ] Explain or use `trees_per_street_km` (planting opportunity) in the ranking / call to action
- [ ] List the 6 LISA High-Low outlier tracts (high need, surrounded by better-off tracts)
- [ ] Highlight where our results disagree with the City index (hot spots the City rates "Medium", e.g., Van Nuys)

## 4. Map polish (P1)

- [ ] Main map: Gi* hot spots + community labels + top-20 tracts outlined
- [ ] Add a basemap, scale bar and north arrow
- [ ] Explain white/excluded areas (<200 residents, parks, airport)
- [ ] Fix legends: units on heat (°F), rounded bins
- [ ] Retitle Gi* legend ("Highest / lowest priority clusters") so blue doesn't read as "good"

## 5. Limitations to write up (paper)

- [ ] PLACES asthma is modeled from demographics (partly circular with poverty); CES asthma ED rate is observed and correlates more strongly with canopy
- [ ] PM2.5 is interpolated, very smooth (Moran's I 0.93): a regional gradient
- [ ] Traffic adds almost nothing (correlation with canopy ≈ 0)
- [ ] Hot-spot labels use p < 0.05 without correction; 396 tracts survive FDR
- [ ] Data years don't match (CES 2021 on 2010 tracts, SVI 2022, PLACES 2025)
- [ ] Street tree inventory covers the public right-of-way only; MAUP; ecological fallacy

## 6. Skip (not worth the time)
GWR/MGWR · KDE · new datasets · Tableau unless everything else is done

---

## 7. Schedule

| When | Task | Owner |
|---|---|---|
| Wed afternoon | Critical fixes + clean rerun | |
| Wed afternoon | Quick analysis wins, flowchart, data table | |
| Wed evening | Paper draft (split by section) | |
| Wed evening | Slides + speaker split | |
| Wed night | Individual reflections | |
| Thu morning | Rehearse (time it), final proofread, submit before 2 PM | |

---

## 8. Findings log

See the "Findings so far" section below; update it as results change.

### Findings so far (from `outputs/`)
- Study area: 1,110 City of LA tracts (≥50% inside); 1,096 analyzed (~3.86M residents)
- Priority score = equal-weight mix of canopy need, heat, asthma, pollution, vulnerability (percentiles)
- Clustering is strong: Moran's I = 0.747 for the priority score (p = 0.001); every criterion clusters
- Low canopy sits next to high poverty (bivariate I −0.43), heat (−0.36), PM2.5 (−0.21), asthma (−0.20)
- Gi*: 279 hot-spot tracts (95%+) with 1.04M residents (27% of residents analyzed)
- Hot vs. cold spots: canopy 8.5% vs 20.6%; heat +4.3 vs −4.1; asthma ED rate 74 vs 33; poverty 40% vs 13%; no vehicle 20% vs 6%; minority 91% vs 46%; street trees/km 19 vs 46
- Main hot-spot areas: South/Southeast LA, Boyle Heights, Downtown/Westlake/Pico-Union, and a second cluster in Van Nuys/Panorama City
- Top tracts: Wholesale District (canopy 1.5–3.7%), Watts, University Park, Harvard Park, Van Nuys
- Matches the City index: no hot spot is rated "Low" by the City; 106 of 144 tracts in the 99% hot spots are "Very High"
- Robust to weights: rank correlation 0.96–0.99; 86–91% of the top 20% of tracts stay the same

---

## 9. Open questions / decisions
- [ ] Final decision maker?
- [ ] Who presents which section?
- [ ] Keep the asthma criterion as PLACES or switch to the CES ED rate?
