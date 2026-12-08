# Data dictionary: canol_01_clean_plant.csv

- **File:** `data/processed/canol_01_clean_plant.csv`
- **Produced by:** `code/01_clean.ipynb`
- **Date produced:** 2026-12-07
- **One row =** one harvested plant from a female-bay plot; 606 rows, 21 columns
- **Missing values:** blank cell
- **Removed:** 42 plants with no measurements (all of fields 2 and 5; 6 plants in field 4)

| Variable | Description | Type | Units | Allowed values / missing |
|---|---|---|---|---|
| Year | Sampling year | integer | | 2015, 2016 |
| Field | Field ID | integer | | 1-36 (no fields 2 or 5) |
| Distance | Distance from honey bee hives | integer | m | 5, 20, 100, 250, 400 |
| EdgeCent | Edge or center of the bay | text | | Edge, Center |
| Plant | Plant number within the plot | integer | | 1, 2, 3 |
| VegMass | Dry plant mass without seeds | float | g | 1.18-144.32 |
| SeedMass | Dry seed mass | float | g | 0.015-60.77 |
| Branch | Number of primary branches | float | count | 2-15; 1 missing |
| Pods | Number of pods | float | count | 10-1410; 1 missing |
| Missing | Number of aborted flowers | float | count | 1-1816; 6 missing |
| PodCount1 | Seeds in sampled pod 1 | float | seeds | 1-38; 3 missing |
| PodMass1 | Seed mass of sampled pod 1 | float | g | 0.0014-0.1871; 4 missing |
| PodCount2 | Seeds in sampled pod 2 | float | seeds | 1-35; 3 missing |
| PodMass2 | Seed mass of sampled pod 2 | float | g | 0.0021-0.1637; 4 missing |
| PodCount3 | Seeds in sampled pod 3 | float | seeds | 1-36; 3 missing |
| PodMass3 | Seed mass of sampled pod 3 | float | g | 0.0006-0.1663; 4 missing |
| PodCount4 | Seeds in sampled pod 4 | float | seeds | 1-37; 4 missing |
| PodMass4 | Seed mass of sampled pod 4 | float | g | 0.0014-0.1699; 5 missing |
| PodCount5 | Seeds in sampled pod 5 | float | seeds | 1-38; 7 missing |
| PodMass5 | Seed mass of sampled pod 5 | float | g | 0.0005-0.173; 5 missing |
| pod_set | Pods / (Pods + Missing) | float | proportion | 0.14-1.00; 6 missing |