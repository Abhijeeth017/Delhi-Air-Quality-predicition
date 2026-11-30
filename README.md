# Delhi Air Quality Analysis and Next-Hour PM2.5 Prediction

## About the Project

Air pollution is a major environmental concern in Delhi. Its concentration changes over time and can vary across different locations.

In this project, we analyse air quality data collected from six monitoring stations in Delhi and develop a machine learning model to predict the next-hour PM2.5 concentration.

Our aim is to understand pollution patterns, compare air quality across monitoring stations, and evaluate how accurately machine learning can predict short-term PM2.5 levels.

## Team Members

1. S. Abhijeeth (SE24UCSE027)
2. A. Santhosh Raghava (SE24UMCS059)
3. D. Roshith Chandra (SE24UMCS025)
4. K. Snoohith Reddy (SE24UMCS076)
5. V. Rahul (SE24UMCS031)

## Dataset

The dataset was collected from the Central Pollution Control Board (CPCB).

We worked with data from six Delhi monitoring stations:

- Ashok Vihar
- DC Stadium
- Dwarka Sector 8
- Najafgarh
- Nehru Nagar
- Okhla

The project uses hourly air-quality observations and environmental variables for analysis and prediction.

## Project Workflow

1. Data collection and integration from the six monitoring stations.
2. Data cleaning and preprocessing.
3. Exploratory data analysis and visualisation.
4. Feature preparation and next-hour target creation.
5. Training and evaluation of machine learning models.
6. Comparison of prediction performance.
7. Analysis of prediction errors and results.

## Machine Learning Models

We evaluated five prediction approaches:

- Random Forest Regressor
- Linear Regression
- Decision Tree Regressor
- Persistence Baseline
- Mean Baseline

The models were compared using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and R² score.

## Results

The Random Forest model achieved the best performance among the five evaluated approaches.

- MAE: 5.4562
- RMSE: 8.5792
- R² Score: 0.8744

These results indicate that the model performed well on the test data. The persistence baseline also performed competitively, showing the importance of comparing machine learning models with simple forecasting approaches.

## Visualisations

The project includes visualisations such as:

- PM2.5 distribution across six monitoring stations.
- Hourly PM2.5 trends.
- Seasonal PM2.5 comparison.
- Correlation between PM2.5 and environmental factors.
- Actual versus predicted PM2.5 values.
- Random Forest feature importance.
- Prediction error distribution.
- Model performance comparison.
- Station-wise actual versus predicted values.

## Tools and Libraries

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## Repository Contents

The repository contains the project notebook, dataset or dataset source information, result files, visualisations, and saved model files.

## How to Run the Project

1. Open the Jupyter notebook in Google Colab.
2. Upload or connect the required dataset files.
3. Install any missing dependencies.
4. Run the notebook cells in order, from data preprocessing to model evaluation.
5. Review the generated graphs, performance metrics, and predictions.

## Project Outcome

This project demonstrates how data analysis and machine learning can be used to study air pollution patterns and forecast next-hour PM2.5 concentrations across multiple monitoring stations in Delhi.

The results are intended for academic analysis and should not be treated as official air-quality warnings or as a substitute for CPCB measurements.

## Data Source

Central Pollution Control Board (CPCB), India.

## Research Reference

Kumar, R. P., Prakash, A., Singh, R., & Kumar, P. (2024). *Machine learning-based prediction of hazards fine PM2.5 concentrations: a case study of Delhi, India*. Discover Geoscience, 2, Article 34.

https://doi.org/10.1007/s44288-024-00043-z

## Project Deliverables

### Final Project Report
The complete project report is available in `FINAL_REPORT.pdf`.

### Research Paper
The research paper used for this project is available in `Delhi_PM25_research_paper_details.pdf`.

### Project Demonstration Video
[Watch our project demonstration on YouTube](https://youtu.be/EwsbcxswZHM?si=mAIdCGxQPl38G9Ib).
