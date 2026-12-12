# Data dictionary: canol_02_transform_plot.csv

- **File:** `data/processed/canol_02_transform_plo.cstv`
- **Produced by:** `code/02_transform.ipynb`
- **Date produced:** 2026-12-09
- **One row =** one female plot
- **Missing values:** blank cell

| Variable | Description | Type | Units | Allowed values / missing |
|---|---|---|---|---|
| Field | Field ID | integer | | 1-36 |
| Distance | Distance from honey bee hives | integer | m | 5, 20, 100, 250, 400 |
| minDist | Distance to nearest leafcutter bee shelter | float | m | 5-88 |
| EdgeCent | Edge or center of the bay | text | | Edge, Center |
| Date | Sampling date | date | | YYYY-MM-DD; 1 missing |
| StartTime | Observation start time | time | | HH:MM:SS; 1 missing |
| TotalTime | Observation length | float | min | 5 (2015), 10 (2016); 1 missing |
| FlDens | Flower density | float | flowers/m² | 23-428; 2 missing |
| lbee | Leafcutter bee visits | integer | visits | 0-94 |
| hbee | Honey bee visits | integer | visits | 0-215 |
| otherBee | Other bee visits | integer | visits | 0-7 |
| hFly | Hoverfly visits | integer | visits | 0-12 |
| AirTemp | Air temperature | float | °C | 17.3-33.05 |
| WindSp | Wind speed | float | km/h | 2-14; missing for field 29 |
| RH | Relative humidity | float | % | 32.7-75 |
| Year | Sampling year | integer | | 2015, 2016 |
| PlDens | Plant density | float | stems/m² | 11-89; 1 missing |
| lbee_per_min | lbee / TotalTime | float | visits/min | 0-18.6; 1 missing |
| hbee_per_min | hbee / TotalTime | float | visits/min | 0-21.5; 1 missing |
| otherBee_per_min | otherBee / TotalTime | float | visits/min | 0-0.7; 1 missing |
| hFly_per_min | hFly / TotalTime | float | visits/min | 0-1.8; 1 missing |
| pollen_mean | Mean pollen grains across 5 stigmas | float | grains | 0.2-156.8 |
| pollen_median | Median pollen grains across 5 stigmas | float | grains | 0-105 |
| pollen_sd | Standard deviation of pollen across 5 stigmas | float | grains | 0.45-239.7 |
| n_plants | Number of plants averaged | float | count | 1-3; missing for fields 2 and 5 |
| veg_mass | Mean dry plant mass without seeds | float | g | 7.59-107.6; missing for fields 2 and 5 |
| seed_mass | Mean dry seed mass | float | g | 0.35-32.09; missing for fields 2 and 5 |
| pods | Mean number of pods | float | count | 53.7-951.3; missing for fields 2 and 5 |
| aborted | Mean number of aborted flowers | float | count | 8.5-1109; missing for fields 2 and 5 |
| pod_set | Mean of each plant's Pods / (Pods + Missing) | float | proportion | 0.20-0.96; missing for fields 2 and 5 |
| seeds_per_pod | Mean seeds per sampled pod | float | seeds | 5.7-25.3; missing for fields 2 and 5 |
| mass_per_pod | Mean seed mass per sampled pod | float | g | 0.016-0.099; missing for fields 2 and 5 |