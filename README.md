# Server CPU Utilization Forecasting  
**Azure Machine Learning · Time Series · Power BI**

End-to-end time-series forecasting project for predicting **server CPU utilization (0–100%)** using **30-minute telemetry data**.  
Built with **Azure Machine Learning Studio (AutoML)** and evaluated through **Power BI dashboards**.

This repository demonstrates a full ML lifecycle: data preparation, feature engineering, forecasting, validation, visualization, and deployment.

---

## 📌 Problem Definition

Forecast server CPU usage for the next **14 days** using historical telemetry while enforcing a strict quality gate.

### Constraints
- Data frequency: **30 minutes**
- Forecast horizon: **672 steps (2 weeks)**
- Multi-series forecasting (one time series per server)
- **Quality Gate**:
  - Per-server **RMSE < 5%** of that server’s mean CPU utilization

---

## 🧰 Tech Stack

### Azure Machine Learning Studio
- AutoML time-series forecasting
- Scalable compute clusters
- Model registry and versioning
- Managed online endpoints
- Application Insights monitoring

### Power BI Desktop
- Forecast evaluation dashboards
- DAX metrics (RMSE, R², MAE)
- Per-server quality gate validation

### Python
- `pandas` – data manipulation  
- `matplotlib` – visualization  
- `azureml-sdk` – Azure ML integration  

---

## 📁 Repository Structure

```text
.
├── data/
│   └── cpu_telemetry.csv
├── notebooks/
│   └── feature_engineering.ipynb
├── src/
│   └── train_forecast.py
├── powerbi/
│   └── cpu_forecast_dashboard.pbix
└── README.md
⚙️ Workflow
1. Environment Setup
Create Azure ML workspace

Provision compute cluster:

Standard_DS11_v2 with auto-scaling

Register dataset with schema:

timestamp → DateTime

cpu_percent → Decimal

server_id → Categorical

2. Feature Engineering
Calendar features significantly improve forecast accuracy.

python
Copy code
df['hour_of_day'] = df['timestamp'].dt.hour
df['day_of_week'] = df['timestamp'].dt.dayofweek
df['is_weekend'] = df['day_of_week'] >= 5
df['half_hour_slot'] = df['hour_of_day'] * 2 + (df['timestamp'].dt.minute // 30)
3. AutoML Forecasting Configuration
Parameter	Value
Task	Time-series forecasting
Target column	cpu_percent
Time column	timestamp
Time series ID	server_id
Frequency	30T
Forecast horizon	672

Validation strategies

Train/Test split (85/15)

3-fold cross-validation

4. Model Evaluation
Metrics

R² (target > 0.70)

RMSE per server (< 5% of mean CPU)

Overfitting check:

Train vs Test R² gap < 0.10

Typical feature importance

Lag features: ~35%

Hour of day: ~28%

Day of week: ~18%

📊 Power BI Dashboard
Core DAX Measures
text
Copy code
RMSE =
SQRT(AVERAGE(predictions[Squared_Error]))
text
Copy code
R_Squared =
VAR MeanActual = AVERAGE(predictions[actual_cpu_percent])
VAR TSS =
    SUMX(
        predictions,
        POWER(predictions[actual_cpu_percent] - MeanActual, 2)
    )
VAR RSS =
    SUMX(
        predictions,
        POWER(predictions[Error], 2)
    )
RETURN
    1 - DIVIDE(RSS, TSS, 0)
text
Copy code
Quality_Gate_Status =
IF([RMSE] < [Target_RMSE], "PASS ✓", "FAIL ✗")
Dashboard Components
KPI cards: R², RMSE, MAE, pass rate

Actual vs forecast time-series chart

RMSE by server with quality threshold

Error distribution histogram

Error heatmap (hour × day of week)

🚀 Model Deployment
Deployment type: Managed Online Endpoint

VM: Standard_DS2_v2 (2 cores, 7 GB RAM)

Cost: ~€0.12/hour

Auto-scaling: Min 1 / Max 3 instances

Authentication: Key-based

Monitoring: Application Insights enabled

Sample Inference Request
json
Copy code
{
  "data": [
    {
      "timestamp": "2024-12-22T00:00:00",
      "server_id": "SRV001",
      "cpu_percent": 45.2,
      "hour_of_day": 0,
      "day_of_week": 6,
      "is_weekend": 1
    }
  ]
}
📈 Expected Performance
Accuracy Benchmarks
Stable batch workloads: R² = 0.85–0.95

Periodic web workloads: R² = 0.70–0.85

Mixed workloads: R² = 0.60–0.75

Quality Gate
RMSE < 5% of mean CPU per server

Target pass rate: ≥ 80%

🔬 Key Insights
Cross-validation produces more realistic metrics than simple splits

Shorter horizons outperform longer ones

Calendar features typically improve R² by 0.02–0.10

Ensembles improve accuracy at the cost of latency
