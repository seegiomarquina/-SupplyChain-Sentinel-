# 🚀 SupplyChain Sentinel AI
### Predictive Supply Chain Intelligence & Inventory Optimization

**Day 16 | Data Science Portfolio Challenge**

SupplyChain Sentinel AI is an end-to-end predictive analytics and optimization research project designed to identify supply-chain disruptions, forecast delivery delays, detect inventory shortages, evaluate supplier reliability, and optimize inventory replenishment under limited financial resources.

The project combines Machine Learning, Predictive Analytics, Explainable AI, Operational Risk Assessment, and Data Structures & Algorithms (DSA) into one integrated intelligence system.

---

## 🎯 Problem Statement

Modern supply chains face several interconnected challenges:

- Unexpected shipment delays.
- Inventory shortages and stockout risks.
- Unreliable suppliers and quality issues.
- Weather, traffic, and port disruptions.
- Limited inventory replenishment budgets.
- Difficulty prioritizing operational risks.

SupplyChain Sentinel AI addresses these challenges through predictive modelling and algorithmic optimization.

## 🧠 Core Features

### 1. Synthetic Supply Chain Data Generation
- Generates 8,000 synthetic shipment records.
- Simulates suppliers, warehouses, transport modes, demand, inventory, and environmental conditions.
- Introduces missing values and duplicate records for data-cleaning exercises.

### 2. Exploratory Data Analysis
- Delivery delay distribution.
- Supplier reliability comparison.
- Transport mode performance.
- Inventory versus demand analysis.
- Feature correlation analysis.

### 3. Predictive Machine Learning

**Delivery Delay Classification**
- Predicts whether shipments are likely to experience significant delays.
- Random Forest and XGBoost comparison.

**Inventory Stockout Prediction**
- Identifies potential inventory shortages.
- Estimates stockout probability.

**Delivery Delay Regression**
- Estimates expected shipment delay in days.
- Compares Random Forest Regressor and XGBoost Regressor.

### 4. Supplier Risk Intelligence
- Supplier reliability evaluation.
- Defect-rate analysis.
- Delivery performance assessment.
- Supplier Risk Index.
- Low, Moderate, High, and Critical risk categorization.

### 5. Explainable Machine Learning
- Feature importance extraction.
- Predictive factor analysis.
- Confusion matrices.
- Classification performance comparison.

### 6. Operational What-If Analysis

Simulates six operational conditions:

- Normal Operations
- Severe Weather
- High Traffic
- Port Congestion
- Supplier Disruption
- Combined Disruption

Evaluates how operational changes influence predicted delivery and stockout risks.

### 7. Inventory Optimization — DSA Implementation

Implements the **0/1 Knapsack Algorithm using Dynamic Programming**.

The optimization problem:

A supply chain manager has a limited replenishment budget. Different product categories require investment and provide estimated business benefits.

The algorithm identifies the combination of replenishment projects that maximizes total estimated benefit without exceeding the available budget.

**Algorithmic complexity:**
- Time Complexity: O(n × W)
- Space Complexity: O(n × W)

Where:
- n = Number of inventory replenishment options.
- W = Available budget capacity in scaled units.

The algorithm also performs backtracking to identify the selected inventory projects.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Language | Python |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| Gradient Boosting | XGBoost |
| Visualization | Matplotlib, Seaborn |
| Optimization | Dynamic Programming |
| Algorithm | 0/1 Knapsack |
| Environment | Google Colab |

---

## 📊 Model Evaluation

The project evaluates classification models using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC

Regression models are evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

Models are compared independently for delivery risk, stockout prediction, and delivery delay estimation.

---

## 📁 Project Structure

```text
SupplyChain_Sentinel_AI/
│
├── cleaned_supply_chain_data.csv
│
├── delay_model_comparison.csv
├── stockout_model_comparison.csv
├── regression_model_comparison.csv
│
├── supplier_risk_report.csv
├── shipment_risk_simulation.csv
├── optimal_inventory_allocation.csv
├── what_if_scenarios.csv
│
├── delay_feature_importance.csv
├── stockout_feature_importance.csv
├── regression_feature_importance.csv
│
├── executive_intelligence_report.json
│
├── delay_Random_Forest.joblib
├── delay_XGBoost.joblib
├── stockout_Random_Forest.joblib
├── stockout_XGBoost.joblib
├── regression_Random_Forest.joblib
├── regression_XGBoost.joblib
│
├── 01_delay_distribution.png
├── 02_supplier_reliability.png
├── 03_transport_delays.png
├── 04_inventory_pressure.png
├── 05_correlation_matrix.png
├── 06_confusion_matrices.png
├── 07_delay_feature_importance.png
├── 08_stockout_feature_importance.png
├── 09_supplier_risk.png
├── 10_scenario_analysis.png
│
└── README.md
```

*The exact output filenames depend on the notebook execution. The ZIP contains the generated research artifacts.*

---

## ▶️ How to Run

1. Open Google Colab.
2. Create a new Python notebook.
3. Copy the complete SupplyChain Sentinel AI code.
4. Execute the notebook.
5. Allow the machine learning models and optimization algorithm to finish.
6. Download the generated ZIP package.
7. Extract the outputs and upload the project files to GitHub.

No external dataset download is required.

---

## 🔬 Research Limitations

- The dataset is synthetically generated and does not represent actual company shipment records.
- Model performance is dependent on the simulated data-generating process.
- Supplier risk scores are illustrative indicators.
- Inventory optimization uses estimated costs and benefits rather than verified financial outcomes.
- Real-world deployment would require historical shipment data, validated supplier information, and continuous model monitoring.

---

## 🚀 Future Enhancements

- Integration with real-time shipment tracking APIs.
- Live weather and logistics disruption intelligence.
- Advanced time-series demand forecasting.
- Graph-based supplier dependency analysis.
- Multi-objective inventory optimization.
- Explainability using SHAP.
- Real-world supply chain dataset validation.

---

## 💡 Key Learning Outcomes

Through this project, the following concepts were explored:

- End-to-end machine learning workflows.
- Classification and regression modelling.
- Feature engineering and model evaluation.
- Predictive risk assessment.
- Supplier performance analytics.
- Scenario-based simulation.
- Dynamic Programming.
- 0/1 Knapsack optimization.
- Business-oriented data science.

---

## 👨‍💻 Project Information

**Project:** SupplyChain Sentinel AI  
**Challenge:** Day 16 — Data Science Portfolio Challenge  
**Domain:** Supply Chain Analytics, Machine Learning & Optimization  
**Environment:** Google Colab

**Built with Python, Machine Learning, and Algorithms.**

*Turning supply chain uncertainty into predictive intelligence.*

---

⭐ If you find this project interesting, consider starring the repository.
