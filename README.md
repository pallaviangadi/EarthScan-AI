
# EarthScan AI

## Satellite Data Anomaly Detection System Using Machine Learning

### Project Overview
EarthScan AI analyzes satellite-derived vegetation data
to identify unusual changes in vegetation patterns.

### Dataset
- Satellite product: MODIS MOD13Q1
- Study region: Bengaluru, India
- Year of study: 2023
- Observations: 46
- Resolution: Approximately 250 metres for the MODIS product

### Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Plotly
- Microsoft Planetary Computer

### Machine Learning
Isolation Forest is used to identify unusual NDVI observations.

### Workflow
1. Retrieve MODIS satellite observations.
2. Extract NDVI data.
3. Calculate mean NDVI for each observation.
4. Detect unusual observations using Isolation Forest.
5. Investigate neighboring observations.
6. Visualize results in an interactive dashboard.

### Important Limitations
Detected anomalies are model-generated candidates,
not confirmed environmental events.
Pixel-quality filtering and independent validation
are required before drawing environmental conclusions.

### Future Scope
- Add more geographic regions.
- Improve quality filtering.
- Integrate rainfall and temperature information.
- Compare multiple anomaly detection algorithms.
- Develop an operational monitoring system.
