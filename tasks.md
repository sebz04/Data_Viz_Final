# Project Tasks — Where Should Los Angeles Plant Trees First?

**Course:** BSAN 6100 Spatial Analysis Project
**Deadline:** Thu 2026-12-10, 2:00 PM (submission + presentation, before class)
**Last updated:** 2026-12-10 (morning)

Legend: `[ ]` to do · `[~]` in progress · `[x]` done · **P0** must do · **P1** should do · **P2** nice to have

---

## 1. Deliverables checklist (from assignment)

### Team
- [ ] **P0** Slides (PPTX / Google Slides / Canva), 7–10 min, every member presents
- [ ] **P0** Paper (DOCX/PDF), 10–15 pages max, double-spaced, 12 pt, 1" margins
- [x] **P0** Jupyter notebooks run top to bottom (01 → 02, verified locally); data files in `data/` (+ ca_tes.geojson from Drive)
- [ ] **P2** Tableau Public link (optional)

### Individual
- [ ] **P0** One-page reflection per member (DOCX, 12 pt, 1" margins, double-spaced)

### Paper sections
- [ ] Title + team names
- [ ] Executive summary (≤200 words)
- [ ] Introduction & problem definition (incl. related projects / literature)
- [x] Data processing: data table → `outputs/tables/data_sources.csv` (verify the landing-page URLs before pasting)
- [x] Data processing: flowchart → `outputs/figures/00_processing_flowchart.png`
- [ ] Analysis & results (maps, tables, plain-language interpretation)
- [ ] Call to action (≤200 words), each recommendation tied to a result
- [ ] Limitations
- [ ] References

---

## 2. Critical fixes (P0)

- [x] Removed `notebooks/00_setup_and_data_check.ipynb` (old topic; recoverable from git history)
- [ ] Name the decision maker (e.g., StreetsLA Urban Forestry Division / City Forest Officer; partner: City Plants)
- [x] Neighborhood names checked: "Florence-Firestone", "West Vernon" and "Vernon Central" are polygons in the City's own neighborhood layer, and every tract is ≥50% inside the City. Only 4 tracts (West Hills ×2, Harbor Gateway, Playa Del Rey) got a nearest-polygon name. Add a footnote: names follow the City's layer; most of Florence-Firestone is unincorporated County, our tracts are the City portion.
- [x] City index saved to `data/city_tree_canopy_priority_index.csv`; notebook 01 reads it locally
- [x] Unused data moved to `archive/unused_data/` (don't include it in the submission zip)
- [x] Paths work in Colab and locally; run order + setup in `README.md`
- [x] Clean run done 2026-12-10 (rerun once more if anything changes)
- [x] Data table: URL column, LA GeoHub source, rows-in-study-area column
- [x] Flowchart figure built in notebook 01 (§13)

## 3. Quick analysis wins (P1, ~15–30 min each)

- [x] Redlining → `redlining_by_group.csv`: 44% of hot-spot residents live in HOLC D areas vs. 15% in cold spots; 42% of hot-spot tracts are mostly redlined
- [x] Ages added: 242,792 children and 104,264 adults 65+ live in hot spots
- [x] First-wave list → `first_wave_planting_tracts.csv` (hot spots below the city median of street trees per km, ranked by priority)
- [x] High-Low outliers → `lisa_high_low_outliers.csv`: Miracle Mile, Granada Hills, Glassell Park, Highland Park, Melrose, Mt. Washington
- [x] Disagreement → `hotspots_city_disagreement.csv`: 109 hot-spot tracts (347K residents) not rated High/Very High (Westlake, Pico-Union, Wholesale District, West Vernon, Panorama City…). Caveat: "Not rated" = outside the City's 1,009-tract coverage

## 4. Map polish (P1)

- [x] Main map → `outputs/figures/04_main_map_plant_first.png`
- [x] Basemap (Esri gray), scale bar, north arrow on the main map
- [x] Caption on the criteria and hot-spot maps explains white areas
- [x] Legends rounded; heat relabeled "Heat disparity vs. urban average" (the Tree Equity data dictionary gives no °F unit, so don't claim °F)
- [x] Gi* legend: "red = cluster of HIGH need / blue = cluster of LOW need"

## 5. Limitations to write up (paper)

- [ ] PLACES asthma is modeled from demographics (partly circular with poverty); CES asthma ED rate is observed and correlates more strongly with canopy
- [ ] PM2.5 is interpolated, very smooth (Moran's I 0.93): a regional gradient
- [ ] Traffic adds almost nothing (correlation with canopy ≈ 0)
- [ ] Hot-spot labels use p < 0.05 without correction; 203 of 279 hot-spot tracts survive FDR (396 of all significant tracts)
- [ ] Data years don't match (CES 2021 on 2010 tracts, SVI 2022, PLACES 2025)
- [ ] Street tree inventory covers the public right-of-way only; MAUP; ecological fallacy

## 5b. Still open (team)
- [ ] Decide the decision maker (section 9)
- [ ] Write the paper, build the slides, write the reflections
- [ ] Before submitting: zip `data/` (incl. ca_tes.geojson), `notebooks/`, `outputs/`, README; leave out `archive/`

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
- Redlining: 44% of hot-spot residents live in HOLC grade D areas vs. 15% in cold spots
- Hot spots hold 242,792 children under 18 and 104,264 adults 65+
- 203 of 279 hot-spot tracts stay significant after FDR correction
- First wave: Wholesale District, Watts, University Park, Harvard Park, Vermont Vista, Florence-Firestone (several tracts have <1 street tree per km)
- Outliers a citywide program could miss (LISA High-Low): Miracle Mile, Granada Hills, Glassell Park, Highland Park, Melrose, Mt. Washington
- Disagreement with the City: 109 hot-spot tracts (347K residents) are not rated High/Very High
- Robust to weights: rank correlation 0.96–0.99; 86–91% of the top 20% of tracts stay the same

---

## 9. Open questions / decisions
- [ ] Final decision maker?
- [ ] Who presents which section?
- [ ] Keep the asthma criterion as PLACES or switch to the CES ED rate?
