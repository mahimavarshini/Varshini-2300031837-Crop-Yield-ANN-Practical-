# Intelligent Crop Yield Prediction and Agricultural Risk Assessment

Practical implementation for the six-hour ANN hands-on assignment using `Agricultural_Intelligence_ANN.csv`.

## Files in This Folder

- `Crop_Yield_ANN_Practical.ipynb`: Complete notebook covering Hours 1 to 6 (EDA and cleaning, NumPy neuron/perceptron/backpropagation, regression/binary/multiclass ANNs, controlled experiments, scenario analysis, debugging fixes, and model saving/reloading).
- `Agricultural_Intelligence_ANN.csv`: Input dataset (6,600 raw records, 31 columns).
- `README.md`: Overview, key data findings, and execution instructions.

When executed end-to-end, the notebook also produces:
- `experiment_tracker.csv`: Validation metrics, dead-ReLU fractions, and runtimes for all Hour 5 controlled experiments.
- `saved_models/`: Saved Keras models (`yield_regression.keras`, `low_yield_risk.keras`, `productivity_class.keras`) and fitted `preprocessor.joblib`.

## Key Dataset Observations (Verified from Data Inspection)

- **Duplicates:** 100 exact duplicate rows (6,600 raw rows reduced to 6,500 unique records).
- **Formatting issues:** Leading/trailing spaces and lowercase values in `Region`, `Crop_Type`, `Soil_Type`, and `Irrigation_Type`.
- **Invalid measurements:** 12 impossible values each in `Soil_pH` (15.0), `Rainfall_mm` (-50.0), `Avg_Temperature_C` (75.0), `Humidity_pct` (140.0), `Soil_Moisture_pct` (-10.0), and `Fertiliser_kg_ha` (1800.0); replaced with `NaN` and imputed using training medians.
- **Temporal splits:** 2020-2023 train (4,344 rows), 2024 validation (1,084 rows), 2025 test (1,072 rows).
- **Repeated farms:** 1,295 unique `Farm_ID`s exist across years (712 training farms reappear in validation, 717 in test), so `Record_ID`, `Farm_ID`, and `Year` are excluded from predictors.
- **Crop-specific targets:** Training yield averages range from 1.726 t/ha (Millet) to 4.512 t/ha (Maize), so low-yield risk (15th percentile) and productivity classes (25th/75th percentiles) are computed separately per crop on the training split.

## How to Run and Package for Submission

### Option A: Google Colab
1. Upload `Crop_Yield_ANN_Practical.ipynb` and `Agricultural_Intelligence_ANN.csv` to the same Colab working directory.
2. Click **Runtime -> Run all** to execute all cells and generate `experiment_tracker.csv` and `saved_models/`.
3. Download the executed notebook (`File -> Download -> Download .ipynb`), `experiment_tracker.csv`, and `saved_models/`.
4. Zip them together with `README.md` as `StudentName_Crop_Yield_ANN.zip` (replacing `StudentName` with your name).

### Option B: Local Jupyter
```bash
pip install numpy pandas matplotlib scikit-learn tensorflow jupyter joblib
jupyter nbconvert --to notebook --execute --inplace Crop_Yield_ANN_Practical.ipynb
```
Then compress `Crop_Yield_ANN_Practical.ipynb`, `experiment_tracker.csv`, `saved_models/`, and `README.md` into `StudentName_Crop_Yield_ANN.zip`.
