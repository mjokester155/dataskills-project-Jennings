# Naming Convention for NRES598 Final Project: Canola Bee Visitation Analysis

This naming convention keeps every file I create in this project findable, sortable, and traceable to the notebook that produced it.

## Scope
Applies to processed data, figures, and tables. Notebooks and data dictionaries follow related rules below.

**Exceptions:**
- **Raw data** keeps its original Dryad names (e.g., `seedVisitation.csv`), since `data/raw/` stays untouched.
- **Rendered HTML** takes the name of its notebook (e.g., `01_clean.html`).
- **Standard repository files** keep their conventional names: `README.md`, `LICENSE`, `.gitignore`, `environment.yml`.
- **Course-required documents** keep the names given in the project instructions (e.g., `docs/proposal.md`).

## Attributes
All processed data, figure, and table files are named with the following attributes, in this order, separated by underscores:

| PROJECT | SOURCE NOTEBOOK | TYPE | CONTENT |
|:---|:---|:---|:---|
| `canol` | Two-digit number of the notebook that produced the file:<br>&bull; 01<br>&bull; 02<br>&bull; 03 | Choose one:<br>&bull; `clean`: each row still represents the same observation as in the raw file (e.g., fixing errors, converting types, adding derived columns, removing empty records)<br>&bull; `transform`: changes what a row represents or combines sources (pivoting, aggregating, joining)<br>&bull; `fig`: a figure | **Data files**, choose one level:<br>&bull; `visitation`<br>&bull; `plant`<br>&bull; `plot` (plants aggregated to the field plot and joined with visitation)<br><br>**Figures**, format `y_x`: the variables plotted, using lowercase column names from the data (e.g., `hbee_distance`, `lbee_mindist`) |

*The type list may grow as the project develops; this document will be updated whenever a new type is added.*

**Why no date?**
- Later notebooks read earlier outputs by filename. A date in the name changes on every rerun and disrupts those reads.
- Someone rerunning the notebooks should get the same filenames that have been committed. With dates, their run produces different names.
- The production date is already recorded in the git history for each file and in each file's data dictionary.
- The notebook numbers sort files in analysis pipeline order, which matters more for this analysis than calendar order.

## Example
```
├── data/
│   └── processed/
│       ├── canol_01_clean_visitation.csv          # seed visitation data, still one row per plot observation, with errors fixed and visit rates added; produced by notebook 01
│       └── canol_02_transform_plot.csv            # plant measurements aggregated to the plot level and joined with visitation; produced by notebook 02
├── docs/
│   └── metadata/
│       └── canol_02_transform_plot_dictionary.md  # data dictionary for canol_02_transform_plot.csv
└── outputs/
    └── figures/
        └── canol_03_graph_hbee_distance.png       # honey bee visitation vs. distance from hives; produced by notebook 03
```

## General Rules
1. All filenames use snake case: lowercase letters, with spaces replaced by underscores.
2. Filenames contain only lowercase letters, digits, underscores, and the period before the file extension.
3. Notebook numbers always have two digits with a leading zero (01, 02, 03, ...).
4. **Notebooks** are named with their run-order number and a short description (e.g., `01_clean.ipynb`). Every output's SOURCE NOTEBOOK number must match an existing notebook.
5. **Data dictionaries** in `docs/metadata/` share the name of the processed file they describe, followed by `_dictionary.md`.