# NRES 598 Final Project: Analysis of Bee Visitation Patterns, Respective of Hive and Shelter Distance, on Pollen Deposition and Resulting Canola Seed Yield

Abstract: Visit counts of honey and leafcutter bees were recorded in 2015 and 2016 along with each bee's respective hive/shelter distance from canola plots. Pollen deposition and seed yield were also recorded in the same time frame of 2015 and 2016 towards the end of the plant's season. Connecting the data through the cycle of bee visitation, pollen distribution, plant fertilization, and seed yield, I pose two questions: *how does bee visitation vary with distance from honey bee (A. mellifera) hives and leafcutting bee (M. rotundata) shelters?*, and *do these visitation patterns translate in pollen deposition and seed yield?* Analysis showed inconsistent correlation between bee visitation and distance, however, plots farthest from the hives received less pollen and set fewer pods, and plots with more pollen set more pods, so distance affected pollination and yield in a way that short visit counts did not capture.

Author Information:
Author: Malia Jennings
Institution: University of Illinois Urbana-Champaign
Contact: mdj@illinois.edu 

---

## Repository Structure

```
dataskills-project-Jennings/
├── code/   
|   ├── 01_clean.ipynb 
|   ├── 02_transform.ipynb
|   └── 03_graph.ipynb
├── data/
|   ├── processed/
|   |   ├── canol_01_clean_plant.csv
|   |   ├── canol_01_clean_visitation.csv
|   |   └── canol_02_transform_plot.csv
|   └── raw/
|       ├── commodityPlants.csv
|       ├── seedPlants.csv
|       └── seedVisitation.csv
├── docs/
|   ├── metadata/
|   |   ├── canol_01_clean_plant_dictionary.md
|   |   ├── canol_01_clean_visitation_dictionary.md
|   |   └── canol_02_transform_plot_dictionary.md
|   ├── naming_convention.md
|   ├── original_README.md
|   ├── proposal.md
|   └── summary.md
├── outputs/
|   ├── figures/
|   |   ├── canol_03_graph_hbee_distance.png
|   |   ├── canol_03_graph_lbee_mindist.png
|   |   ├── canol_03_graph_podset_pollen.png
|   |   ├── canol_03_graph_pollen_distance.png
|   |   └── canol_03_graph_pollen_visits.png
|   └── rendered_html/
|       ├── 01_clean.html
|       ├── 02_transform.html
|       └── 03_graph.html
├── .gitignore
├── environment.yml
├── LICENSE
└── README.md
```

---

## Featured Skills

Location of all content related to each proposed skill in the analysis:

1. **Transformation & Wrangling**
    - `code/02_transform.ipynb`
    - `processed/canol_02_transform_plot.csv`
    - `docs/metadata/canol_02_transform_plot_dictionary.md`
    - `outputs/rendered_html/02_transform.html`
2. **Visualization**
    - `code/03_graph.ipynb`
    - `outputs/figures/canol_03_graph_hbee_distance.png`
    - `outputs/figures/canol_03_graph_lbee_mindist.png`
    - `outputs/figures/canol_03_graph_podset_pollen.png`
    - `outputs/figures/canol_03_graph_pollen_distance.png`
    - `outputs/figures/canol_03_graph_pollen_visits.png`
    - `outputs/rendered_html/03_graph.html`

---

## Reproducing the Analysis

### 1. Git clone the repository

```
git clone https://github.com/mjokester155/dataskills-project-Jennings.git
cd dataskills-project-Jennings
```

### 2. Restore the conda environment from the .yml file

```
conda env create -f environment.yml
conda activate canol
```

### 3. Run the notebooks in order
From the `code/` folder:

```
cd code
jupyter nbconvert --to html --execute --output-dir ../outputs/rendered_html 01_clean.ipynb
jupyter nbconvert --to html --execute --output-dir ../outputs/rendered_html 02_transform.ipynb
jupyter nbconvert --to html --execute --output-dir ../outputs/rendered_html 03_graph.ipynb
```
Or open each notebook in JupyterLab and choose **Kernel -> Restart Kernel and Runn All Cells**, in the same order (01_clean, 02_transform, 03_graph).

### Reproducibility test

