# Paper Notes — Where Should Los Angeles Plant Trees First?

Talking points in paper order. These are bullets to write from, not finished text. All numbers come from `outputs/` (notebooks 01 and 02, run 2026-12-10).
Format reminders: 10–15 pages, double-spaced, 12 pt, 1" margins. The executive summary and the call to action are **≤200 words each**.

---

## 1. Title and team
- Working title: *Where Should Los Angeles Plant Trees First? A Spatial Analysis of Tree Canopy, Heat, Health and Vulnerability*
- Team member names, course (BSAN 6100), date

---

## 2. Executive summary (≤200 words)
- **Problem:** canopy in LA is unevenly spread; neighborhoods with less shade are hotter, more polluted, and have more asthma and poverty
- **Decision maker:** StreetsLA Urban Forestry Division, with City Plants as the planting partner
- **What we did:** built a planting priority score for 1,096 City of LA census tracts from 5 criteria (canopy need, heat, asthma, air pollution, social vulnerability), then tested for clustering (Moran's I) and found hot spots (Getis-Ord Gi*) and outliers (LISA)
- **Main result:** need is strongly clustered (Moran's I = 0.747). 279 hot-spot tracts hold **1.04 million residents (27%)**
- **Who:** hot spots average 8.5% canopy vs. 20.6% in cold spots, 40% vs. 13% in poverty, 91% vs. 46% minority, and 44% vs. 15% of residents in formerly redlined areas
- **Where:** South/Southeast LA, Boyle Heights, Downtown/Westlake/Pico-Union, plus a Van Nuys/Panorama City cluster in the Valley
- **Interpretation / action in one line:** start with 20 "first-wave" tracts that are hot spots *and* have few street trees

---

## 3. Introduction and problem definition

### Why it matters
- Trees cool streets through shade and evapotranspiration, cut heat stress, filter some air pollution, and improve mental health and walkability
- LA is getting hotter (more extreme heat days). Heat is the deadliest weather hazard
- Canopy follows income and history: the "luxury effect," plus the legacy of 1930s HOLC redlining
- Residents without a car (20% of hot-spot households) walk and wait for buses in the sun, so street shade matters more to them

### Related projects (needed for the 30% "spatial inquiry" score)
- **American Forests Tree Equity Score:** block-group canopy gap scores (we use its canopy and heat data)
- **City of LA Tree Canopy Priority Equity Index:** the City's own ranking. We use it as a benchmark (Section 5.6)
- **CalEnviroScreen 4.0 (OEHHA):** the state's environmental justice screening tool
- **Redlining and heat research:** formerly redlined neighborhoods run hotter (Hoffman et al., 2020)
- **City Plants** and **LA's Green New Deal** canopy goals: the policy reason to prioritize
- How we're different: we combine health outcomes + heat + pollution + vulnerability, test whether need **clusters** spatially, and add a **street-tree planting opportunity** measure

### Research questions
- Q1: Is planting need spatially clustered in LA, or scattered?
- Q2: Where are the statistically significant high-need clusters, and who lives there?
- Q3: Which tracts should be planted first, given need *and* room to plant?
- Q4: Does our ranking agree with the City's own index, and where does it differ?

### Study area and population
- City of Los Angeles. A census tract counts if ≥50% of its area is inside the City boundary → **1,110 tracts**
- 1,096 analyzed (14 dropped: <200 residents or missing data, e.g., parks, the airport, industrial land) → **3.86 million residents**
- Underserved population: low-income, minority, car-free households, children, and residents of formerly redlined areas

### Draft: Introduction (full section, with citations)

> **3. Introduction and Problem Definition**
>
> **3.1 Why it matters**
>
> Trees are some of the cheapest and most lasting public health tools a city has. A street tree cools the area around it in two ways: its canopy shades pavement, walls and people, and it releases water vapor through its leaves (evapotranspiration), which cools the air. A study of summer air temperatures across a mid-sized U.S. city found that canopy cover can more than offset the warming caused by pavement, and that the cooling effect was strongest at the scale of a single city block (Ziter et al., 2019). Trees also remove some air pollution. Nationally, the health benefits of that removal are concentrated in cities (Nowak et al., 2014). A review of 68 rigorous studies linked urban green space to lower mortality, better mood and attention, and more physical activity (Kondo et al., 2018). These benefits are local. A tree mostly helps the block it stands on, not the city as a whole, so *where* trees are planted matters as much as *how many*.
>
> That question is becoming more urgent in Los Angeles. Climate projections for the region show a sharp rise in extreme heat days by mid-century, with the largest increases inland in the San Fernando Valley (Sun et al., 2015). Heat is already the leading weather-related cause of death in the United States (National Weather Service, n.d.). Its effects fall hardest on children, outdoor workers, people with chronic conditions such as asthma, and households that cannot afford air conditioning.
>
> Shade in Los Angeles is not shared evenly. Across seven U.S. cities, Los Angeles among them, tree canopy rises with household income in every city studied, a pattern often called the "luxury effect" (Schwarz et al., 2015). The pattern also follows history. In the 1930s the federal Home Owners' Loan Corporation (HOLC) graded neighborhoods by lending risk, often based on the race of their residents, and marked the "hazardous" ones in red (grade D) (Nelson et al., n.d.). Across 37 U.S. metro areas, formerly redlined neighborhoods average about 23% tree canopy today, compared with about 43% in neighborhoods once graded "best" (Locke et al., 2021). They are also hotter in summer (Hoffman et al., 2020). A canopy gap that began with lending decisions nearly a century ago still shapes who stays cool.
>
> The gap matters most for people with the fewest ways to escape the heat. A household without a car walks to work, school and the store, and waits for the bus in the sun. In the high-need neighborhoods we identify, about one in five households (20%) has no vehicle, compared with 6% in the lowest-need areas. For these residents, street shade affects how safe it is to get through an ordinary summer day.
>
> The City has committed to closing this gap. LA's Green New Deal set a target to increase tree canopy in areas of greatest need by at least 50% by 2028 (City of Los Angeles, 2019). Meeting a target like this requires a clear, defensible answer to one question: which neighborhoods are the areas of greatest need? This paper is written for the StreetsLA Urban Forestry Division, which manages the City's street trees, and City Plants, the City's public-private tree planting partnership funded by the Los Angeles Department of Water and Power (City of Los Angeles, n.d.-b).
>
> **3.2 Related work**
>
> Several tools already rank neighborhoods for tree planting or environmental justice. American Forests' *Tree Equity Score* rates every U.S. urban block group from 0 to 100. It combines the gap between a neighborhood's canopy and a canopy goal with a priority index of equally weighted climate, health and socioeconomic variables, including surface temperature (American Forests, n.d.). We use its canopy, heat and shade data as inputs. California's *CalEnviroScreen 4.0* ranks census tracts by pollution burden and population vulnerability (OEHHA, 2021), but it does not measure tree canopy. In Los Angeles, the City publishes a *Tree Canopy Priority Equity Index* that rates tracts from Low to Very High priority (City of Los Angeles, n.d.-a), and the Los Angeles Urban Forest Equity Collective has proposed a framework for identifying priority areas and sorting planting sites by how much work they need (Los Angeles Urban Forest Equity Collective, 2023). Research on redlining and heat (Hoffman et al., 2020; Locke et al., 2021) and on the luxury effect (Schwarz et al., 2015) explains why these gaps exist.
>
> Our analysis builds on this work in four ways. First, it combines measured health outcomes (asthma) and air pollution with canopy, heat and social vulnerability in a single score, where most canopy tools focus on canopy and demographics. Second, it tests whether need is *spatially clustered*, using global and local spatial statistics, instead of only ranking tracts one by one. A cluster of high-need tracts can be served by a coordinated, neighborhood-scale planting program; an isolated high-need tract can easily be missed. Third, it adds a measure of planting opportunity, street trees per kilometer of street, to separate places that need trees *and* have few from places that need trees but already have many. Fourth, it compares the results with the City's own index to show where the two agree and where the City may be underrating need.
>
> **3.3 Research questions**
>
> 1. Is tree planting need spatially clustered in Los Angeles, or scattered across the city?
> 2. Where are the statistically significant high-need clusters, and who lives in them?
> 3. Which tracts should be planted first, given both need and the current number of street trees?
> 4. Does our ranking agree with the City's Tree Canopy Priority Equity Index, and where does it differ?
>
> **3.4 Study area and population**
>
> The study area is the City of Los Angeles. We include a 2020 census tract if at least half of its area falls inside the City boundary, which gives 1,110 tracts. We drop 14 tracts with fewer than 200 residents or missing data, mostly parks, the airport and industrial land, leaving 1,096 tracts and 3.86 million residents. The underserved population at the center of this study is residents of low-income and mostly minority neighborhoods, households without a car, children, and residents of formerly redlined areas: the groups that are most exposed to heat and have the fewest resources to cope with it.

---

## 4. Data processing

### Data table (from `outputs/tables/data_sources.csv`; verify the URLs before pasting)
| Layer | What it gives us | Geometry | Raw rows | In study area |
|---|---|---|---|---|
| City boundary (LA GeoHub) | Study area outline | Polygon | 1 | 1 |
| Census tracts (TIGER/Line 2024) | Unit of analysis (2020 tracts) | Polygon | 9,129 | 1,110 |
| CDC PLACES 2025 | Adult asthma prevalence | Table | 9,070 | 1,102 |
| CDC/ATSDR SVI 2022 | Poverty, no vehicle, age, minority | Table | 84,120 | 1,110 |
| Tree Equity Score (American Forests) | Canopy %, heat disparity, shade, HOLC grade | Polygon (block groups) | 24,268 | 2,664 BGs |
| CalEnviroScreen 4.0 | PM2.5, diesel PM, traffic, asthma ED visits | Polygon (2010 tracts) | 8,035 | 1,110 |
| LA street trees (stiles/la-trees) | Street tree locations | Point | 540,668 | 538,296 |
| TIGER roads 2024 | Street length per tract | Line | 135,226 | 34,177 pieces |
| City Tree Canopy Priority Equity Index | City's own rating (benchmark) | Table | 1,009 | 885 |
| Neighborhoods (LA GeoHub) | Names for results | Polygon | 138 | 135 used |

### Processing steps (point to the flowchart)
![Processing flowchart](outputs/figures/00_processing_flowchart.png)
- Everything projected to **California Albers (EPSG:3310, meters)** for accurate areas and lengths
- **Study area:** `gpd.overlay(intersection)` of tracts with the City boundary → keep tracts ≥50% inside
- **Tree Equity Score:** block groups → tracts, **population-weighted mean** (`groupby`)
- **CalEnviroScreen:** on **2010** tracts, so its IDs don't match. Moved to 2020 tracts with an **area-weighted overlay** (`gpd.overlay` + weighted mean). This is the key geoprocessing step
- **Street trees:** points → `gpd.sjoin(within)` count per tract. Roads → `gpd.overlay` with tracts → km of street. Result: **trees per street km**
- **Neighborhood names:** `representative_point()` + `gpd.sjoin_nearest`
- All joined on the 11-digit GEOID → `la_tracts_analysis.gpkg` (1,110 tracts × 33 columns)
- Cleaning: −999 → missing; tract IDs zero-padded (`zfill(11)`); 3–8 tracts missing per variable
- **Mention:** this covers the "geoprocessing" requirement (overlay, spatial join, nearest join)

---

## 5. Analysis and results

### 5.1 Planting priority score (the measure)
- Five criteria, each turned into a **percentile within the city** (0 = least need, 1 = most):
  - Canopy need (low canopy %)
  - Heat (Tree Equity heat disparity vs. urban average)
  - Asthma (adult asthma prevalence)
  - Pollution (average of PM2.5, diesel PM, traffic)
  - Vulnerability (average of % below 150% poverty, % households with no vehicle)
- Equal weights (0.2 each) → score 0–100 (mean 50, range 8–92)
- **Mention:** all inputs are rates/percentages, not counts (the assignment requires this)

### 5.2 What the data looks like
![Criteria maps](outputs/figures/01_criteria_maps.png)
- Low canopy is concentrated in South/Southeast LA, Downtown and parts of the Valley. High canopy is in the Santa Monica Mountains and on the Westside
- Heat is worst in the San Fernando Valley and South/East LA
- Asthma, poverty and no-vehicle rates peak in South/Southeast LA and the urban core
- Canopy range: 1.5% to 51% across tracts (median 11.8%)
- Spearman correlations with canopy: poverty −0.57, no vehicle −0.50, asthma ED visits −0.41, diesel PM −0.41, heat −0.34, PM2.5 −0.35

### 5.3 Is need clustered? Global Moran's I (Queen contiguity, 999 permutations)
| Variable | Moran's I | p |
|---|---|---|
| Priority score | 0.747 | 0.001 |
| Canopy % | 0.721 | 0.001 |
| Heat | 0.886 | 0.001 |
| Asthma | 0.686 | 0.001 |
| PM2.5 | 0.928 | 0.001 |
| Poverty | 0.597 | 0.001 |
- Answer to Q1: **yes, strongly clustered.** High-need tracts sit next to high-need tracts far more than chance would produce
- Bivariate Moran's I: low canopy sits next to high poverty (−0.43), heat (−0.36), PM2.5 (−0.21) and asthma (−0.20), all p = 0.001
- Spatial weights: Queen contiguity (shared edge or corner), row-standardized, average 5.9 neighbors, islands linked to their nearest tract

### 5.4 Hot spots: Getis-Ord Gi*
![Priority score and hot spots](outputs/figures/02_priority_and_hotspots.png)
- 279 tracts are hot spots at 95%+ confidence (174 at 99%, 105 at 95%), plus 46 at 90%
- 262 cold spots at 95%+ (Westside, Santa Monica Mountains, the north Valley foothills)
- Robustness: **203 of 279** hot-spot tracts stay significant after a false discovery rate correction
- Two hot-spot regions:
  1. South/Southeast LA + urban core: Boyle Heights, Westlake, Pico-Union, Wholesale District, West Vernon, Vernon Central, Florence-Firestone, Vermont Vista, Watts
  2. San Fernando Valley: Van Nuys, Panorama City (*a surprise*: the Valley is often left out of equity discussions)
- Communities with the most hot-spot residents: Boyle Heights (22 tracts, 76K), West Vernon (14, 54K), Florence-Firestone (13, 53K), Vernon Central (11, 49K), Van Nuys (10, 47K)

### 5.5 Who lives in the hot spots? (answers Q2; the underserved-population link)
| | Hot spots (95%+) | Cold spots (95%+) |
|---|---|---|
| Tracts / residents | 279 / 1.04M | 262 / 0.88M |
| Tree canopy | 8.5% | 20.6% |
| Heat disparity | +4.3 | −4.1 |
| Tree shade at 3 pm | 20% | 33% |
| Asthma ED visits (rate) | 74.3 | 32.6 |
| Adult asthma | 10.0% | 9.0% |
| Diesel PM | 0.49 | 0.19 |
| Below 150% poverty | 39.8% | 13.5% |
| No vehicle | 20.1% | 6.0% |
| Minority | 90.7% | 46.1% |
| Under 18 | 22.6% (≈243K kids) | 16.9% |
| 65+ | 10.3% (≈104K) | 17.6% |
| Residents in HOLC "D" (redlined) areas | 44% | 15% |
| Street trees per street km | 19.5 | 45.9 |
- Key message: the same neighborhoods are worse off on **every** measure: less shade, more heat, more asthma ER visits, more pollution, poorer, and fewer street trees
- **Redlining:** 42% of hot-spot tracts are mostly (≥50%) in HOLC grade D areas vs. 15% of cold-spot tracts. Today's canopy gap follows 1930s lending maps
- **Children:** hot spots have more children (22.6% vs. 16.9%), a heat-vulnerable group
- Be honest: hot spots have a *lower* share of residents 65+ (10% vs. 18%)

### 5.6 Clusters and outliers: LISA (local Moran's I)
![LISA clusters](outputs/figures/03_lisa_clusters.png)
- High-High 272, Low-Low 256, High-Low 6, Low-High 7, not significant 555
- High-High lines up closely with the Gi* hot spots (confirms them)
- The added value is the **High-Low outliers**: high-need tracts surrounded by better-off neighbors that a cluster-based program would miss
  - Miracle Mile, Granada Hills, Glassell Park, Highland Park (only 4.4 street trees/km), Melrose, Mt. Washington

### 5.7 Where to plant first (answers Q3)
![Main map: where to plant first](outputs/figures/04_main_map_plant_first.png)
- "First wave" = hot-spot tracts with **fewer street trees than the city median** (35.2 per km), ranked by priority score
- 224 of the 279 hot-spot tracts are below that median, so most hot spots also lack street trees
- Top 20 include: Wholesale District (5 tracts, canopy 1.5–6%), Watts, University Park, Harvard Park, Boyle Heights, Century Palms/Cove, Vermont Vista, Exposition Park, Florence-Firestone, Vermont Knolls, Westlake, Van Nuys
- Several have almost no street trees: Vermont Knolls, Florence-Firestone and Westlake tracts at **0 per km**; Century Palms/Cove 0.08; Vermont Vista 0.24; University Park 0.43
- Why this matters: high need **and** room to plant means each tree does the most good there

### 5.8 Comparison with the City's index (answers Q4)
| Our Gi* class | City "Very High" | "High" | "Medium" | "Low" |
|---|---|---|---|---|
| Hot spot 99% | 106 | 7 | 31 | **0** |
| Hot spot 95% | 45 | 12 | 32 | **0** |
| Cold spot 99% | 1 | 4 | 44 | 82 |
- **Agreement:** none of our hot spots is rated "Low" by the City, and most of our 99% hot spots are "Very High". That supports our method
- **Disagreement:** 109 hot-spot tracts (347K residents) are *not* rated High/Very High by the City
  - Westlake (11 tracts), Pico-Union (12, all "Medium"), Panorama City (6, "Medium"), North Hollywood (6, "Medium")
  - Wholesale District, West Vernon and Downtown are mostly "not rated": outside the City index's 1,009-tract coverage
- Interpretation: our analysis adds health and pollution data, and points to dense, low-canopy neighborhoods the City may be underrating

### 5.9 Sensitivity to weights
| Scenario | Rank correlation with baseline | Top 20% of tracts shared |
|---|---|---|
| Canopy counts double | 0.985 | 91% |
| Health focus | 0.961 | 86% |
| Equity focus | 0.978 | 86% |
- The results don't depend on our choice of weights: the same places come out on top

---

## 6. Call to action (≤200 words; tie each point to a result)
- **Who:** StreetsLA Urban Forestry Division, with City Plants
- **1. Plant first in the 20 first-wave tracts** (Section 5.7): Wholesale District, University Park, Watts, Vermont Vista/Knolls, Florence-Firestone, Westlake. These have the highest need and near-zero street trees
- **2. Then expand across the two hot-spot regions** (Section 5.4): South/Southeast LA + urban core first, then the Van Nuys/Panorama City cluster
- **3. Re-rate the gap neighborhoods** (Section 5.8): ask City Planning to re-check Westlake, Pico-Union, Panorama City and North Hollywood, and to rate Downtown/Wholesale District tracts it doesn't currently cover
- **4. Don't miss the outliers** (Section 5.6): add the 6 High-Low tracts (e.g., Highland Park) to the planting list even though they aren't in a cluster
- **5. Plan for upkeep, not only planting:** car-free, low-income areas need free watering and maintenance support so young trees survive (links to 20% no-vehicle, 40% poverty)
- **6. Track progress:** rerun the notebook when new canopy and SVI data are released

---

## 7. Limitations of the findings
- **Data years don't match:** CalEnviroScreen 2021 (2010 tracts), SVI 2022 (ACS 2018–22), PLACES 2025, Tree Equity Score latest release
- **CalEnviroScreen tract conversion:** area weighting assumes values are spread evenly within each tract
- **PLACES asthma is modeled**, partly from demographics, so some of its link to poverty is built in. The observed CES asthma ED rate shows an even stronger link to canopy (−0.41 vs. −0.25)
- **PM2.5 is smoothed** (interpolated from monitors; Moran's I 0.93): a regional gradient, not street-level detail
- **Traffic** barely relates to canopy (correlation ≈ 0) and adds little to the pollution criterion
- **Street tree inventory** covers the public right-of-way only (no private yards or parks) and may be incomplete. It doesn't measure plantable space (sidewalk width, utilities, concrete)
- **Equal weights** are a value judgment (Section 5.9 shows results hold anyway)
- **Significance:** hot spots use p < 0.05 without correction; 203 of 279 survive the false discovery rate correction
- **MAUP:** results could change with block groups or another tract cutoff (≥50% inside the City)
- **Ecological fallacy:** tract averages say nothing about individual residents
- **Correlation, not causation:** trees are linked to lower heat and asthma, but we can't prove trees cause the difference
- **Naming:** neighborhood names follow the City's layer. "Florence-Firestone" mostly refers to unincorporated County land; our tracts are the City portion

---

## 8. Further research
- **Plantable space:** add sidewalk width, parkway and impervious-surface data to find where trees physically fit
- **Finer scale:** repeat at block-group level (Tree Equity data is already block-group) to target streets, not tracts
- **GWR/MGWR:** test whether the link between canopy and heat/asthma changes across the city (e.g., Valley vs. South LA)
- **Measured temperature:** use satellite land-surface temperature or air-temperature sensors instead of the heat disparity index
- **Outcomes over time:** compare canopy change (2016 vs. 2022 LiDAR) with planting records to see whether past programs reached high-need areas
- **Tree survival:** combine City Plants planting/survival data with the score to plan maintenance
- **Cost-benefit:** estimate the cooling and health benefit per dollar of planting in hot spots vs. cold spots
- **Community input:** survey residents in hot spots about planting preferences and concerns (maintenance, sidewalk damage, gentrification)
- **Extend to LA County:** include unincorporated areas such as Florence-Firestone and nearby cities

---

## 9. Likely Q&A questions (and the facts to answer them)
- **"Why these five criteria and equal weights?"** → they cover need (canopy), exposure (heat, pollution), harm (asthma) and capacity to cope (poverty, no car). Weight sensitivity: rank correlation 0.96–0.99, 86–91% of the top tracts unchanged
- **"Is the asthma link just poverty?"** → partly (PLACES is modeled). The observed ER visit rate is even more strongly linked to low canopy (−0.41)
- **"Why Gi* *and* LISA?"** → Gi* finds clusters. LISA confirms them and finds the **outliers** (6 High-Low tracts) that cluster maps miss
- **"Did you use a rate, not a count?"** → yes, all inputs are percentages or rates turned into percentiles
- **"How do you know it's not random?"** → Moran's I 0.747, p = 0.001 (999 permutations); 203 hot spots survive the false discovery rate correction
- **"How does this compare with what the City already does?"** → no hot spot is rated Low by the City. 109 hot-spot tracts (347K people) are rated below High or not rated
- **"Why is Van Nuys a hot spot?"** → high heat (the Valley is the hottest part of the city) + low canopy + poverty; it isn't only South LA
- **"Florence-Firestone isn't in the City, is it?"** → mostly unincorporated, but the City's neighborhood layer includes a Florence-Firestone polygon. Our tracts are ≥50% inside the City
- **"What's the geoprocessing step?"** → area-weighted overlay (2010 → 2020 tracts), spatial join of 538K tree points, road overlay for street km, overlay to select study-area tracts
- **"Why tracts and not block groups?"** → health (PLACES) and SVI data are tract-level; we averaged block-group canopy up to tracts, weighted by population
- **"What should the City do first?"** → the 20 first-wave tracts: highest priority + below-median street trees (several at ~0 trees/km)
- **"Wouldn't planting trees cause gentrification ('green gentrification')?"** → a real risk; pair planting with community engagement and anti-displacement policy (further research)

---

## 10. References (verify each before citing)
- American Forests. *Tree Equity Score* (California data). treeequityscore.org
- California OEHHA (2021). *CalEnviroScreen 4.0*
- CDC (2025). *PLACES: Local Data for Better Health*, census tract data
- CDC/ATSDR (2022). *Social Vulnerability Index 2022*
- U.S. Census Bureau (2024). *TIGER/Line Shapefiles: tracts and roads*
- City of Los Angeles, GeoHub. *Tree Canopy Priority Equity Index*; *City Boundary*; *Neighborhoods*
- Stiles, M. *la-trees* (GitHub repository of LA street tree locations)
- Hoffman, J. S., Shandas, V., & Pendleton, N. (2020). The effects of historical housing policies on resident exposure to intra-urban heat. *Climate*, 8(1), 12
- Getis, A., & Ord, J. K. (1992). The analysis of spatial association by use of distance statistics. *Geographical Analysis*, 24(3)
- Anselin, L. (1995). Local indicators of spatial association — LISA. *Geographical Analysis*, 27(2)
- Benjamini, Y., & Hochberg, Y. (1995). Controlling the false discovery rate. *JRSS B*, 57(1)
- Rey, S. J., & Anselin, L. (2007). PySAL: A Python library of spatial analytical methods
- City of Los Angeles (2019). *LA's Green New Deal* (canopy goals)
- Nelson, R. K., et al. *Mapping Inequality: Redlining in New Deal America* (HOLC maps)

### Introduction references (APA 7, checked online 2026-12-10)
- American Forests. (n.d.). *Tree Equity Score: Methods & data*. https://treeequityscore.org/methodology
- City of Los Angeles. (2019). *L.A.'s Green New Deal: Sustainable City pLAn 2019*. https://plan.mayor.lacity.gov/las-green-new-deal/targets
- City of Los Angeles. (n.d.-a). *Tree Canopy Priority Equity Index* [Data set]. Los Angeles GeoHub. ⚠ Couldn't find this name online; copy the exact title/URL from the dataset page you downloaded
- City of Los Angeles. (n.d.-b). *Get free trees planted at your home or business*. https://lacity.gov/highlights/get-free-trees-planted-your-home-or-business
- Hoffman, J. S., Shandas, V., & Pendleton, N. (2020). The effects of historical housing policies on resident exposure to intra-urban heat: A study of 108 US urban areas. *Climate, 8*(1), 12. https://doi.org/10.3390/cli8010012
- Kondo, M. C., Fluehr, J. M., McKeon, T., & Branas, C. C. (2018). Urban green space and its impact on human health. *International Journal of Environmental Research and Public Health, 15*(3), 445. https://doi.org/10.3390/ijerph15030445
- Locke, D. H., Hall, B., Grove, J. M., Pickett, S. T. A., Ogden, L. A., Aoki, C., Boone, C. G., & O'Neil-Dunne, J. P. M. (2021). Residential housing segregation and urban tree canopy in 37 US cities. *npj Urban Sustainability, 1*, 15. https://doi.org/10.1038/s42949-021-00022-0
- Los Angeles Urban Forest Equity Collective. (2023). *Los Angeles urban forest equity: Assessment, tools, and recommendations*. UCLA Luskin Center for Innovation. https://innovation.luskin.ucla.edu/wp-content/uploads/2024/04/Los-Angeles-Urban-Forest-Equity-Assessment-Tools-and-Recommendations.pdf
- National Weather Service. (n.d.). *Heat safety*. https://www.weather.gov/safety/heat
- Nelson, R. K., Winling, L., et al. (n.d.). *Mapping inequality: Redlining in New Deal America*. American Panorama. https://dsl.richmond.edu/panorama/redlining/
- Nowak, D. J., Hirabayashi, S., Bodine, A., & Greenfield, E. (2014). Tree and forest effects on air quality and human health in the United States. *Environmental Pollution, 193*, 119–129. https://doi.org/10.1016/j.envpol.2014.05.028
- Office of Environmental Health Hazard Assessment (OEHHA). (2021). *CalEnviroScreen 4.0*. California Environmental Protection Agency. https://oehha.ca.gov/calenviroscreen/report/calenviroscreen-40
- Schwarz, K., Fragkias, M., Boone, C. G., Zhou, W., McHale, M., Grove, J. M., O'Neil-Dunne, J., McFadden, J. P., Buckley, G. L., Childers, D., Ogden, L., Pincetl, S., Pataki, D., Whitmer, A., & Cadenasso, M. L. (2015). Trees grow on money: Urban tree canopy cover and environmental justice. *PLOS ONE, 10*(4), e0122051. https://doi.org/10.1371/journal.pone.0122051
- Sun, F., Walton, D. B., & Hall, A. (2015). A hybrid dynamical–statistical downscaling technique. Part II: End-of-century warming projections predict a new climate state in the Los Angeles region. *Journal of Climate, 28*(12), 4618–4636. https://doi.org/10.1175/JCLI-D-14-00197.1
- Ziter, C. D., Pedersen, E. J., Kucharik, C. J., & Turner, M. G. (2019). Scale-dependent interactions between tree canopy cover and impervious surfaces reduce daytime urban heat during summer. *Proceedings of the National Academy of Sciences, 116*(15), 7575–7580. https://doi.org/10.1073/pnas.1817561116
