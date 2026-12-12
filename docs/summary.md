# Summary

## 1. Question
In hybrid seed canola (*Brassica napus*), how does bee visitation vary with distance from honey bee (*A. mellifera*) hives and leafcutting bee (*M. rotundata*) shelters, and do these visitation patterns translate into pollen deposition and seed yield?

Hybrid seed canola is grown in alternating male and female bays. The female plants are male-sterile, so they cannot pollinate themselves, and seed production depends on bees carrying pollen from the male bays to the female bays. Growers bring in two managed pollinators for this: honey bees, whose hives are placed at the edge of the field, and leafcutter bees, whose shelters are placed inside the field. Because the two species nest in different places, distance means something different for each one. If visitation drops off with distance from a nest site, plots far from hives or shelters might receive less pollen and produce less seed. Knowing whether that happens is useful for deciding where to place hives and shelters.

## 2. Data Overview
- `seedVisitation.csv` has 360 rows: one per observation from 36 fields in 2015-2016. There are 23 columns. Columns include visit counts by taxon, distance from honey bee hives (`Distance`), distance tot he nearest leafcutter shelter (`minDist`), bay, edge or center position, weather, flower density, plant density, and pollen counts on 5 stigmas.

- `seedPlants.csv` has 648 rows: one row per harvested plant, 3 plants per plot.There are 20 columns. Columns include vegatative mass, seed mass, number of pods, aborted flowers, and seed counts and seed masses for 5 sampled pods.

- `commodityPlants.csv` has 802 rows of plant data from commodity canola fields. It has no visitation data, so it was not used in analysis. 

There were several quality problems in the dataset:

- Pollen counts and pod measurements were spread across 5 columns each.
- Observations lasted 5 minutes in 2015 and 10 minutes in 2016, so raw counts were not comparable between years and had to be converted to visits per minute.
- Male-bay rows have no pollen or plant density data. This is by design, since those measurements were only taken in female bays.
- 42 plant records had no measurements at all.
- One visitation row was missing its date, start time, and observation length.
- `Date` and `StartTime` were stored as text.
- Most visit counts were zero, and pollen counts were very skewed, with a few stigmas carrying hundreds of grains.
- The two years sampled different distances from the hives (20 m only in 2015, 250 m only in 2016).

## 3. Featured skills

**Transformation and wrangling.** My question connects data stored at two different levels: visitation and pollen were recorded once per plot, while yield was recorded on individual plants. The pollen and pod measurements were also spread across five columns each. In `code/02_transform.ipynb`, I reshaped these columns into long format and summarized them, giving pollen per plot (section 2) and seeds and seed mass per pod for each plant (section 3). I then averaged the plants in each plot (section 4) and joined the result to the female-bay visitation data, checking that every plot matched exactly once (section 5). The final table, `data/processed/canol_02_transform_plot.csv`, puts visitation, pollen, and yield side by side for all 216 female plots, which is what made it possible to follow the question from one step to the next.

**Visualization.** Because most visit counts were zero and pollen counts were heavily skewed, patterns were hard to see from summary numbers alone. In `code/03_graph.ipynb`, I plotted each link in the chain: visitation against distance for each bee species (sections 2 and 3), pollen against visitation and distance (section 4), and pod set against pollen (section 5). The two publication figures showed that plots farthest from the hives received less pollen and set fewer pods, even though visit rates did not drop consistently with distance.

## 4. Updates since the proposal

My research question and overall approach stayed the same: clean the two files, reshape and join them at the plot level, and plot each step from visitation to pollen to yield. The changes were in how I carried out that plan, mostly in response to what I learned about the data.

**Changes to the analysis**
- I added pod set (pods divided by pods plus aborted flowers) as a yield measure after the dataset README defined the `Missing` column as aborted flowers. 
- I focused on honey bees and leafcutter bees because other bees and hoverflies were absent from most observations.
- I used only female-bay plots so every step uses the same plots, with a left join so fields 2 and 5, which have no plant data, still count toward the visitation and pollen results.
- I used the median pollen count per plot instead of the mean because a few stigmas with very high counts pulled the mean up.

**Challenges along the way**
- I left missing values as missing instead of filling them in, and noted outliers in the notebooks instead of removing them.
- The 03_graph.ipynb crashed under Python 3.14, so I pinned Python 3.12 in `environment.yml`.
- I ran the reproducibility test in a new folder on my laptop after running into problems setting up the environment on ICRN.
- I did not need the backup plan, since the files joined cleanly.