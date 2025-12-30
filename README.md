#This is a comprehensive Server CPU% Forecasting Challenge documentation. It covers building time series forecasting models to predict server CPU utilization using Azure ML Studio and Power BI visualization.
​

Overview
The challenge focuses on forecasting server CPU utilization (0-100%) from 30-minute telemetry for a 2-week horizon (672 half-hours) with a quality gate of RMSE < 5% of mean CPU% per server.
​

Tools Used
Azure Machine Learning Studio
Purpose: Cloud-based machine learning platform for model training and deployment
​

Key capabilities:

AutoML for automated model selection and hyperparameter tuning
​

Scalable compute clusters for training
​

Built-in model registry and versioning
​

GUI-based Designer for visual data preparation
​

How it's used:

Setting up workspace and compute resources
​

Registering datasets as data assets
​

Running AutoML experiments with different validation strategies
​

Deploying models as REST API endpoints
​

Power BI Desktop
Purpose: Business intelligence tool for interactive dashboard creation
​

How it's used:

Loading forecast predictions from Azure ML
​

Creating calculated columns (Error, Absolute Error, time features)
​

Building DAX measures (RMSE, R², MAE, quality gate status)
​

Visualizing actual vs forecast, error distributions, and per-server performance
​

Python & Notebooks
Purpose: Code-based alternative for data preparation and feature engineering
​

Key libraries:

pandas for data manipulation
​

matplotlib for visualizations
​

Azure ML SDK for workspace integration
​

Workflow Structure
Module 1: Setup
Create Azure ML workspace
​

Provision compute cluster (Standard_DS11_V2 with auto-scaling)
​

Register CPU telemetry dataset with proper schema (timestamp as DateTime, cpu_percent as Decimal)
​

Module 2: Data Preparation
Designer approach:

Use Execute Python Script module for feature engineering
​

Create calendar features: hour_of_day, day_of_week, is_weekend, half_hour_slot
​

Notebook approach code snippet:

python
```
# Feature engineering
df['hour_of_day'] = df['timestamp'].dt.hour
df['day_of_week'] = df['timestamp'].dt.dayofweek
df['is_weekend'] = df['day_of_week'] >= 5
df['half_hour_slot'] = df['hour_of_day'] * 2 + (df['timestamp'].dt.minute // 30)
Module 3: AutoML Configuration
```
Key settings:
```
Task: Time series forecasting
​

Target column: cpu_percent
​

Time column: timestamp
​

Time series ID: server_id (for multi-series)
​

Frequency: 30T (30 minutes)
​

Horizon: 672 steps (2 weeks)
​
```
Validation strategies tested:
```
Simple split (85/15 train/test)
​

3-fold cross-validation for robust evaluation
​

Module 4: Model Analysis
Evaluation metrics:

R² score (target: > 0.7)
​

RMSE per server (must be < 5% of mean CPU)
​

Overfitting check: Train vs Test R² gap should be < 0.1
​
```
Feature importance analysis:
```
Typical top features: lag_1 (35%), hour_of_day (28%), day_of_week (18%)
​

Module 5: Power BI Visualization
DAX measures created:
```
text
RMSE = SQRT(AVERAGE(predictions[Squared_Error]))

R_Squared = 
VAR MeanActual = AVERAGE(predictions[actual_cpu_percent])
VAR TSS = SUMX(predictions, POWER(predictions[actual_cpu_percent] - MeanActual, 2))
VAR RSS = SUMX(predictions, POWER(predictions[Error], 2))
RETURN 1 - DIVIDE(RSS, TSS, 0)

Quality_Gate_Status = IF([RMSE] < [Target_RMSE], "PASS ✓", "FAIL ✗")
Dashboard components:
```
```
KPI cards for R², RMSE, MAE, pass rate
​

Time series chart with actual vs forecast
​

RMSE by server with quality gate reference line
​

Error distribution histogram
​

Error heatmap by hour and day of week
​

Module 6: Model Deployment
Deployment method: Managed Online Endpoint
​

Configuration:

VM: Standard_DS2_v2 (2 cores, 7GB RAM, ~€0.12/hour)
​

Auto-scaling: Min 1, Max 3 instances
​

Authentication: Key-based
​

Monitoring: Application Insights enabled
​
``` ```
Test request format:

```
json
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


Expected Results
Performance Benchmarks
```
Stable batch servers: R² = 0.85-0.95
​

Web servers (regular pattern): R² = 0.70-0.85
​

Mixed workload: R² = 0.60-0.75
​

Quality Gate
Per-server RMSE must be < 5% of that server's mean CPU
​

Target pass rate: ≥ 80% of servers
​

Typical Algorithm Performance
AutoARIMA: 0.5-2s response time
​

Prophet: 2-5s response time
​

Ensemble: 5-10s response time
​
```
Key Experimentation Insights
Validation impact: Cross-validation typically gives more conservative but realistic R² scores compared to simple split
​

Horizon impact: Shorter horizons (1 week) achieve higher accuracy than longer ones (2 weeks)
​

Feature impact: Calendar features (hour_of_day, day_of_week) typically improve R² by 0.02-0.10
​

This comprehensive challenge provides hands-on experience with end-to-end ML workflow from data preparation through deployment and monitoring.
​
