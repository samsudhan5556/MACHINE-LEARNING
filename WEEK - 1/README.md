# Week 1 – Sales Prediction using Simple Linear Regression

## 📌 Objective
To understand and implement a basic Linear Regression model using a real-world retail dataset to predict **Sales** based on numerical input features.

## 📂 Dataset
- **Name:** Superstore Dataset – Final
- **Source:** [Kaggle – Superstore Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
- **File:** `Sample - Superstore.csv`
- **Size:** 9,994 rows × 21 columns

The dataset contains retail transaction details including order information, customer segments, product categories, quantity, discount, sales and profit.

## ⚙️ Implementation Steps
1. **Load the dataset** using Pandas (`encoding='latin1'`)
2. **Explore the dataset** – `head()`, shape, column names, data types
3. **Select input features (X):** `Quantity`, `Discount`
4. **Select target variable (y):** `Sales`
5. **Split the data** using `train_test_split()` (80% train, 20% test, `random_state=42`)
6. **Build the model** using `LinearRegression()`
7. **Train the model** using `fit()`
8. **Make predictions** using `predict()`
9. **Evaluate the model** using MAE and R² Score

## 📊 Results
| Metric | Value |
|--------|-------|
| Mean Absolute Error (MAE) | 274.98 |
| R² Score | 0.0363 |

**Model parameters:**
- Intercept ≈ 46.95
- Quantity coefficient ≈ +52.74
- Discount coefficient ≈ −128.73

## 🔍 Observations
- Higher **quantity** is associated with higher sales.
- Higher **discount** is associated with lower sales.
- The R² score is low because sales depend strongly on factors not included in this simple model, such as product price, category and sub-category.
- Performance could be improved by adding categorical features (Category, Region, Segment) or using non-linear models such as Random Forest.

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook

## 📁 Repository Structure
- `Week1_Sales_Prediction.ipynb` – Completed notebook with code and outputs
- `README.md` – Project description and details
- `Sample - Superstore.csv` – Dataset

## ▶️ How to Run
1. Clone the repository
2. Install the dependencies: `pip install pandas numpy scikit-learn jupyter`
3. Open `Week1_Sales_Prediction.ipynb` in Jupyter Notebook
4. Run all cells (keep the CSV file in the same folder)

## 👤 Author
**Samuvel U**
