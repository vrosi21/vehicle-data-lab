# Data Dictionary

This document describes all features in the vehicle listings dataset.

## Dataset Overview

- **Source**: OLX.ba (Bosnia & Herzegovina online marketplace)
- **Total Records**: 3,045 vehicles (after cleaning)
- **Collection Period**: 2025
- **Market Segment**: Premium to budget vehicles (600 - 385,000 BAM)

## Feature Definitions

### Core Features

| Column Name | Data Type | Description | Range/Values | Notes |
|------------|-----------|-------------|--------------|-------|
| **listing_title** | string | Full title of the vehicle listing | Free text | Contains make, model, year info |
| **listing_url** | string | URL of the original listing | Valid URL | Source: olx.ba/artikal/* |
| **price_bam** | integer | Listing price in Bosnian Marks (BAM) | 600 - 385,000 | 1 BAM ≈ 0.51 EUR |
| **manufacturer** | string | Vehicle manufacturer/brand | 32 unique values | See manufacturers list below |
| **model** | string | Specific model name | 494 unique values | High variability |
| **production_year** | integer | Year vehicle was manufactured | 1964 - 2025 | Median: 2012 |
| **engine_power_kW** | float | Engine power in kilowatts | 30 - 600 kW | 1 kW ≈ 1.34 HP |
| **milage_km** | float | Odometer reading in kilometers | 0 - 530,000 km | Median: 121,374 km |

### Categorical Features (Dropped in Final Model)

| Column Name | Data Type | Description | Values | Missingness |
|------------|-----------|-------------|--------|-------------|
| **transmission** | string | Transmission type | Automatik, Manuelni, Unknown | 5% Unknown |
| **fuel_type** | string | Type of fuel | Benzin, Dizel, Hibrid, Elektro, Plin | 39% Unknown |
| **color** | string | Vehicle exterior color | 15 unique colors | 63% Unknown |
| **num_doors** | string | Number of doors | 4/5, 2/3 | Some missing |

### Derived Features

| Column Name | Source | Description |
|------------|--------|-------------|
| **general_model** | model | Standardized model names (e.g., "Clio", "RAV 4") |
| **price_range** | price_bam | Categorical bins: 0-10k, 10k-25k, 25k-50k, 50k-100k, 100k+ BAM |

## Manufacturer Distribution

Top manufacturers by count:

1. **Toyota** - 445 vehicles (14.6%)
2. **BMW** - 422 vehicles (13.8%)
3. **Mercedes-Benz** - 407 vehicles (13.3%)
4. **Renault** - 393 vehicles (12.9%)
5. **Volkswagen** - 385 vehicles (12.6%)
6. **Ford** - 287 vehicles (9.4%)
7. **Alfa Romeo** - 240 vehicles (7.9%)
8. **Smart** - 102 vehicles (3.3%)
9. **Audi** - 92 vehicles (3.0%)
10. **Mazda** - 84 vehicles (2.8%)

Others: Kia, Peugeot, Porsche, Škoda, Land Rover, Jeep, Volvo (totaling < 5% combined)

## Model Distribution

Top models by count:

1. **Clio** (Renault) - 132 vehicles
2. **RAV 4** (Toyota) - 129 vehicles
3. **ForTwo** (Smart) - 84 vehicles
4. **Fiesta** (Ford) - 84 vehicles
5. **Megane** (Renault) - 79 vehicles

## Data Quality Notes

### Missing Values (After Cleaning)
- All numerical features: 0% missing (imputed with mean/median)
- **transmission**: ~5% marked as "Unknown"
- **fuel_type**: ~39% marked as "Unknown" (high missingness led to exclusion)
- **color**: ~63% marked as "Unknown" (excluded from final model)

### Outliers
- **Price**: Values > 100k BAM (10% of dataset) - luxury vehicles
- **Mileage**: Values < 1,000 km (2% of dataset) - new/nearly new vehicles
- **Engine Power**: Values > 400 kW (1% of dataset) - performance vehicles
- **Production Year**: Vehicles before 1990 (3% of dataset) - classic cars

### Data Cleaning Applied
1. **Unit conversions**: Converted HP to kW where needed (1 HP = 0.7355 kW)
2. **Mileage scaling**: Fixed decimal/thousands separators (e.g., 61 → 61,000)
3. **Outlier removal**: Removed mileage > 900,000 km (data entry errors)
4. **Outlier removal**: Removed engine power < 30 kW or > 600 kW
5. **Duplicate handling**: Merged duplicate listings by URL
6. **Price imputation**: Filled missing/invalid prices (<50 BAM) with median

### Feature Engineering
- **One-hot encoding**: Applied to manufacturer (17 categories after filtering)
- **Min-Max scaling**: Applied to numerical features (production_year, engine_power_kW, milage_km)
- **SMOTE oversampling**: Used for classification to balance price range classes

## Currency Conversion (Reference)

| Currency | Rate (Approximate) |
|----------|-------------------|
| 1 BAM | 0.51 EUR |
| 1 BAM | 0.54 USD |
| 1 EUR | 1.96 BAM |
| 1 USD | 1.85 BAM |

*Exchange rates as of 2025 (approximate)*

## Data Sources

The dataset merges 12 independent data collection sources, each contributing 40-400 vehicle listings. All sources scraped from OLX.ba marketplace using consistent methodology.

## Usage Notes

- **For Regression**: Use cleaned numerical features with manufacturer encoding
- **For Classification**: Use price_range as target with SMOTE-resampled training data
- **Recommended Features**: manufacturer, production_year, engine_power_kW, milage_km
- **Excluded Features**: color, fuel_type, transmission (due to high missingness or low predictive power)

## Schema Validation

Expected data types after preprocessing:
```python
{
    'price_bam': int64,
    'manufacturer': object → one-hot encoded,
    'production_year': int64 → scaled float64,
    'engine_power_kW': float64 → scaled float64,
    'milage_km': float64 → scaled float64
}
```
