# Wind Turbine Power Prediction Using Machine Learning and SCADA Data

## Project Overview

This project investigates machine learning approaches for predicting wind turbine power output using historical Supervisory Control and Data Acquisition (SCADA) data.

The workflow includes exploratory data analysis, data preprocessing, feature engineering, regression model development, performance evaluation, and scientific visualization.

## Objectives

- Analyze large-scale wind turbine operational data.
- Identify and remove unsuitable data records.
- Investigate factors affecting turbine power output.
- Compare multiple machine learning regression models.
- Evaluate model performance using quantitative error metrics.
- Develop a data-driven power prediction workflow.

## Dataset

The dataset was obtained from the Baidu AI Studio Wind Power Prediction Competition.

[Original Dataset Source](https://aistudio.baidu.com/competition/detail/152/0/introduction)

| Parameter | Value |
|---|---:|
| Wind turbines | 134 |
| Raw records | 4,727,520 |
| Original columns | 13 |
| Cleaned records | 3,373,786 |
| Cleaned columns | 11 |

The target variable is active power output (`Patv`), measured in kW.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Joblib
- Jupyter Notebook

## Project Methodology

### 1. Exploratory Data Analysis

- Dataset structure and statistical analysis.
- Missing-value identification.
- Correlation analysis.
- Wind speed and power relationships.

![Correlation Heatmap](01_correlation_heatmap.png)

![Raw Power Curve](01_raw_power_curve.png)

### 2. Data Preprocessing

| Preprocessing Stage | Remaining Records |
|---|---:|
| Original dataset | 4,727,520 |
| Missing values removed | 4,678,002 |
| Positive wind speed filtering | 4,665,333 |
| Nonnegative power filtering | 3,402,556 |
| Operating-state filtering | 3,373,786 |

Approximately 71.36% of the original records were retained.

Turbine identifiers and timestamp columns were removed from the model inputs. Records with zero power above 3 m/s wind speed were excluded using an operating-state heuristic.

![Cleaned Power Curve](02_cleaned_power_curve.png)

### 3. Feature Engineering

A yaw-error feature was calculated using wind direction and nacelle direction measurements.

The engineered feature was intended to represent the angular misalignment between wind direction and turbine orientation.

![Yaw Error Analysis](04_yaw_error.png)

### 4. Machine Learning Models

Three regression algorithms were investigated:

- Linear Regression
- Decision Tree Regression
- Random Forest Regression

The benchmarking workflow used a 20% sample of the cleaned dataset to reduce computational requirements.

| Training Configuration | Value |
|---|---:|
| Benchmark samples | 674,757 |
| Training split | 80% |
| Testing split | 20% |
| Training records | 539,805 |
| Testing records | 134,952 |
| Random seed | 42 |
| Random Forest estimators | 100 |
| Maximum tree depth | 10 |

## Model Performance

Random Forest was reported as the best-performing model in the academic project.

| Evaluation Metric | Reported Result |
|---|---:|
| Mean Absolute Error (MAE) | 59.81 kW |
| Root Mean Squared Error (RMSE) | 95.40 kW |
| Coefficient of Determination (R²) | 0.95 |

These are reported academic project results and have not been independently reproduced during the documentation update.

![Actual vs Predicted Power](03_actual_vs_predicted.png)

## Feature Importance

Random Forest feature importance was investigated to understand the contribution of operational variables to power estimation.

![Feature Importance](04_feature_importance.png)

## Predicted Power Curve

The trained model was used to investigate predicted turbine power across different wind speed values.

![Predicted Power Curve](05_predicted_power_curve.png)

## Repository Structure

| File | Description |
|---|---|
| 01_data_exploration.ipynb | Exploratory data analysis |
| 02_preprocessing.ipynb | Data cleaning and feature engineering |
| 03_model_building.ipynb | Model training and evaluation |
| 04_insights.ipynb | Feature importance and operational insights |
| 05_predictor.ipynb | Power prediction workflow |
| cleaned_data.csv | Processed dataset file |

## Installation and Execution

### Clone the repository

```bash
git clone https://github.com/rishabhpahade/Wind-Turbine-Power-Prediction-Using-Machine-Learning-and-SCADA-Data.git
cd Wind-Turbine-Power-Prediction-Using-Machine-Learning-and-SCADA-Data
```

### Install dependencies

```bash
pip install numpy pandas matplotlib scikit-learn joblib jupyter
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

### Execution Order

1. Download the original dataset from the dataset source.
2. Place `wtbdata_245days.csv` in the repository directory.
3. Execute notebooks 01 through 05 sequentially.
4. Run the final training and export block in notebook 03 to generate `models/wind_model.pkl`.
5. Execute the insights and prediction notebooks.

Verify the dimensions of the included cleaned dataset before using it as an alternative to regenerating the data.

The trained model is generated locally. Full-dataset model training may require substantial memory and computational time.

## Limitations

- Random record splitting may not fully represent generalization to unseen turbines or future operating periods.
- Preprocessing excludes certain turbine operating conditions.
- Angular conventions and yaw-error calculations require validation against the original dataset documentation.
- Exact dependency versions have not been recorded.
- This project estimates power from operational measurements rather than providing a validated future-time forecasting system.
- The sampled benchmark and separately exported full-data model should not be assumed identical.

## Future Improvements

- Time-based and turbine-grouped model validation.
- Hyperparameter optimization.
- Comparison with gradient boosting algorithms.
- Deep learning model exploration.
- Improved operational-state classification.
- Automated testing and reproducible dependency management.

## Skills Demonstrated

- Machine Learning
- Large-Scale Data Preprocessing
- Exploratory Data Analysis
- Feature Engineering
- Regression Modelling
- Statistical Analysis
- Model Evaluation
- Scientific Visualization
- Python Programming
- Technical Documentation

## Academic Information

**Course:** Machine Learning for Engineers (ME644)

**Institution:** Indian Institute of Technology Kanpur

**Project Author:** Rishabh Pahade

[GitHub Profile](https://github.com/rishabhpahade) | [LinkedIn Profile](https://linkedin.com/in/rishabhpahade)
