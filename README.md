# Inventory Demand Forecasting & Optimization

## Project Overview

This project develops a machine learning pipeline for retail demand forecasting and inventory optimization.

The objective is to transform historical sales data into actionable insights that can support inventory planning, replenishment decisions, and stockout risk assessment.

The project combines predictive analytics with Supply Chain Management concepts.

## Business Problem

Retail businesses need to maintain sufficient inventory to satisfy customer demand while avoiding excessive stock levels.

Inaccurate demand forecasts can lead to:
- Stockouts and lost sales
- Excess inventory
- Higher inventory holding costs
- Inefficient replenishment decisions

This project explores how machine learning can support more informed inventory management decisions.

## Dataset

The project uses the Store Item Demand Forecasting dataset.

The dataset contains historical daily sales information, including:
- Date
- Store
- Item
- Sales quantity

The dataset does not include actual inventory levels, supplier lead times, or purchase orders. Inventory-related results are therefore based on explicitly stated simulation assumptions.

## Methodology

### 1. Exploratory Data Analysis
- Sales distribution analysis
- Store and item performance
- Daily and monthly demand patterns
- Demand variability analysis

### 2. Feature Engineering
- Calendar features
- Lag features
- Rolling average features
- Historical demand indicators

### 3. Demand Forecasting

Two approaches are compared:

- Baseline model: sales from the same weekday in the previous week (Lag 7)
- Machine Learning model: Random Forest Regressor

The evaluation uses a chronological train/test split, with the last 90 days reserved for testing.

Evaluation metrics:
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Weighted Absolute Percentage Error (WAPE)

The evaluation follows a rolling one-step-ahead setup: actual observations from previous test days can be used to construct subsequent daily forecasts.

### 4. Inventory Optimization

Forecasting results are translated into inventory planning indicators:

- Average daily demand
- Safety stock
- Reorder point
- Target stock level
- Estimated stockout risk
- Recommended replenishment quantity

Inventory parameters such as lead time and initial inventory are hypothetical assumptions used for simulation, not observed operational data.

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Structure

```text
inventory_demand_forecasting/
├── data/
├── notebooks/
├── outputs/
├── src/
├── README.md
├── requirements.txt
└── .gitignore
```

## How to Run

1. Clone the repository.
2. Install the required dependencies:

```bash
pip install -r requirements.txt
```

3. Place the dataset in `data/raw/train.csv`.
4. Run the notebooks in numerical order:
   - `01_data_exploration.ipynb`
   - `02_demand_forecasting.ipynb`
   - `03_inventory_optimization.ipynb`

## Project Scope and Limitations

This is an analytical portfolio project based on historical retail sales.

The inventory optimization component is a simplified simulation and does not represent a validated production replenishment system.

Further improvements could include:
- Multi-step demand forecasting
- Forecast uncertainty estimation
- Service-level optimization
- Supplier lead-time variability
- Inventory holding and stockout cost analysis

### Model Performance

The Random Forest model was evaluated against a simple baseline forecasting approach based on sales from the same weekday in the previous week (Lag 7).

The evaluation was performed using a chronological train/test split, with the last 90 days reserved for testing.

| Metric | Baseline (Lag 7) | Random Forest |
|---|---:|---:|
| MAE | 9.07 | **6.18** |
| RMSE | 12.05 | **8.09** |
| WAPE | 16.60% | **11.31%** |

**Key Result:**

The Random Forest model achieved a **31.85% reduction in Mean Absolute Error (MAE)** compared to the baseline model.

This indicates that the machine learning approach provides more accurate daily demand predictions than the simple historical benchmark on the selected test period.

The results support the potential use of machine learning for improving retail demand planning and informing inventory replenishment decisions.

**Evaluation note:** This is a rolling one-step-ahead evaluation. Actual sales from previous test days are available when generating subsequent daily forecasts. Therefore, the results should not be interpreted as a fixed 90-day forecast made in advance.

## Author

Matteo Riboldi

MSc in Industrial Engineering

Interests: Energy systems, machine learning, supply chain management, operations research, and data analytics.