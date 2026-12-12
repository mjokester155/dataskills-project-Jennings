# NRES 598 Final Project: Analysis of Bee Visitation Patterns, Respective of Hive and Shelter Distance, on Pollen Deposition and Resulting Canola Seed Yield

Abstract: Using bee visitation, pollen, and yield data from hybrid seed canola fields in 2015 and 2016, I asked how visitation by honey bees (*A. mellifera*) and leafcutting bees (*M. rotundata*) varies with distance from their hives and shelters, and whether these visitation patterns translate into pollen deposition and seed yield. Visitation did not change consistently with distance from either nest site. However, plots farthest from the hives received less pollen and set fewer pods, and plots with more pollen set more pods, so distance affected pollination and yield in a way that short visit counts did not capture.

Author Information:
- Author: Malia Jennings
- Institution: University of - Illinois Urbana-Champaign
- Contact: mdj@illinois.edu 

---

## Repository Structure
```
dataskills-project-Jennings/
├── code/                    # Jupyter notebooks, numbered in run order
|   ├── 01_clean.ipynb       # fixes data problems; adds visit rates and pod set
|   ├── 02_transform.ipynb   # reshapes, averages plants to plots, joins the files
|   └── 03_graph.ipynb       # figures and findings
├── data/
|   ├── processed/           # cleaned and joined data made by the notebooks
|   |   ├── canol_01_clean_plant.csv
|   |   ├── canol_01_clean_visitation.csv
|   |   └── canol_02_transform_plot.csv
|   └── raw/                 # original Dryad files, unchanged
|       ├── commodityPlants.csv   # not used in this analysis
|       ├── seedPlants.csv
|       └── seedVisitation.csv
├── docs/
|   ├── metadata/            # data dictionary for each processed file
|   |   ├── canol_01_clean_plant_dictionary.md
|   |   ├── canol_01_clean_visitation_dictionary.md
|   |   └── canol_02_transform_plot_dictionary.md
|   ├── naming_convention.md # file-naming rules for this project
|   ├── original_README.md   # the dataset's README from Dryad
|   ├── proposal.md          # project proposal
|   └── summary.md           # project summary
├── outputs/
|   ├── figures/             # figures saved by 03_graph.ipynb
|   |   ├── canol_03_graph_hbee_distance.png
|   |   ├── canol_03_graph_lbee_mindist.png
|   |   ├── canol_03_graph_podset_pollen.png
|   |   ├── canol_03_graph_pollen_distance.png
|   |   └── canol_03_graph_pollen_visits.png
|   └── rendered_html/       # rendered copy of each notebook
|       ├── 01_clean.html
|       ├── 02_transform.html
|       └── 03_graph.html
├── .gitignore
├── environment.yml          # conda environment
├── LICENSE
└── README.md
```

---

## Featured Skills

Notebook and section related to each skill:

1. **Transformation & Wrangling:** `code/02_transform.ipynb`
    - Section 2: pivoting pollen counts from wide to long and summarizing by plot
    - Section 3: pivoting pod measurements from wide to long and summarizing by plant
    - Section 4: averaging plants to the plot level
    - Section 5: joining plant data to visitation data and checking the join
    - Output: `data/processed/canol_02_transform_plot.csv`

2. **Visualization:** `code/03_graph.ipynb`
    - Sections 2-3: visitation by distance from hives and shelters
    - Section 4: pollen and visitation, publication figure of pollen by distance
    - Section 5: publication figure of pod set and pollen
    - Findings section at the end of the notebook
    - Figures: `outputs/figures/`
---

## Reproducing the Analysis

### Software
- Python 3.12
- pandas 3.1.2, numpy 2.5.5, matplotlib 3.11.2, nbconvert 7.17.2, jupyterlab 4.6.7, ipykernel 7.4.0, seaborn 0.13.2

Software and versions are also listed in `environment.yml`.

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
Or open each notebook in JupyterLab and choose **Kernel -> Restart Kernel and Run All Cells**, in the same order (01_clean, 02_transform, 03_graph).

### Reproducibility test

Reproducibility was tested on 12/11/26 by cloning the repository into a new folder on a Windows 11 laptop, restoring the environment from `environment.yml`, and running the three notebooks in order.

---

## Data Sources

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

---

## LICENSE of repository

This repository is released under the CC0 1.0 Universal Public Domain Dedication.

## Acknowledgements
Data were collected and published by Robinson et al. (2023).