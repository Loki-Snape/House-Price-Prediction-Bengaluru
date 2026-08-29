# 🏢 Bengaluru House Price Predictor

An end-to-end Machine Learning project that predicts residential property prices in Bengaluru, India, built using standard data processing pipelines and **Multiple Linear Regression / Ridge Regression** models.

---

## 📌 Project Overview
Real estate evaluation requires handling high-dimensional spatial categories, irregular data entry formats, and extreme numerical outliers. This project cleans and transforms real human real-estate records, analyzes pricing distributions, trains regression models, and exposes an interactive price estimation interface.

---

## 🛠️ Key Features & Data Pipeline
* **Data Cleaning & Normalization**: Standardized square footage ranges (e.g., converting ranges like `'2100 - 2850'` into numerical averages) and handled structural missing values.
* **Outlier Removal**: Applied domain-based rules (removing entries with less than 300 sqft per BHK room) to filter artificial datapoints.
* **Dimensionality Reduction & One-Hot Encoding**: Reduced categorical sparsity by grouping rare locations ($\le 10$ listings) into an `'other'` bucket before one-hot encoding.
* **Feature Scaling**: Scaled continuous values (`total_sqft`, `bhk`, `bath`) using Scikit-Learn's `StandardScaler`.
* **Model Training & Comparison**: Evaluated Ordinary Least Squares (OLS) Multiple Linear Regression vs. Regularized $L_2$ Ridge Regression.
* **Robust Location Lookup**: Includes a case-insensitive, space-tolerant location lookup function that returns real-time property estimates or `"Location not found"`.

---

## 📊 Visualizations & Metrics
The pipeline generates three core evaluation plots:
1. **Actual vs. Predicted Plot**: Visualizes target fit along the diagonal identity line.
2. **Residual Distribution Plot**: Verifies residual error distribution symmetry.
3. **Square Footage vs Price Scatter**: Highlights the core structural linear feature relationship.

### Model Evaluation Metrics
| Metric | Value |
| :--- | :--- |
| **Mean Squared Error (MSE)** | *Calculated in notebook* |
| **Root Mean Squared Error (RMSE)** | ~ ₹ Lakhs INR |
| **Mean Absolute Error (MAE)** | ~ ₹ Lakhs INR |
| **$R^2$ Score** | ~ Model Score |

---

## 📂 Dataset Source
This project uses real property records from the **Bengaluru House Price Data** available on Kaggle (`bengaluru_house_prices.csv`).

---

## 🚀 How to Run locally / Colab

### Prerequisites
```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

Quick Execution
Clone this repository:

```Bash
git clone [https://github.com/YOUR_USERNAME/bengaluru-house-price-prediction.git](https://github.com/YOUR_USERNAME/bengaluru-house-price-prediction.git)
cd bengaluru-house-price-prediction
```
Upload or place bengaluru_house_prices.csv in the working directory.

Run the Jupyter Notebook or execute the Python script cells sequentially.

💻 Sample Prediction Usage
```Python
# Call the robust predictor function
print(predict_house_price('Whitefield', sqft=1200, bhk=2, bath=2))
print(predict_house_price('Indira Nagar', sqft=1500, bhk=3, bath=3))
print(predict_house_price('Unknown Area', sqft=1000, bhk=2, bath=2))
```
Output:

```Plaintext
Estimated Price for Whitefield (2 BHK, 1200 sqft): ₹7,114,885 (71.15 Lakhs INR)
Estimated Price for Indira Nagar (3 BHK, 1500 sqft): ₹21,340,512 (213.41 Lakhs INR)
Location not found
```
