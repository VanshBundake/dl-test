# 📱 Machine Learning Regression & Mobile Price Predictor

A collection of end-to-end machine learning regression notebooks progressing from baseline decision trees to hyperparameter-tuned XGBoost pipelines and an interactive **Gradio** web application.

Built by **Vansh**.

---

## 📂 Repository Structure

| File | Description |
| :--- | :--- |
| `01_Game_sales_baseline_16EWUU.ipynb` | **Baseline Regression Model:** Uses a `DecisionTreeRegressor` on video game sales data (`vgsales.csv`) to predict `Global_Sales` from regional sales figures (`NA_Sales`, `EU_Sales`, `JP_Sales`, `Other_Sales`). Achieves a validation MAE of **~0.044**. |
| `Mobile_prices_MJ5ObK.ipynb` | **Pipeline & Cross-Validation:** Builds a `scikit-learn` `Pipeline` and `ColumnTransformer` to clean and preprocess smartphone specs (`Mobile_phone_price.csv`), evaluating an `XGBRegressor` with 5-fold cross-validation (**MAE: $73.82**) and converting USD predictions to INR. |
| `vb_0mMlMc.ipynb` | **Hyperparameter Tuning & Gradio App:** Uses `GridSearchCV` to tune `XGBRegressor` (`n_estimators`, `max_depth`, `learning_rate`), exports the best model via `joblib` (`Mobile_price_predictor_xgb.joblib`), and launches an interactive **Gradio** UI for real-time mobile price predictions in INR (₹) and USD ($). |

---

## 🛠️ Tech Stack & Libraries

* **Python 3**
* **Data Manipulation:** `pandas`
* **Machine Learning & Preprocessing:** `scikit-learn` (`DecisionTreeRegressor`, `ColumnTransformer`, `Pipeline`, `SimpleImputer`, `OneHotEncoder`, `GridSearchCV`), `xgboost` (`XGBRegressor`)
* **Model Serialization:** `joblib`
* **Web Interface:** `gradio`

---

## ⚙️ Features & Workflow

1. **Data Cleaning & Feature Engineering:**
   * Strips currency symbols (`$`, `,`) and unit suffixes (`GB`, `mAh`) from raw string columns to convert them into clean numerical features.
2. **Preprocessing Pipeline:**
   * **Numerical features** (`Storage`, `RAM`, `Battery Capacity (mAh)`): Imputed using median/constant strategies.
   * **Categorical features** (`Brand`, `Model`): Imputed with most frequent values and encoded using `OneHotEncoder(handle_unknown='ignore')`.
3. **Model Optimization:**
   * Evaluates performance using **Mean Absolute Error (MAE)** via 5-fold cross-validation and `GridSearchCV`.
4. **Interactive Web App (Gradio):**
   * Allows users to select a phone **Brand**, enter a **Model Name**, and adjust **Storage**, **RAM**, and **Battery Capacity** sliders to get instant price estimates in both **INR (₹)** and **USD ($)**.

---

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com
cd your-repo-name
```

### 2. Install Dependencies
```bash
pip install pandas scikit-learn xgboost joblib gradio jupyter
```

### 3. Datasets
Ensure the required CSV datasets are placed in your working directory (or update the file paths inside the notebooks):
* `vgsales.csv` (Video Game Sales dataset)
* `Mobile_phone_price.csv` (Mobile Phone Price dataset)

### 4. Run the Notebooks
Launch Jupyter Notebook or JupyterLab:
```bash
jupyter notebook
```
*Note: In `vb.ipynb`, add `app.launch()` in the final cell if you want to start the local Gradio server.*

---

## 📸 Example Prediction

* **Input:** Samsung Galaxy F56 | 128 GB Storage | 8 GB RAM | 5000 mAh Battery
* **Output:** `Estimated Price: ₹30,163 ($325.56)` *(based on ₹92.65/USD conversion)*

---
