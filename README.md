# Battery Quality Classification from Formation Data

Predict whether a lithium-ion cell will have a long (`good`) or short (`bad`) cycle life using only the measurements recorded during its formation process (40 cells, two formation protocols: `baseline` C/10 and `fast` 1C).

## Repository structure

| Path | Contents |
|---|---|
| [notebooks/exercise1.ipynb](notebooks/exercise1.ipynb) | Full analysis: data exploration, labelling, feature engineering, feature selection, classification and evaluation |
| [Source and datasets/](Source%20and%20datasets/) | `Dataset.xlsx` (formation time series) and `CycleOfLife.xlsx` (cycle life per cell) |
| [outputs/](outputs/) | Generated CSVs, figures and the final presentation |
| [Intro/](Intro/) | Exercise statement and project description |
| [project_summary.md](project_summary.md) | Summary of findings |
| [plan_by_steps.md](plan_by_steps.md) | Step-by-step work plan |

Reference: Zou et al. (2024), the paper the formation protocols come from (not included in the repo for copyright reasons).

## Setup

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

Then open `notebooks/exercise1.ipynb` in Jupyter or VS Code and run all cells. The outputs are written to `outputs/`.
