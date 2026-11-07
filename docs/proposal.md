# Proposal for NRES598 Final Project

### Proposed Research Question
*In hybrid seed canola (Brassica napus), how does bee visitation vary with distance from honey bee (A. mellifera) hives and leafcutting bee (M. rotundata) shelters, and do these visitation patterns translate in pollen deposition and seed yield?*

### Source Information
*Dataset*: Robinson, Samuel; Cartar, Ralph; Pernal, Stephan et al. (2023). Commodity canola and seed canola visitation and plant data [Dataset]. Dryad. https://doi.org/10.5061/dryad.3n5tb2rn6

*Associated Paper*: Samuel V.J. Robinson, Ralph V. Cartar, Stephen F. Pernal, Riley Waytes, Shelley E. Hoover,
Bee visitation, pollination service, and crop yield in commodity and hybrid seed canola,
Agriculture, Ecosystems & Environment,
Volume 347,
2023,
108396,
ISSN 0167-8809,
https://doi.org/10.1016/j.agee.2023.108396.
(https://www.sciencedirect.com/science/article/pii/S0167880923000555) 

*License of Dataset*: CC0 1.0 Universal Public Domain Dedication 

Dataset has been downloaded into final project repository and examined. 

### Dataset Overview

Dataset size: 3 CSV files - **160 KB**

**What's in the files**
For this project, our primary data of interest is from **seedVisitation.csv** and **seedPlants.csv** since insect visitation was only recorded for the hybrid seed canola flowers. 

- **seedVisitation.csv** has 360 rows: one per observation from 36 fields in 2015-2016. There are 23 columns. The key variables are the distance to hives(`Distance`), distance to leafcutter shelters (`minDist`), the bay (male or female), edge or center positions (`EdgeCent`), visit count by taxon (`lbee`,`hbee`, `otherBee`, `hFly`), flower density (`PlDens`), and pollen counts on 5 stigmas (`Pollen1`-`Pollen5`).

- **seedPlants.csv** has 648 rows: one row per harvested plant, 3 plants per plot. Key variables are vegatative mass (`VegMass`), seed mass (`SeedMass`), pods, aborted flowers (`Missing`), seeds per pod from 5 randomly sampled pods (`PodCount1` - `PodCount5`), and seed mass from 5 randomly samples pods (`PodMass1` - `PodMass5`).

- **commodityPlants.csv** has 802 rows of the same plant measurements as seedPlants.csv but from commodity fields. It has no visitation data, so it won't be used for analysis. 

Problems in Data
- **Wide format**: Pollen counts and pod measurements are spread across five columns each.

- **Structural Missingness**: The male-bay rows have no pollen or plant density data.

- **Unequal observation times**: All 2015 observations were 5 minutes and all 2016 observations were 10 minutes. 

- **Missing Plants**: 42 plant records from 2016 have no measurements at all. 

- **Text-stored times**: `Date` and `StartTime` are stored as text.

### Skills for Analysis

1. **Transformation & Wrangling**: My question links bee visitation to plant yield across data that is stored in separate files at different levels (plots vs. individual plants). This requires pivoting the wide format of pollen and pod columns, aggregating plants to the plot level, and using joins. 

2. **Visualization**: My research question explores how visitation, pollen, and yield change across distances and plot positions in the field. This is best understood through a sequence of exploratory plots and figures tracing each step of the visitation -> pollen -> yield chain.

### Risks and Backup

**Risks**

- **Weak or noisy patterns.** Bee visits were counted in short observation periods, and many plots recorded few or no visits. The reltionships between visitation, pollen, and yield may be hard to see in plots.

- **Understanding the study design.** The experiment has several layers (fields, distances, bays, plot positions, individuals plants). I may need time to understand how the files fit together before combining them.


**Backup Plan**

- **Narrower question**. If linking the files becomes too complication, I could focus solely on the visitation, examining how bee visitis change with distance from their nest sites. 

- **Alternative question with the same dataset**. I could compare how plant size relates to seed yield in commodity versus hybrid seed canolda, using the two plant files.