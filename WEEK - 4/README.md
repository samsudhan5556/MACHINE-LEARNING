# EV Car Price Prediction (India)

Predicts the price of electric cars in India from brand, model, range, power and battery capacity using **Ridge Regression**.

## Dataset

File: `ev_car_India_dataset.csv` (26 rows, no missing values or duplicates)

| Column | Type | Description |
|---|---|---|
| `Brand` | text | Manufacturer |
| `Model` | text | Car model |
| `Price` | float | Target variable (appears to be in ₹ lakh) |
| `Range` | float | Driving range (likely km) |
| `Power` | float | Motor power |
| `Battery` | float | Battery capacity (likely kWh) |

## Requirements

- Python 3
- pandas, numpy, matplotlib, scikit-learn
- Jupyter Notebook

```bash
pip install pandas numpy matplotlib scikit-learn notebook
```

## How to Run

1. Put `EV_Car.ipynb` and `ev_car_India_dataset.csv` in the same folder.
2. Start Jupyter:
   ```bash
   jupyter notebook EV_Car.ipynb
   ```
3. Run all cells from top to bottom.

## Workflow

1. Load the data (`latin1` encoding).
2. Explore it: info, summary statistics, missing values, duplicates.
3. One-hot encode `Brand` and `Model` (39 input features).
4. Split into 80% training and 20% test data (`random_state=42`).
5. Standardize features with `StandardScaler`, fitted on the training data only.
6. Train a Ridge model (`alpha=1.0`).
7. Compare alpha values 0.01, 0.1, 1, 10 and 100.
8. Plot alpha against R², MAE and RMSE, and actual against predicted price.

## Results

Test set results from the saved notebook run:

| Alpha | MAE | R² |
|---|---|---|
| 0.01 | 11.32 | 0.574 |
| 0.1 | 11.31 | 0.574 |
| **1** | **11.19** | **0.574** |
| 10 | 11.30 | 0.551 |
| 100 | 16.32 | 0.321 |

The notebook selects `alpha=1`. At this value, training MAE is 0.37 and training R² is 0.999.

## Limitations

- **Overfitting:** training performance is far better than test performance.
- **Very small dataset:** 26 rows and 39 features, leaving only 6 cars for testing.
- **Model names as features:** encoding `Model` adds many columns that are unlikely to help predict unseen cars.
- **Alpha selection:** alpha is chosen using the test set, so the reported scores may be optimistic.
- **RMSE:** the notebook computes it from MAE instead of MSE, so its RMSE values are incorrect and are omitted here.

## Future Improvements

- Collect more data.
- Drop the `Model` column.
- Use `RidgeCV` or cross-validation to choose alpha.
- Compute RMSE with `np.sqrt(mean_squared_error(y_true, y_pred))`.
