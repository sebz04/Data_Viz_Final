# Presentation Script: Where Should Los Angeles Plant Trees First?

Script for `presentation/LA_Tree_Planting_Priority.pptx` (14 slides). Every slide has three parts:

- **On the slide:** what the audience sees
- **What to say:** the spoken script (read it aloud, or use it as a guide)
- **If asked:** more detail on each part of the slide, for questions

**Timing:** the talk should run 7–10 minutes. The spoken scripts add up to about 1,340 words, roughly **9–9.5 minutes** at a normal pace (140 words per minute). If a rehearsal runs long, shorten Slides 4, 5 and 13 first; their details can wait for questions. Every team member must present, so fill in a name for each block below.

| Block | Slides | Time | Speaker |
|---|---|---|---|
| Problem and questions | 1–3 | ~1:45 | [Name] |
| Data and method | 4–6 | ~2:00 | [Name] |
| Results | 7–10 | ~3:00 | [Name] |
| City comparison, action, limits | 11–14 | ~2:15 | [Name] |

All numbers come from `outputs/` (notebooks 01 and 02, run 2026-12-10).

---

## Slide 1: Where Should Los Angeles Plant Trees First? (~0:20)

**On the slide**
- Title and subtitle: "A spatial analysis of tree canopy, heat, health and vulnerability across 1,096 census tracts"
- Course and date
- Image: the main "where to plant first" map (hot-spot tracts in red, first-wave tracts outlined)

**What to say**
> Good afternoon. Our project asks a simple question with real consequences: if Los Angeles can only plant so many trees, where should it plant them first? We looked at 1,096 census tracts across the City and combined tree canopy, heat, asthma, air pollution and social vulnerability to find the neighborhoods that need shade the most.

**If asked**
- **The map in the background** is our final result (it's shown again on Slide 10). Red tracts are statistically significant clusters of high planting need. Black outlines are the 20 "first-wave" tracts.
- **Why "first":** the City already plants trees. The real question is the *order*. Budgets, crews and planting seasons are limited, so ranking places matters.

---

## Slide 2: Shade is unequal, and so is the harm (~0:45)

**On the slide**
- Three points: (1) trees cool streets; (2) canopy follows income and history; (3) car-free, low-income residents feel it most
- Two numbers: canopy ranges from **1.5% to 51%** across tracts; **3.86 million** residents analyzed
- Decision maker: **StreetsLA Urban Forestry Division**, with **City Plants** as the planting partner

**What to say**
> Trees cool streets in two ways: their shade, and the water they release through their leaves. That matters because heat is the deadliest weather hazard in the U.S. But shade in LA isn't shared evenly. Across the City's tracts, canopy ranges from just 1.5% to over 50%. Wealthier neighborhoods have more trees, and neighborhoods that were redlined in the 1930s still have fewer trees today. The people who feel this most are low-income residents without a car, who walk and wait for the bus in the sun. Our audience is StreetsLA's Urban Forestry Division, which manages the City's street trees, and City Plants, its planting partner.

**If asked**
- **Trees cool streets:** canopy can more than offset the warming from pavement, and the effect is strongest at the scale of a city block (Ziter et al., 2019, *PNAS*). Shade is local, so *where* trees go matters.
- **Deadliest weather hazard:** the National Weather Service calls heat the leading weather-related killer in the U.S.
- **Income ("luxury effect"):** a study of seven U.S. cities, including LA, found canopy rises with household income in every one of them (Schwarz et al., 2015, *PLOS ONE*).
- **History (redlining):** in the 1930s, the federal Home Owners' Loan Corporation (HOLC) graded neighborhoods A–D, often by race. Across 37 metro areas, former "D" (redlined) areas average about 23% canopy today vs. about 43% in former "A" areas (Locke et al., 2021). They are also hotter (Hoffman et al., 2020).
- **1.5%–51%:** tract-level canopy from the Tree Equity Score. The median is 11.8% and the mean 13.4%.
- **Car-free residents:** 20% of households in our hot spots have no car, vs. 6% in cold spots (Slide 8).
- **Why StreetsLA and City Plants:** StreetsLA (the Bureau of Street Services) maintains street trees in the public right-of-way. City Plants is the City's public-private partnership, funded by LADWP, that gives residents free street and yard trees. The policy hook is LA's Green New Deal (2019), which set a goal of increasing canopy in areas of greatest need by at least 50% by 2028. Our analysis helps define "areas of greatest need."

---

## Slide 3: Four questions, one city (~0:40)

**On the slide**
- Q1: Is planting need clustered? → Global Moran's I
- Q2: Where are the high-need clusters, and who lives there? → Getis-Ord Gi* + demographics
- Q3: Which tracts first, given need and room to plant? → street trees per street km
- Q4: Do we agree with the City's own index? → cross-tab + weight sensitivity
- Study area note: tracts with ≥50% of their area in the City (1,110); 1,096 analyzed
- Image: tree canopy map by census tract

**What to say**
> We asked four questions. First, is need clustered, or scattered across the city? Second, if it's clustered, where are the clusters and who lives in them? Third, which tracts should be planted first, given both need and how many street trees they already have? And fourth, do our results agree with the City's own priority index? Our study area is every census tract that's at least half inside the City of Los Angeles. That's 1,110 tracts, and 1,096 after we dropped 14 with almost no residents. You can already see the pattern on this canopy map: the darkest green is in the hills and on the Westside, and the lightest is in South and East LA.

**If asked**
- **Why each method:** Moran's I tests *whether* clustering exists (one number for the whole city). Gi* shows *where* the clusters are. LISA (Slide 9) also finds outliers. Street trees per km measures room to plant. The cross-tab compares us with the City.
- **The ≥50% rule:** tracts on the City's edge are partly in other cities. Keeping tracts that are at least half inside avoids counting places the City doesn't serve, without losing edge neighborhoods.
- **14 dropped tracts:** fewer than 200 residents or missing data. These are mostly parks, the airport and industrial land, where per-person rates are unstable.
- **Why census tracts:** the health (CDC PLACES) and vulnerability (CDC/ATSDR SVI) data are only published at the tract level.
- **The map:** white holes inside the City outline are separate cities (e.g., Beverly Hills, Culver City, Santa Monica). Gray tracts have no canopy data. The darkest class runs from 17.6% to 52% canopy, the lightest from 1.5% to 7.7%.

---

## Slide 4: Ten sources, one analysis-ready layer (~0:45)

**On the slide**
- Flowchart of processing steps (raw sources → analysis layer)
- Area-weighted overlay: CalEnviroScreen moved from 2010 to 2020 tracts (`gpd.overlay`)
- Spatial join: 538,296 street trees counted per tract (`gpd.sjoin`)
- Road overlay: 13,902 km of streets → trees per street km
- One projection: California Albers (EPSG:3310)

**What to say**
> We combined ten public datasets into one layer. Three geoprocessing steps did most of the work. First, CalEnviroScreen, the state's pollution data, still uses the 2010 census tracts, so we overlaid the old tracts on the new ones and gave each new tract an area-weighted average. Second, we spatially joined more than half a million street tree points to the tracts they fall in. Third, we cut the road network by tract to get kilometers of street, so we could measure street trees per kilometer, a rate rather than a raw count. Everything was projected to California Albers, so areas and distances are in meters.

**If asked**
- **The ten sources:** City boundary and neighborhoods (LA GeoHub), 2020 census tracts and roads (Census TIGER/Line 2024), CDC PLACES 2025 (asthma), CDC/ATSDR SVI 2022 (poverty, no vehicle, age, minority), American Forests Tree Equity Score (canopy, heat, shade, HOLC grade), CalEnviroScreen 4.0 (PM2.5, diesel, traffic, asthma ER visits), LA street trees (540,668 points, from the `stiles/la-trees` GitHub repository), and the City's Tree Canopy Priority Equity Index (used only for comparison). Full table: `outputs/tables/data_sources.csv`.
- **Area-weighted overlay, step by step:** intersect 2010 and 2020 tracts, compute each piece's share of the 2020 tract's area, and take the weighted mean. It assumes values are spread evenly within each old tract (a limitation).
- **Study area selection:** also an overlay. We intersected tracts with the City boundary and kept tracts with ≥50% of their area inside.
- **Tree Equity Score:** published for 2,664 block groups in our area. We averaged them up to tracts, weighted by population, so empty block groups count less.
- **Street trees:** 538,296 of the 540,668 points fall in study-area tracts; the rest are outside them. The 13,902 km of streets covers all 1,110 study tracts (13,520 km in the 1,096 analyzed).
- **Neighborhood names:** a point inside each tract (`representative_point`) was joined to the nearest City neighborhood polygon (`gpd.sjoin_nearest`).
- **Cleaning:** −999 codes set to missing. Tract IDs zero-padded to 11 digits (`zfill(11)`) so joins match. 3–8 tracts are missing per variable.
- **Why EPSG:3310:** an equal-area projection in meters for California. Web Mercator or latitude/longitude would distort areas and lengths.

---

## Slide 5: Five criteria become one priority score (~0:40)

**On the slide**
- Five criteria: canopy need (low canopy %), heat (heat disparity vs. urban average), asthma (adult prevalence), pollution (PM2.5, diesel PM, traffic), vulnerability (poverty <150%, no vehicle)
- Percentile within city → equal weights → score 0–100
- Image: maps of the five criteria

**What to say**
> To measure need, we used five criteria: low canopy, heat, asthma, air pollution, and social vulnerability, meaning poverty and households without a car. Each criterion is a rate or a percentage, not a count, and we turned each into a percentile within the city, so every criterion is on the same 0-to-1 scale. Then we averaged them with equal weights to get a priority score from 0 to 100. On the maps you can see the criteria overlap: South and Southeast LA and the urban core score high on almost all of them, and the Valley is very hot.

**If asked**
- **Why these five:** they cover need (canopy), exposure (heat, pollution), harm (asthma) and ability to cope (poverty, no car).
- **Why percentiles:** the criteria have different units (%, °-type index, µg/m³). Percentile ranks put them on one scale and limit the pull of extreme values.
- **Score:** ranges from 8 to 92 across tracts, mean 50.
- **Heat disparity:** from the Tree Equity Score. It measures how much hotter a block group's surface temperature is than the urban-area average. The data dictionary gives no unit, so we don't present it as °F.
- **Asthma:** CDC PLACES adult asthma prevalence. It's modeled, partly from demographics. We also checked CalEnviroScreen's observed asthma ER visit rate, which is even more strongly tied to low canopy (Spearman −0.41 vs. −0.25).
- **Pollution:** average of the percentiles of PM2.5, diesel PM and traffic. Traffic turned out to be unrelated to canopy (correlation ≈ 0).
- **Rates, not counts:** the assignment requires this. Counts just track population, so big tracts would always look worse.
- **Equal weights:** a value judgment. Slide 11 shows the results barely change with other weights.
- **How the criteria move together (Spearman correlations with canopy):** poverty −0.57, no vehicle −0.50, asthma ER visits −0.41, diesel PM −0.41, PM2.5 −0.35, heat −0.34.

---

## Slide 6: Need is clustered, not scattered (~0:35)

**On the slide**
- **0.747:** Moran's I for the priority score (p = 0.001, 999 permutations)
- "Low canopy sits next to…": high poverty −0.43, high heat −0.36, high PM2.5 −0.21, high asthma −0.20 (bivariate Moran's I, all p = 0.001)

**What to say**
> Our first question was whether need is clustered. Moran's I measures that: zero means a random pattern, and one means neighbors are perfectly alike. Our priority score has a Moran's I of 0.75, which is very strong. In none of 999 random shuffles of the map did we see a pattern this clustered. We also checked the pairs: low-canopy tracts sit next to tracts with high poverty, high heat, high pollution and high asthma. So the answer to question one is yes. Need is concentrated, which means the City can target whole neighborhoods.

**If asked**
- **Neighbors:** Queen contiguity (tracts sharing an edge or a corner are neighbors), row-standardized, about 5.9 neighbors on average. Tracts with no neighbor ("islands") were linked to their nearest tract.
- **p = 0.001:** with 999 permutations, the smallest possible p-value is 1/1,000. None of the shuffled maps was as clustered as the real one.
- **All variables are clustered:** canopy 0.721, heat 0.886, asthma 0.686, PM2.5 0.928, poverty 0.597 (all p = 0.001). PM2.5 is the highest because it's interpolated from a few monitors, so it's smooth by construction.
- **Bivariate Moran's I:** relates canopy in a tract to the *neighbors'* values of another variable. A negative value means low canopy sits next to high poverty or heat, and vice versa.
- **Why this matters for policy:** clustered need supports neighborhood-scale programs (crews, outreach, watering routes) instead of scattered single tracts.

---

## Slide 7: 279 hot-spot tracts hold 1 in 4 residents (~0:50)

**On the slide**
- Image: priority score map and Gi* hot and cold spot map
- **1.04 million** residents in 95%+ hot spots (27% of the city analyzed)
- **203 of 279** hot-spot tracts still significant after FDR correction
- Two regions: South/Southeast LA + urban core; Van Nuys / Panorama City in the Valley

**What to say**
> Moran's I tells us clustering exists, but not where. For that we used the Getis-Ord Gi* statistic, which finds groups of high-need tracts too large to be chance. 279 tracts are hot spots at 95% confidence or more, and they are home to 1.04 million people, more than one in four residents. Even after a stricter correction for testing a thousand tracts at once, 203 of them stay significant. There are two hot-spot regions. The big one is South and Southeast LA and the urban core: Boyle Heights, Westlake, Pico-Union, Downtown's Wholesale District, down to Watts. The second surprised us: Van Nuys and Panorama City in the San Fernando Valley, which are often left out of equity discussions.

**If asked**
- **How Gi\* works:** it compares the sum of a tract's and its neighbors' scores with the city average. A high positive z-score means a cluster of high values. p-values come from 999 permutations.
- **Counts:** 174 hot spots at 99%, 105 at 95%, and another 46 at 90%. Cold spots: 262 at 95%+ (Westside, Santa Monica Mountains, north Valley foothills).
- **FDR correction:** testing ~1,100 tracts at p < 0.05 would flag ~55 by chance alone. The Benjamini–Hochberg false discovery rate correction controls for that. 203 of 279 survive it.
- **Communities with the most hot-spot residents:** Boyle Heights (22 tracts, 76K), West Vernon (14, 54K), Florence-Firestone (13, 53K), Vernon Central (11, 49K), Van Nuys (10, 47K).
- **Why Van Nuys:** the Valley is the hottest part of the city. Add low canopy and high poverty, and it clusters.
- **White areas on the map:** tracts with <200 residents or missing data.
- **Florence-Firestone:** mostly unincorporated County land, but the City's neighborhood layer has a Florence-Firestone polygon. Our tracts are ≥50% inside the City.

---

## Slide 8: Hot spots are worse off on every measure (~0:45)

**On the slide**
- **74 vs. 33:** asthma ER visits per 10,000 (hot vs. cold spots)
- **19 vs. 46:** street trees per street km
- **≈243,000** children under 18 living in hot spots
- Note: hot spots have a lower share of adults 65+ (10% vs. 18%)

**What to say**
> So who lives in the hot spots? Compared with the cold spots, they have more than twice the rate of asthma emergency visits, and fewer than half as many street trees per kilometer. About 243,000 children live there, and children are especially sensitive to heat. Hot spots have less than half the canopy, 8.5% versus about 21%. Forty percent of residents are low-income, versus 13%. And on average, 44% of residents live in areas that were redlined in the 1930s, versus 15% in cold spots. To be fair, one measure goes the other way: hot spots have a smaller share of older adults.

**If asked**

Full comparison (tract averages, 95%+ hot spots vs. cold spots):

| Measure | Hot spots | Cold spots |
|---|---|---|
| Tracts / residents | 279 / 1.04M | 262 / 0.88M |
| Tree canopy | 8.5% | 20.6% |
| Heat disparity | +4.3 | −4.1 |
| Area shaded at 3 p.m. | 20% | 33% |
| Asthma ER visits (per 10,000, age-adjusted) | 74.3 | 32.6 |
| Adult asthma | 10.0% | 9.0% |
| Diesel PM | 0.49 | 0.19 |
| Below 150% of poverty | 39.8% | 13.5% |
| No vehicle | 20.1% | 6.0% |
| Minority | 90.7% | 46.1% |
| Under 18 | 22.6% | 16.9% |
| 65+ | 10.3% (≈104K people) | 17.6% |
| Residents in HOLC "D" areas | 44% | 15% |
| Street trees per km | 19.5 | 45.9 |

- **Redlining:** 42% of hot-spot tracts lie mostly (≥50%) in former grade D areas, vs. 15% of cold-spot tracts. HOLC grades come with the Tree Equity Score data (originally from *Mapping Inequality*).
- **Adult asthma is close (10.0 vs. 9.0%)** because PLACES is modeled and smooth. The observed ER visit rate shows the real gap.
- **Older adults:** 104,000 adults 65+ still live in hot spots, even though their share is lower.
- **These are tract averages** (not population-weighted). They describe places, not individuals (ecological fallacy).

---

## Slide 9: Six high-need pockets a cluster map would miss (~0:35)

**On the slide**
- LISA confirms the clusters (272 High-High, 256 Low-Low) and adds High-Low outliers
- Table: Miracle Mile, Granada Hills, Glassell Park, Highland Park, Melrose, Mt. Washington, with priority score, canopy and street trees/km
- Image: LISA cluster map
- Highland Park stands out: only 4.4 street trees per km

**What to say**
> As a check, we ran a second local test, LISA. Its High-High clusters line up closely with our hot spots, which confirms them. But LISA also finds something a cluster map misses: outliers. These six tracts have high need but sit among better-off neighbors, in Miracle Mile, Granada Hills, Glassell Park, Highland Park, Melrose and Mount Washington. A program that only follows the clusters would skip them. Highland Park is the clearest case: just 4.4 street trees per kilometer.

**If asked**
- **The four LISA types:** High-High (high need among high need), Low-Low, High-Low (high need among low-need neighbors), Low-High (low need among high-need neighbors). Counts: 272, 256, 6, 7. 555 tracts are not significant (p < 0.05, 999 permutations).
- **Why both Gi\* and LISA:** Gi* only finds clusters. LISA also separates outliers. Using both makes the clusters more credible and catches isolated need.
- **Outlier values:** priority scores 50–57 (city mean 50), canopy 7.5–13.2%. Miracle Mile 30.3 trees/km, Granada Hills 23.9, Glassell Park 37.4, Highland Park 4.4, Melrose 31.0, Mt. Washington 19.1.
- **Low-High (7 tracts):** better-off tracts inside high-need areas. These are lower priority.

---

## Slide 10: Where to plant first (~0:50)

**On the slide**
- First wave = hot-spot tracts with fewer street trees than the city median (35 per km), ranked by priority. 224 of 279 hot spots qualify; start with the top 20
- Ranked list: (1) Wholesale District, 5 tracts, canopy 1.5–6%; (2) University Park, priority 87–88, 0.4–1 trees/km; (3) Vermont Vista / Knolls, 0–0.2 trees/km; (4) Florence-Firestone, 3 tracts, 0–8 trees/km; (5) Watts, Harvard Park, Westlake, priority 82–89
- Image: main map, hot spots with first-wave tracts outlined

**What to say**
> This is our main result. Need alone doesn't tell you where a new tree adds the most. A street that already has trees has less room and less to gain. So we defined a "first wave": hot-spot tracts with fewer street trees than the city median, ranked by priority. 224 of the 279 hot spots qualify, so most hot spots also lack street trees. We recommend starting with the top 20, outlined on the map. That's five tracts in the Wholesale District with as little as 1.5% canopy, University Park, Vermont Vista and Vermont Knolls, Florence-Firestone, Watts, Harvard Park and Westlake. Several of these tracts have essentially no street trees at all.

**If asked**
- **City median:** 35.2 street trees per km of street. The hot-spot average is 19.5.
- **Zero or near-zero street trees:** one tract each in Vermont Knolls, Florence-Firestone and Westlake has 0 per km. Century Palms/Cove 0.08, Vermont Vista 0.24, University Park 0.43.
- **The full top 20** (`outputs/tables/first_wave_planting_tracts.csv`): Wholesale District ×5, University Park ×2, Harvard Park ×2, Florence-Firestone ×3, Watts, Van Nuys, Boyle Heights, Century Palms/Cove, Vermont Vista, Exposition Park, Vermont Knolls, Westlake. Priority scores 82–92.
- **Highest-priority tract:** Wholesale District, score 91.8, 3.7% canopy, 6.9 trees/km.
- **Is "few street trees" the same as "room to plant"?** Not exactly. We don't have sidewalk width, utilities or concrete data. Few trees means room *if* the parkway exists, so planting crews must still survey each site. Adding plantable-space data is our first next step.
- **Map details:** Esri gray basemap, 10 km scale bar, north arrow. Hot-spot shades: 99%, 95%, 90%.

---

## Slide 11: We agree with the City, and flag 109 tracts it underrates (~0:45)

**On the slide**
- Cross-tab: our Gi* class vs. the City's rating. Hot spot 99%: 106 Very High, 7 High, 31 Medium, 0 Low. Hot spot 95%: 45, 12, 32, 0. Cold spot 99%: 1, 4, 44, 82
- Agreement: no hot spot is rated "Low" by the City
- Gap: 109 hot-spot tracts (347,000 residents) rated only Medium or not rated
- Sensitivity: rank correlation 0.96–0.99 under 3 other weightings; 86–91% of top-20% tracts unchanged

**What to say**
> Our fourth question was how we compare with the City's own Tree Canopy Priority Equity Index. Mostly we agree. None of our hot spots is rated "Low" by the City, and most of our strongest hot spots are rated "Very High." But 109 of our hot-spot tracts, home to 347,000 people, are rated only Medium or aren't rated at all: places like Westlake, Pico-Union, Panorama City, North Hollywood and Downtown. We think the City may be underrating these dense, low-canopy neighborhoods. We also tested whether our results depend on how we weighted the five criteria. They don't. Under three different weightings, the same places come out on top.

**If asked**
- **Breakdown of the 109:** 63 rated Medium and 46 not rated. Westlake: 8 Medium, 3 not rated. Pico-Union: all 12 Medium. Panorama City and North Hollywood: 6 Medium each. Wholesale District, West Vernon and Downtown: mostly not rated.
- **"Not rated":** the City's index covers 1,009 tracts; 885 matched our study area. The table counts only tracts in both datasets, so rows don't add up to 174 / 105 (30 + 16 hot-spot tracts are unrated).
- **Overall agreement:** 170 of 279 hot spots (61%) are rated High or Very High.
- **Why we might differ:** our score includes asthma and air pollution data. Check the City index's methodology before saying it leaves these out.
- **Five of our top 20 first-wave tracts are in the gap:** three Wholesale District tracts not rated, plus one tract each in University Park and Westlake rated Medium.
- **The three alternative weightings:**
  - Canopy double: 1/3 canopy, 1/6 for each of the other four
  - Health focus: 0.20 canopy, 0.10 heat, 0.35 asthma, 0.25 pollution, 0.10 vulnerability
  - Equity focus: 0.20 canopy, 0.20 heat, 0.10 asthma, 0.10 pollution, 0.40 vulnerability
- **Sensitivity numbers:** rank correlations 0.985, 0.961 and 0.978. Top-20% overlap 91%, 86% and 86%.

---

## Slide 12: Call to action: StreetsLA and City Plants (~0:45)

**On the slide**
1. Plant the 20 first-wave tracts first (Slide 10)
2. Then expand across both hot-spot regions (Slide 7)
3. Ask City Planning to re-rate the gaps (Slide 11)
4. Add the six outliers to the list (Slide 9)
5. Fund watering and upkeep, not only planting (Slide 8)

**What to say**
> So here's what we recommend to StreetsLA and City Plants. First, plant the 20 first-wave tracts: the highest need and almost no street trees. Second, expand across both hot-spot regions, starting with South LA and the urban core, then Van Nuys and Panorama City. Third, ask City Planning to re-rate the neighborhoods its index underrates, and to cover the Downtown tracts it doesn't rate. Fourth, add the six outlier tracts, like Highland Park, so they don't fall through the cracks. And fifth, fund watering and upkeep, not just planting. Forty percent of hot-spot residents are low-income and one in five households has no car, so young trees there won't survive on volunteer watering alone.

**If asked**
- **Each step comes from a result:** first wave (Slide 10), regions (Slide 7), City gap of 109 tracts / 347K people (Slide 11), outliers (Slide 9), poverty and no-car rates (Slide 8).
- **Why upkeep matters:** young street trees need regular watering for their first few years. Programs that only hand out trees depend on residents to water them, which is harder for low-income, car-free households.
- **A sixth step (in the paper):** rerun the notebooks when new canopy and SVI data are released, to track progress toward the Green New Deal canopy goal.
- **Cost:** we didn't estimate it. A cost-benefit analysis is in our next steps.

---

## Slide 13: Limitations and next steps (~0:35)

**On the slide**
- Limits: data years differ; PLACES asthma is modeled; PM2.5 is smoothed; street trees = public right-of-way only; tract averages (MAUP, ecological fallacy); correlation, not causation
- Next: sidewalk width and impervious surface; block-group level; GWR; measured land-surface temperature; track canopy change and tree survival; engage residents, plan for green-gentrification risk

**What to say**
> Our analysis has limits. The datasets come from different years, the asthma data are partly modeled, and air pollution is a smooth regional estimate. The street tree data only cover public streets, and we don't know how much room each sidewalk really has. And this is correlation, not causation. Next, we'd add sidewalk and pavement data to see where trees physically fit, work at the block-group level to target individual streets, and talk with residents, including about the risk that new greenery raises rents.

**If asked**
- **Data years:** CalEnviroScreen 2021 (on 2010 tracts), SVI 2022 (survey data 2018–22), PLACES 2025, Tree Equity Score latest release.
- **Modeled asthma:** PLACES uses demographics in its model, so part of its link with poverty is built in. That's why we also show observed ER visits.
- **PM2.5:** interpolated from monitors (Moran's I 0.93), so it shows a regional gradient, not street-level hot spots.
- **MAUP (modifiable areal unit problem):** results could change with other units (block groups) or another inclusion rule.
- **Ecological fallacy:** tract averages don't describe individual residents.
- **Significance:** hot spots use p < 0.05 without correction. 203 of 279 survive the FDR correction.
- **GWR / MGWR:** tests whether the canopy–heat or canopy–asthma relationship differs across the city (e.g., Valley vs. South LA).
- **Green gentrification:** new green space can raise property values and displace residents (Wolch et al., 2014, "just green enough"). Planting should come with community engagement and anti-displacement policy.

---

## Slide 14: Thank you. Questions? (~0:15)

**On the slide**
- 1.04M residents live in high-need clusters
- 44% of them in formerly redlined areas
- Start with 20 tracts that have almost no street trees
- Image: priority score and hot-spot maps

**What to say**
> To sum up: about a million Angelenos live in clusters of high need for shade, many of them in neighborhoods redlined almost a century ago. The City can start with 20 tracts that today have almost no street trees. Thank you. We're happy to take questions.

**If asked:** see the Q&A guide below.

---

## Q&A quick reference

| Likely question | Short answer |
|---|---|
| Why these five criteria and equal weights? | They cover need, exposure, harm and ability to cope. Other weightings give rank correlations of 0.96–0.99 and keep 86–91% of the top tracts (Slide 11). |
| Is the asthma link just poverty? | Partly, because PLACES is modeled. Observed ER visits are even more strongly tied to low canopy (−0.41). |
| Why Gi\* *and* LISA? | Gi* finds clusters. LISA confirms them and finds the 6 outliers. |
| Did you use rates, not counts? | Yes: every input is a percentage or rate, turned into a percentile. |
| How do you know it isn't random? | Moran's I 0.747, p = 0.001 (999 permutations). 203 hot spots survive the FDR correction. |
| How does this compare with the City? | No hot spot is rated Low. 109 hot-spot tracts (347K people) are rated Medium or not rated. |
| Why is Van Nuys a hot spot? | The Valley is the hottest part of the city, plus low canopy and poverty. |
| Isn't Florence-Firestone unincorporated? | Mostly, but the City's neighborhood layer has a polygon by that name. Our tracts are ≥50% inside the City. |
| What was the geoprocessing? | Area-weighted overlay (2010 → 2020 tracts), spatial join of 538K tree points, road overlay for street km, overlay to select study tracts. |
| Why tracts, not block groups? | Health and SVI data are tract-level. We averaged block-group canopy up to tracts, weighted by population. |
| Why not count private trees? | The inventory only covers the public right-of-way. Canopy % (from imagery) does include private trees. |
| Won't trees cause gentrification? | It's a real risk. Pair planting with community input and anti-displacement policy. |
| Is the heat measure in °F? | No unit is given. It's a surface-temperature difference from the urban average, so we compare it in relative terms. |
| What would you do with more time? | Plantable-space data, block-group analysis, GWR, and measured temperatures. |
