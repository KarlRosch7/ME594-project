## Setup

1. Create and activate the environment:
   ```
   uv venv --python 3.14
   ```
   - Windows: `.venv\Scripts\activate`
   - Mac/Linux: `source .venv/bin/activate`
2. Install packages:
   ```
   uv pip install -r requirements.txt
   ```
3. Open notebooks and select the `.venv` kernel when prompted

## Data
The cleaned data is included in `data/`, so no download is needed to run the notebooks.

To rebuild from the raw CDC file go to the CDC BRFSS 2025 page (https://www.cdc.gov/brfss/annual_data/annual_2025.html), and under "Data files" download "2025 BRFSS Data (SAS Transport Format) [ZIP – 64.3 MB]". Unzip it so the path is:
```
data/LLCP2025XPT/LLCP2025.XPT
```
Then uncomment the cell in `cleaning.ipynb` that reads `LLCP2025.XPT`.

## Notebooks

Run in part order.

- `cleaning.ipynb`: filters BRFSS 2025 to Illinois, keeps the needed columns, recodes the predictors, makes the stratified 80/20 train/test split, and saves `data/brfss2025_il_clean.parquet`. By default it starts from `data/brfss2025_il.parquet` (the Illinois subset).
- `part_B-C_EDA.ipynb`: missing values, mutual information, predictor distributions.
- `Part_D_Models_and_Results.ipynb`: baseline, L2, PCA, and KNN models with nested cross-validation; test evaluation at 5/10/20% capacity; age/BMI rule and threshold analysis. Self-contained: the cleaned data and fitted models are embedded in the notebook, so keep this exact filename (it reads its own file). Writes tables and figures to `notebooks/part_d_runs/<timestamp>/`, including the per-fold rule comparison used in Part G (`results_validation/D6_01_matched_slots_per_fold.csv`). Takes about 6 minutes.
- `part_E_project-specific_analysis_question.ipynb`: compares models trained on different predictor groups at 5/10/20% capacity; Part G reproducibility check. Needs `Part_D_Models_and_Results.ipynb` in the same folder.
- `part_F_Interpretation_and_Error_Analysis.ipynb`: coefficients, error profiles at 10% capacity, prediabetes comparison (Part G). Self-contained: uses a frozen snapshot of Part D's test predictions and coefficients.


##  Random seeds

- Train/test split: stratified 80/20, `randomstate=42`
- Cross-validation: `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, the same folds in Parts D and E