Server CPU Utilization Forecasting Challenge

This repository documents an end-to-end Server CPU% Forecasting Challenge, covering the design, training, evaluation, visualization, and deployment of time-series forecasting models using Azure Machine Learning Studio and Power BI.

The objective is to predict server CPU utilization using 30-minute telemetry data while meeting strict accuracy and quality constraints.

Overview

Target: Server CPU utilization (0–100%)

Data frequency: 30 minutes

Forecast horizon: 2 weeks (672 half-hour steps)

Multi-series: One time series per server

Quality gate:

Per-server RMSE < 5% of that server’s mean CPU utilization

Tools & Technologies
Azure Machine Learning Studio

Cloud platform for model training, evaluation, and deployment.

Key capabilities

AutoML for automated model selection and hyperparameter tuning

Scalable compute clusters

Built-in model registry and versioning

GUI-based Designer for visual data preparation

Usage

Workspace and compute setup

Dataset registration as data assets

AutoML forecasting experiments

Model deployment as REST endpoints

Power BI Desktop

Business intelligence tool for analysis and visualization.

Usage

Load forecast outputs from Azure ML

Create calculated columns (Error, Absolute Error, time features)

Define DAX measures (RMSE, R², MAE, quality gate)

Visualize forecast accuracy and per-server performance

Python & Notebooks

Code-first alternative for data prep and feature engineering.

Key libraries

pandas – data manipulation

matplotlib – visualization

azureml-sdk – Azure ML integration

Workflow Structure
Module 1: Environment Setup

Create Azure ML workspace

Provision compute cluster

Standard_DS11_v2 with auto-scaling

Register CPU telemetry dataset

timestamp: DateTime

cpu_percent: Decimal

Module 2: Data Preparation

Designer approach

Feature engineering via Execute Python Script module

Features created

hour_of_day

day_of_week

is_weekend

half_hour_slot

Notebook example

df['hour_of_day'] = df['timestamp'].dt.hour
df['day_of_week'] = df['timestamp'].dt.dayofweek
df['is_weekend'] = df['day_of_week'] >= 5
df['half_hour_slot'] = df['hour_of_day'] * 2 + (df['timestamp'].dt.minute // 30)

Module 3: AutoML Configuration

Core settings

Task: Time-series forecasting

Target column: cpu_percent

Time column: timestamp

Time series ID: server_id

Frequency: 30T

Forecast horizon: 672

Validation strategies

Train/Test split (85/15)

3-fold cross-validation for robust evaluation

Module 4: Model Evaluation

Metrics

R² (target > 0.70)

RMSE per server (< 5% of mean CPU)

Overfitting check:

Train vs Test R² gap < 0.10

Feature importance (typical)

lag_1: ~35%

hour_of_day: ~28%

day_of_week: ~18%

Module 5: Power BI Visualization

Key DAX measures

RMSE =
SQRT(AVERAGE(predictions[Squared_Error]))

R_Squared =
VAR MeanActual = AVERAGE(predictions[actual_cpu_percent])
VAR TSS = SUMX(predictions, POWER(predictions[actual_cpu_percent] - MeanActual, 2))
VAR RSS = SUMX(predictions, POWER(predictions[Error], 2))
RETURN 1 - DIVIDE(RSS, TSS, 0)

Quality_Gate_Status =
IF([RMSE] < [Target_RMSE], "PASS ✓", "FAIL ✗")


Dashboard components

KPI cards: R², RMSE, MAE, pass rate

Actual vs forecast time-series plot

RMSE by server with quality-gate threshold

Error distribution histogram

Error heatmap (hour × day of week)

Module 6: Model Deployment

Deployment

Managed Online Endpoint

Configuration

VM: Standard_DS2_v2 (2 cores, 7 GB RAM)

Cost: ~€0.12/hour

Auto-scaling: Min 1 / Max 3 instances

Authentication: Key-based

Monitoring: Application Insights enabled

Sample request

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

Stable batch servers: R² = 0.85–0.95

Web servers (periodic load): R² = 0.70–0.85

Mixed workloads: R² = 0.60–0.75

Quality Gate

RMSE < 5% of mean CPU per server

Target pass rate: ≥ 80% of servers

Typical Algorithm Performance

AutoARIMA: 0.5–2 s response time

Prophet: 2–5 s response time

Ensemble models: 5–10 s response time

Key Insights

Validation strategy matters: Cross-validation produces more conservative but realistic R² scores than simple splits

Forecast horizon trade-off: Shorter horizons (1 week) outperform longer ones (2 weeks)

Calendar features help: Time-based features typically improve R² by 0.02–0.10

This project provides hands-on experience with a full production-grade ML lifecycle—from feature engineering and AutoML experimentation to deployment, monitoring, and BI-driven evaluation.

Clean data, honest metrics, and no magical thinking.
