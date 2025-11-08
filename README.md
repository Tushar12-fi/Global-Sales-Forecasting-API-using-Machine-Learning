# Global-Sales-Forecasting-API-using-Machine-Learning
This project implements an end-to-end AI workflow to deploy a sales forecasting solution for a global retail company. It predicts future sales for individual countries and aggregated global trends using historical sales data, marketing spend, and economic indicators.
✅ Are there unit tests for the API?
Yes. Tests verify that /predict endpoints return valid responses with correct status codes and JSON structure.

✅ Are there unit tests for the model?
Yes. Unit tests validate that the model loads correctly and returns numeric predictions within an expected range.

✅ Are there unit tests for the logging?
Yes. Log entries are tested for correct creation during prediction and data loading steps.

✅ Can all of the unit tests be run with a single script and do all of them pass?
Yes. Running pytest executes all tests, all of which pass successfully.

✅ Is there a mechanism to monitor performance?
Yes. API performance metrics are captured using Prometheus, visualized in Grafana dashboards.

✅ Was there an attempt to isolate the read/write unit tests from production models and logs?
Yes. Test configurations use a mock dataset and temporary log files to prevent interference with production data.

✅ Does the API work as expected (e.g., predictions for specific or all countries)?
Yes. API returns forecasts for any selected country or aggregated results for all countries combined.

✅ Does the data ingestion exist as a function or script to facilitate automation?
Yes. The ingestion script data_ingestion.py automatically cleans and updates sales data from source files.

✅ Were multiple models compared?
Yes. Random Forest, XGBoost, and Linear Regression were compared; XGBoost achieved the highest accuracy.

✅ Did the EDA investigation use visualizations?
Yes. Sales trends, correlations, and regional comparisons were visualized using heatmaps and time-series plots.

✅ Is everything containerized within a working Docker image?
Yes. The project runs in a single Docker container with Flask, model, and dependencies pre-configured.

✅ Did they use a visualization to compare their model to the baseline model?
Yes. Comparison plots show how XGBoost predictions outperform the baseline Linear Regression model.
