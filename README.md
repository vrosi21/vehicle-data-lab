# Car Price Prediction - Bosnia & Herzegovina Vehicle Market Analysis

A comprehensive machine learning project for predicting car prices using data scraped from the Bosnian online marketplace OLX.ba. This project demonstrates the complete data science pipeline from web scraping through model deployment.

## 📊 Project Overview

This project analyzes 3,045 vehicle listings from the Bosnian marketplace to build predictive models for car pricing. It includes:

- Web scraping of vehicle listings from OLX.ba
- Data cleaning and preprocessing from multiple sources
- Exploratory data analysis
- Machine learning models for price prediction and classification
- Interactive UI for making predictions

## 🎯 Key Results

### Regression (Price Prediction)
- **Best Model**: Tuned RandomForestRegressor
- **Mean Absolute Error (MAE)**: 9,985 BAM (~5,100 USD)
- **RMSE**: 20,633 BAM
- Predicts exact price values based on vehicle features

### Classification (Price Range)
- **Best Model**: GradientBoostingClassifier
- **Accuracy**: 67%
- Classifies vehicles into 5 price ranges: 0-10k, 10k-25k, 25k-50k, 50k-100k, 100k+ BAM

## 📁 Project Structure

```
cars/
├── notebooks/
│   ├── 01_data_collection.ipynb      # Web scraping from OLX.ba
│   ├── 02_data_preprocessing.ipynb   # Data cleaning and EDA
│   └── 03_model_training.ipynb       # Model training and evaluation
├── data/
│   ├── raw/                           # Original scraped data (12 sources)
│   │   └── vehicle_listings_*.csv
│   └── processed/                     # Cleaned and merged datasets
│       ├── combined.csv
│       └── combined_clean.csv
├── docs/
│   └── data_dictionary.md            # Feature definitions
├── README.md
├── requirements.txt
└── .gitignore
```

## 🔧 Features Used

- **manufacturer**: Vehicle brand (Toyota, BMW, Mercedes-Benz, etc.)
- **production_year**: Year of manufacture (1964-2025)
- **engine_power_kW**: Engine power in kilowatts (30-600 kW)
- **milage_km**: Odometer reading in kilometers (0-530,000 km)
- **price_bam**: Target variable - price in Bosnian Marks (600-385,000 BAM)

## 🚀 Getting Started

### Prerequisites

```bash
Python 3.8+
Jupyter Notebook or JupyterLab
```

### Installation

1. Clone this repository
```bash
git clone <repository-url>
cd cars
```

2. Install required packages
```bash
pip install -r requirements.txt
```

3. Run the notebooks in order
```bash
jupyter notebook
```

## 📓 Notebooks

### 1. Data Collection (`01_data_collection.ipynb`)
- Scrapes vehicle listings from OLX.ba using Selenium
- Collects 366 premium segment vehicles
- Exports to CSV with standardized schema

### 2. Data Preprocessing (`02_data_preprocessing.ipynb`)
- Merges 12 data sources into single dataset (3,045 records)
- Handles missing values and outliers
- Standardizes units and formats
- Performs exploratory data analysis (EDA)
- Feature engineering and encoding

### 3. Model Training (`03_model_training.ipynb`)
- Trains multiple regression models (RandomForest, Linear, Gradient Boosting)
- Trains classification models with SMOTE oversampling
- Hyperparameter tuning with RandomizedSearchCV
- Interactive UI for predictions using ipywidgets

## 🎨 Interactive UI

The project includes interactive interfaces for both regression and classification:

- **Regression UI**: Predicts exact price with confidence score
- **Classification UI**: Predicts price range with probability

## 📊 Dataset Statistics

- **Total Records**: 3,045 vehicles
- **Price Range**: 600 - 385,000 BAM
- **Median Price**: 19,500 BAM
- **Top Manufacturers**: Toyota (445), BMW (422), Mercedes-Benz (407)
- **Years**: 1964-2025
- **Median Year**: 2012

## 🔍 Models Implemented

### Regression Models
1. **RandomForestRegressor** (Original): MAE 9,998 BAM
2. **RandomForestRegressor** (Tuned): MAE 9,985 BAM ⭐
3. **Linear Regression**: MAE 16,860 BAM
4. **Gradient Boosting Regressor**: MAE 10,659 BAM

### Classification Models
1. **RandomForestClassifier** (Tuned): 66% accuracy
2. **GradientBoostingClassifier**: 67% accuracy ⭐

## 🛠️ Technologies Used

- **Web Scraping**: Selenium
- **Data Processing**: pandas, numpy
- **Visualization**: matplotlib, seaborn
- **Machine Learning**: scikit-learn, imbalanced-learn
- **Interactive UI**: ipywidgets

## 📈 Key Insights

1. **Price Drivers**: Production year and engine power show strongest positive correlation with price
2. **Mileage Impact**: Negative correlation with price (-0.30)
3. **Market Composition**: Dominated by mid-range vehicles (10k-25k BAM)
4. **Best Performers**: European brands (Toyota, BMW, Mercedes-Benz) dominate the dataset
5. **Data Quality**: Low missingness (<5%) after cleaning

## 🎓 Learning Outcomes

This project demonstrates:
- End-to-end data science pipeline
- Web scraping and data collection
- Data cleaning and preprocessing techniques
- Feature engineering
- Model selection and evaluation
- Handling imbalanced datasets (SMOTE)
- Hyperparameter tuning
- Interactive UI development

## 📝 License

This project is available for educational and personal use.

## 🙏 Acknowledgments

- Data sourced from OLX.ba marketplace
- Market analysis focused on Bosnia & Herzegovina vehicle market
