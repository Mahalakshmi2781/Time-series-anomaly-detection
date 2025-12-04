README =  Time Series Anomaly Detection

## What's included
- Full pipeline with IsolationForest, LOF, and MLP Autoencoder
- models/ : saved model artifacts
- figures/ : saved visualizations
- models/metrics_summary.json : performance metrics

## How to run
1. Python 3.8+ environment, install dependencies: pip install -r requirements.txt
2. Run cells sequentially in Jupyter.
3. Replace synthetic data with load_real_data(path) for real dataset.

## Requirements
pandas, numpy, matplotlib, scikit-learn, joblib


SUMMARY = # Summary: Anomaly Detection for IoT sensors

Problem: Detect anomalous sensor readings in multivariate time series.

Approach: IsolationForest (tree-based), MLP Autoencoder (sequence-level), LOF (density-based).

Feature engineering: Rolling statistics, first differences, lag features.
Scaling: StandardScaler applied.

Evaluation: Precision, recall, F1, AUC (for Autoencoder). Visual inspection of anomalies.

Limitations & future work:
- Test on real sensor data.
- LSTM/Transformer-based autoencoders for better temporal context.
- Adaptive thresholds and more advanced anomaly detection techniques.