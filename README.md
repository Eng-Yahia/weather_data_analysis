# Weather Forecasting Analysis

A complete data science project that analyzes the Global Weather Repository dataset, explores weather patterns, and builds forecasting models for temperature prediction.

## Project Overview
This project demonstrates end-to-end data science work, including:
- Data loading and preprocessing
- Exploratory data analysis (EDA)
- Climate and environmental analysis
- Spatial visualization
- Anomaly detection
- Feature engineering
- Machine learning forecasting
- Model evaluation and comparison

## Objectives
- Understand global weather patterns and regional differences
- Identify relationships between weather and air quality indicators
- Forecast temperature using both baseline and advanced models
- Evaluate model performance with standard metrics
- Present insights in a clear, reproducible workflow

## Dataset
The analysis uses the Global Weather Repository dataset, which contains weather and environmental measurements across many countries and locations.

## Project Structure
- `weather_forecasting.ipynb` — main notebook containing the full analysis and modeling workflow
- `GlobalWeatherRepository.csv` — dataset used in the project
- `requirements.txt` — required Python packages
- `assesment.txt` — original assessment brief

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Plotly
- Jupyter Notebook

## Setup Instructions
1. Clone the repository:
   ```bash
   git clone https://github.com/Eng-Yahia/weather_data_analysis.git
   cd weather_data_analysis
   ```
2. Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   .venv\Scripts\activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
5. Open `weather_forecasting.ipynb` and run all cells.

## Key Analysis Areas
- Temperature trends over time
- Seasonal and monthly patterns
- Correlation between weather variables and air quality
- Spatial distribution of temperatures
- Outlier detection using Isolation Forest
- Forecasting with linear regression and random forest models
- Lag-based feature engineering for stronger predictions

## Model Evaluation
The notebook compares several forecasting approaches and reports metrics such as:
- MAE
- RMSE
- R² score

## Results Summary
The project highlights how historical temperature information and ensemble approaches improve forecasting accuracy.

## Future Improvements
- Add more lag and rolling statistics
- Test advanced models such as XGBoost or LSTM
- Extend forecasting to multiple cities
- Build a dashboard for interactive weather analysis

## License
This project is for educational and portfolio purposes.
