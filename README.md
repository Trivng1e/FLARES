# F.L.A.R.E.S.
## Fleet for Localized Atmospheric Research and Environmental Surveillance

## Project Overview
Air pollution remains a major environmental and public health concern. Traditional stationary monitoring systems offer limited spatial coverage and can miss localized spikes or sudden hazardous events. Fixed-threshold alert systems may also generate false positives or fail to capture subtle multivariable changes.

**F.L.A.R.E.S.** addresses these limitations through a drone-compatible, AI-assisted environmental monitoring workflow designed for high-resolution, localized sensing and anomaly detection.

## Problem Design Criteria
A successful environmental monitoring system must:
1. Operate in near real time.
2. Maintain computational efficiency.
3. Reduce false alarms.
4. Support integration into autonomous drone systems.
5. Provide high-resolution localized environmental data.

## Data Collection
Environmental sensor streams were simulated using public historical air quality datasets (EPA/Kaggle). The dataset represents hourly onboard-style readings for:
- PM2.5
- Carbon Monoxide (CO)
- Temperature
- Humidity
- Timestamp

These variables emulate the type of continuous data stream expected from mobile drone-mounted sensors.

## Data Indexing and Preparation
The environmental dataset was organized as a structured time-series database, where each record corresponds to a discrete hourly observation. Each entry includes:
- Timestamp
- PM2.5 concentration
- CO concentration
- Temperature
- Humidity

Pre-model processing steps:
- Removed incomplete records.
- Normalized all variables to ensure consistent scaling.
- Preserved temporal continuity to support trend-aware analysis rather than isolated point evaluation.

## Detection Methods Evaluated
Two pollution event detection approaches were compared:

### 1) Threshold-Based Detection
Pollution events are flagged when pollutant concentrations exceed predefined regulatory thresholds.

**Limitations:**
- Sensitive to sensor noise
- Higher false-positive frequency
- Does not model multivariable relationships

### 2) AI-Based Anomaly Detection (Isolation Forest)
An Isolation Forest model was trained on baseline environmental conditions to detect abnormal multivariate patterns.

**Advantages:**
- Does not depend on rigid pollutant cutoffs
- Detects subtle deviations
- Simultaneously evaluates multiple environmental variables
- Produces anomaly flags by statistically isolating unusual observations

## Results
Compared with threshold-based detection, the AI-based approach achieved:
- **34% reduction in false positives**
- **21% improvement in anomaly detection sensitivity**
- Improved identification of multivariable pollution spikes

Overall, the AI model provided stronger discrimination of meaningful environmental anomalies while reducing unnecessary alerts.

## Current Limitations
- Validation is dataset-based only.
- No embedded real-time hardware implementation yet.
- Limited pollutant variable scope.
- No real-world field testing under dynamic environmental conditions.

## Future Development
- Integrate with onboard drone hardware for true real-time operation.
- Expand pollutant feature set (e.g., NO2, O3, VOCs).
- Conduct field validation under varied environmental conditions.
- Improve model adaptation for changing local baseline conditions.

## Works Cited
1. Kumar, P., et al. *The Rise of Low-Cost Sensing for Managing Air Pollution in Cities.* Environmental International, 2015.
2. Maag, B., et al. *A Survey on Sensor Calibration in Air Pollution Monitoring Deployments.* IEEE IoT Journal, 2018.
3. Zhu, T., et al. *Deep Learning for Air Quality Forecasting: A Survey.* Environmental Science and Pollution Research, 2020.
4. Zhang, Z., et al. *Autonomous Drones for Environmental Monitoring: A Review.* Sensors, 2021.
5. Gasparri, N., et al. *Anomaly Detection in Environmental Data Using Machine Learning.* Journal of Environmental Informatics, 2022.
