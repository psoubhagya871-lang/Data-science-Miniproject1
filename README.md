# Data Science Mini Project 1: Seattle Weather EDA

## Overview

This mini project explores and analyzes historical Seattle weather data using exploratory data analysis (EDA). It includes a weather dataset, a project report, and a PDF containing the accompanying mini-project material.

## Repository Contents

| File | Description |
|---|---|
| `seattle-weather.csv` | Historical Seattle weather observations, 2012–2015 |
| `Seattle Weather EDA Mini Project Report (2).pdf` | Detailed weather EDA mini-project report |
| `miniproject.pdf` | Mini-project PDF document |
| `README.md` | Project documentation |

## Dataset

The `seattle-weather.csv` file contains 1,461 daily observations with the following columns:

| Column | Description |
|---|---|
| `date` | Observation date |
| `precipitation` | Daily precipitation amount |
| `temp_max` | Maximum daily temperature |
| `temp_min` | Minimum daily temperature |
| `wind` | Daily wind measurement |
| `weather` | Weather category: drizzle, fog, rain, snow, or sun |

Temperatures in the dataset appear to be recorded in degrees Celsius, while precipitation and wind units should be confirmed from the original dataset or project report.

## Exploratory Data Analysis

Possible analyses include:

- Summary statistics for precipitation and temperature
- Time-series trends across 2012–2015
- Monthly or seasonal weather patterns
- Distribution of weather categories
- Relationships among temperature, precipitation, wind, and weather
- Missing-value and outlier detection
- Visualization of daily and seasonal trends

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/psoubhagya871-lang/Data-science-Miniproject1.git
cd Data-science-Miniproject1
```

### 2. Install optional Python dependencies

If reproducing the analysis in Python, install the commonly used data-analysis packages:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### 3. Load the dataset

```python
import pandas as pd

data = pd.read_csv("seattle-weather.csv")
data["date"] = pd.to_datetime(data["date"])

print(data.head())
print(data.info())
```

## Viewing the Reports

Open either PDF directly from the repository:

- [Seattle Weather EDA Mini Project Report](Seattle%20Weather%20EDA%20Mini%20Project%20Report%20(2).pdf)
- [Mini Project PDF](miniproject.pdf)

## Project Structure

```text
.
├── README.md
├── seattle-weather.csv
├── Seattle Weather EDA Mini Project Report (2).pdf
└── miniproject.pdf
```

## Author

[psoubhagya871-lang](https://github.com/psoubhagya871-lang)
