# 🖥️ Server CPU% Forecasting Challenge Azure Machine Learning Studio

> End-to-end time series forecasting solution for predicting server CPU utilization using Azure ML Studio and Power BI

[![Azure ML](https://img.shields.io/badge/Azure-ML%20Studio-0078D4?style=flat&logo=microsoft-azure)](https://azure.microsoft.com/en-us/services/machine-learning/)
[![Power BI](https://img.shields.io/badge/Power-BI-F2C811?style=flat&logo=power-bi)](https://powerbi.microsoft.com/)
[![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=flat&logo=python)](https://www.python.org/)

---

## 📋 Overview

This project demonstrates a comprehensive machine learning workflow for forecasting server CPU utilization. The challenge involves predicting CPU% (0-100%) from 30-minute telemetry data for a **2-week forecast horizon** (672 half-hour intervals) with a strict quality gate requirement.

### 🎯 Success Criteria

- **RMSE < 5%** of mean CPU per server
- **Target pass rate:** ≥ 80% of servers
- **Forecast horizon:** 672 steps (2 weeks)
> In practice, the pass rate and error metrics may vary depending on server workload patterns and data quality.
---

## 🛠️ Technology Stack

### Azure Machine Learning Studio
Cloud-based ML platform for model training and deployment

**Key Capabilities:**
- ✨ AutoML for automated model selection
- 🔄 Scalable compute clusters
- 📦 Built-in model registry and versioning
- 🎨 GUI-based Designer for visual workflows

### Power BI Desktop
Interactive dashboard creation for forecast visualization

**Features Used:**
- 📊 Dynamic visualizations
- 🧮 DAX measures for metrics
- 📈 Real-time performance monitoring

### Python & Azure ML SDK
Code-based data preparation and feature engineering

**Key Libraries:**
```python
pandas          # Data manipulation
matplotlib      # Visualizations
azureml-sdk     # Workspace integration
```

---

## 📂 Project Structure

```
CPU_Forecasting_Project/
├── Data/
│   ├── cpu_usage.csv
│   ├── Ready for prediction/
│   │   └── cpu_prepared.csv
│   └── for visualisation/
│       └── cpu_forecast_vs_actual.csv
├── models/
│   └── (trained models and artifacts)
├── powerbi/
│   └── tatacpuforcast.pbix
├── presentation/
│   ├── Create_an_Endpoints.jpg
│   └── Models.jpg
├── README.md
└── LICENSE
```

---

## 🚀 Workflow

### Module 1️⃣: Setup & Configuration

**Azure ML Workspace Setup**
```bash
# Create workspace
az ml workspace create --name cpu-forecast-ws

# Provision compute cluster
- VM: Standard_DS11_V2
- Auto-scaling: 0-4 nodes
```

**Dataset Registration**
- Register CPU telemetry as data asset
- Schema: `timestamp` (DateTime), `cpu_percent` (Decimal), `server_id` (String)

---

### Module 2️⃣: Data Preparation

#### 🎨 Designer Approach
Use Execute Python Script module in Azure ML Designer

#### 💻 Notebook Approach
```python
# Feature engineering
df['hour_of_day'] = df['timestamp'].dt.hour
df['day_of_week'] = df['timestamp'].dt.dayofweek
df['is_weekend'] = df['day_of_week'] >= 5
df['half_hour_slot'] = df['hour_of_day'] * 2 + (df['timestamp'].dt.minute // 30)
```

**Engineered Features:**
- 🕐 `hour_of_day` - Hour (0-23)
- 📅 `day_of_week` - Weekday (0=Monday, 6=Sunday)
- 🏖️ `is_weekend` - Weekend flag
- ⏰ `half_hour_slot` - 30-min slot (0-47)

---

### Module 3️⃣: AutoML Configuration

**Time Series Forecasting Setup**

| Parameter | Value |
|-----------|-------|
| Task Type | Time Series Forecasting |
| Target Column | `cpu_percent` |
| Time Column | `timestamp` |
| Frequency | 30T (30 minutes) |
| Horizon | 672 steps (2 weeks) |
| Time Series ID | `server_id` |

**Validation Strategies Tested:**
- ✅ Simple split (85/15 train/test)
- ✅ 3-fold cross-validation (robust evaluation)

---

### Module 4️⃣: Model Analysis
> 📊 **Evaluation Note**  
> Metrics, feature importance, and performance benchmarks are summarized
> from **Azure AutoML experiment outputs**.  
> Full experiment logs and detailed run histories are available within
> Azure Machine Learning Studio.

#### 📊 Evaluation Metrics

```
R² Score:        Target > 0.7
RMSE per server: < 5% of mean CPU
Overfitting:     Train-Test R² gap < 0.1
```

#### 🔍 Feature Importance

| Feature | Importance |
|---------|-----------|
| `lag_1` | 35% |
| `hour_of_day` | 28% |
| `day_of_week` | 18% |
| `is_weekend` | 12% |
| Other | 7% |

---

### Module 5️⃣: Power BI Visualization

#### 📐 DAX Measures

**RMSE Calculation**
```dax
RMSE = SQRT(AVERAGE(predictions[Squared_Error]))
```

**R² Score**
```dax
R_Squared = 
VAR MeanActual = AVERAGE(predictions[actual_cpu_percent])
VAR TSS = SUMX(predictions, POWER(predictions[actual_cpu_percent] - MeanActual, 2))
VAR RSS = SUMX(predictions, POWER(predictions[Error], 2))
RETURN 1 - DIVIDE(RSS, TSS, 0)
```

**Quality Gate Status**
```dax
Quality_Gate_Status = 
IF([RMSE] < [Target_RMSE], "PASS ✓", "FAIL ✗")
```

#### 📊 Dashboard Components

- 🎯 **KPI Cards:** R², RMSE, MAE, Pass Rate
- 📈 **Time Series:** Actual vs Forecast overlay
- 📊 **Server Performance:** RMSE by server with quality gate line
- 📉 **Error Analysis:** Distribution histogram
- 🔥 **Heatmap:** Error patterns by hour/day

---

### Module 6️⃣: Model Deployment

**Managed Online Endpoint**
> ⚠️ **Note on Deployment**  
> Model training, AutoML experimentation, and endpoint creation were performed directly
> using **Azure Machine Learning Studio (UI)**.  
> The deployment configuration shown below is provided for **conceptual and documentation purposes**.
> Azure credentials, workspace access, and live endpoints are intentionally not included
> for security reasons.
```yaml
endpoint:
  name: cpu-forecast-endpoint
  compute:
    instance_type: Standard_DS2_v2
    instance_count: 
      min: 1
      max: 3
  auth_mode: key
  monitoring: Application Insights
```

**Cost Estimate:** ~€0.12/hour per instance

#### 🔌 API Request Format

```json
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
```

---

## 📈 Expected Results

### Performance Benchmarks

> Actual forecasting performance varies across servers depending on workload variability, seasonality strength, and data stability.
Performance Benchmarks

| Server Type | Expected R² |
|-------------|-------------|
| 🔵 Stable batch servers | 0.85 - 0.95 |
| 🌐 Web servers (regular pattern) | 0.70 - 0.85 |
| 🔀 Mixed workload | 0.60 - 0.75 |

### Algorithm Performance

| Algorithm | Response Time |
|-----------|---------------|
| AutoARIMA | 0.5 - 2s |
| Prophet | 2 - 5s |
| Ensemble | 5 - 10s |

---

## 💡 Key Insights

### Experimentation Findings

1. **Validation Strategy Impact**
   - Cross-validation provides more conservative but realistic R² scores
   - Simple splits may overestimate performance

2. **Forecast Horizon Effect**
   - Shorter horizons (1 week): Higher accuracy
   - Longer horizons (2 weeks): More challenging but realistic

3. **Feature Engineering Value**
   - Calendar features improve R² by **0.02-0.10**
   - `hour_of_day` and `day_of_week` are critical predictors

4. **Quality Gate Achievement**
   - 80%+ pass rate achievable with proper feature engineering
   - Per-server customization improves results

---

## 🎓 Learning Outcomes

This project provides hands-on experience with:

- ✅ End-to-end ML workflow on Azure
- ✅ Time series forecasting best practices
- ✅ AutoML experimentation and tuning
- ✅ Model deployment and monitoring
- ✅ Business intelligence visualization
- ✅ Quality gate definition and tracking

---
## 🔍 How to Review This Project

- All datasets used for training and forecasting are available in the `Data/` folder
- The Power BI dashboard is provided as a `.pbix` file in the `powerbi/` directory
- Forecast visualizations, pipeline screenshots, and model illustrations are included
  in the `presentation/` folder
- Azure ML experiments, AutoML runs, and model registry were executed within
  Azure Machine Learning Studio
- For security reasons, Azure credentials, workspace access, and live endpoints
  are not included in this repository
  
## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

---

## 📧 Contact

For questions or feedback, please open an issue in this repository.

---

<div align="center">

**Made with ❤️ for the ML community**

⭐ Star this repo if you find it helpful!

</div>
