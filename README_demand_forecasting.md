# Retail Sales Demand Forecasting

Author: Chandan Kumar | Metro Cash & Carry India Pvt. Ltd.

---

## Objective
Forecast daily product demand at SKU-store level to optimize inventory planning and reduce stockouts/overstock.

---

## Files
- `Demand_Forecasting_Project.ipynb` - Jupyter Notebook with step-by-step modeling
- `demand_data.csv` - Synthetic dataset (daily sales for multiple SKUs and stores)
- `README.md` - Project description

---

## How to run
1. Install dependencies:
```
pip install pandas numpy matplotlib seaborn scikit-learn joblib
# Optional for Prophet:
# pip install prophet
```
2. Open the notebook in Jupyter and run cells:
```
jupyter notebook Demand_Forecasting_Project.ipynb
```

---

## Summary
- Built feature-based supervised model (Gradient Boosting) using lag and rolling features.
- Evaluated with RMSE and MAPE; saved model using joblib for deployment.
- Next steps: include promotions, holidays, store metadata and create a global model for many SKUs.

