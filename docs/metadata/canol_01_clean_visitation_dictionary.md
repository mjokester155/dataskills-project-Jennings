# Data dictionary: canol_01_clean_visitation.csv

- **File:** `data/processed/canol_01_clean_visitation.csv`
- **Produced by:** `code/01_clean.ipynb`
- **Date produced:** 2026-12-07
- **One row =** one observation spot (Field × Distance × Bay × EdgeCent); 360 rows, 27 columns
- **Missing values:** blank cell

| Variable | Description | Type | Units | Allowed values / missing |
|---|---|---|---|---|
| Field | Field ID | integer | | 1-36 |
| Distance | Distance from honey bee hives | integer | m | 5, 20, 100, 250, 400 |
| minDist | Distance to nearest leafcutter bee shelter | float | m | 5-88 |
| Bay | Male (M) or female (F) bay | text | | M, F |
| EdgeCent | Edge or center of the bay | text | | Edge, Center |
| Date | Sampling date | date | | YYYY-MM-DD; 1 missing |
| StartTime | Observation start time | time | | HH:MM:SS; 1 missing |
| TotalTime | Observation length | float | min | 5 (2015), 10 (2016); 1 missing |
| FlDens | Flower density | float | flowers/m² | 6-428; 2 missing |
| lbee | Leafcutter bee visits | integer | visits | 0-94 |
| hbee | Honey bee visits | integer | visits | 0-215 |
| otherBee | Other bee visits | integer | visits | 0-7 |
| hFly | Hoverfly visits | integer | visits | 0-39 |
| AirTemp | Air temperature | float | °C | 17.3-33.05 |
| WindSp | Wind speed | float | km/h | 2-14; missing for field 29 |
| RH | Relative humidity | float | % | 32.7-75 |
| Year | Sampling year | integer | | 2015, 2016 |
| PlDens | Plant density | float | stems/m² | 11-89; missing for male bays and 1 female row |
| Pollen1 | Pollen grains on stigma 1 | float | grains | 0-236; missing for male bays |
| Pollen2 | Pollen grains on stigma 2 | float | grains | 0-325; missing for male bays |
| Pollen3 | Pollen grains on stigma 3 | float | grains | 0-485; missing for male bays |
| Pollen4 | Pollen grains on stigma 4 | float | grains | 0-271; missing for male bays |
| Pollen5 | Pollen grains on stigma 5 | float | grains | 0-578; missing for male bays |
| lbee_per_min | lbee / TotalTime | float | visits/min | 0-18.6; 1 missing |
| hbee_per_min | hbee / TotalTime | float | visits/min | 0-21.5; 1 missing |
| otherBee_per_min | otherBee / TotalTime | float | visits/min | 0-0.7; 1 missing |
| hFly_per_min | hFly / TotalTime | float | visits/min | 0-3.9; 1 missing |