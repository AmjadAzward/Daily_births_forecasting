# Daily Births (Healthcare Demand) Forecasting

<div align="center">

**Time Series Forecasting Mini-Project**

Forecasting daily births for hospital staffing and bed planning, and learning what to do when the data are mostly random noise.

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Statsmodels](https://img.shields.io/badge/Statsmodels-Time_Series-4051B5?style=for-the-badge)

</div>

---

## Table of Contents

- [Project Overview](#project-overview)
- [Objectives](#objectives)
- [Dataset](#dataset)
- [Project Workflow](#project-workflow)
- [Forecasting Models](#forecasting-models)
- [Results and Model Comparison](#results-and-model-comparison)
- [Key Findings](#key-findings)
- [Technologies Used](#technologies-used)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Future Improvements](#future-improvements)
- [References](#references)
- [Author](#author)

## Project Overview

This project analyses the **total daily female births in California during 1959** (365 days) and forecasts the **next 30 days** to support hospital staffing and bed planning.

The data are small and clean but mostly random. The project shows how to test whether any model beats a simple average, and what to recommend to a hospital administrator when none does.

The work follows a five-day time-series forecasting workflow, from initial data exploration through model evaluation and interpretation. Data are always split in time order and never shuffled.

## Objectives

- Explore the level, variability and patterns in daily births.
- Test for weekly and monthly seasonality.
- Check duplicates, missing values and outliers.
- Run ADF and KPSS tests and resample to weekly and monthly means.
- Build moving-average, exponential-smoothing, AR, MA and ARIMA models.
- Compare every model with a simple training-average baseline, including across eight test windows.
- Write a short, practical note for a hospital administrator.

## Dataset

The project uses the **Daily Total Female Births in California, 1959** dataset.

| Property | Description |
|---|---|
| Dataset | Total daily female births in California |
| Time period | 1 January 1959 - 31 December 1959 |
| Number of observations | 365 |
| Frequency | Daily |
| Target variable | Births |
| Unit | Births per day |
| Summary | Mean 42.0, standard deviation 7.3, range 23 to 73 |
| Missing values | None |

Only female births are counted, so total births would be roughly double. The methods and conclusions are unchanged. If `daily_female_births.csv` is missing, the notebook downloads it from the original public source.

## Project Workflow

The project is organised around five stages:

### Day 1 - Data Import and Exploration

- Load the data, parse dates and set the index.
- Run basic exploration and plot the daily counts.

### Day 2 - Time-Series Components and Exploratory Analysis

- Plot 7-day and 30-day rolling mean and standard deviation.
- Decompose with a weekly period.
- Test day-of-week and monthly effects with box plots and F-tests.

### Day 3 - Preprocessing and Stationarity

- Check duplicates, missing values and outliers.
- Run ADF and KPSS tests and explain the disagreement.
- Resample to weekly and monthly averages.
- Plot ACF and PACF.

### Day 4 - Forecasting Models

- Fit moving-average, exponential-smoothing, AR, MA and ARIMA models.
- Choose orders using ACF/PACF and AIC.

### Day 5 - Evaluation and Interpretation

- Test on the last 30 days and compare with the training-average baseline.
- Repeat on eight 30-day windows to check for luck.
- Forecast January 1960 and write the note for a hospital administrator.

## Forecasting Models

Seven forecasting approaches are compared:

| Model | Description |
|---|---|
| Training Mean (baseline) | Average of all training days. |
| Moving Average (7, flat) | Mean of the last 7 days, held flat. |
| Moving Average (30, flat) | Mean of the last 30 days, held flat. |
| Simple Exponential Smoothing | Level only; fitted smoothing level 0.05. |
| AR(7) | Autoregressive model; order chosen by AIC. |
| MA(7) | Moving-average time series model of order 7 (not the 7-day average above). |
| ARIMA(1,1,1) | Lowest AIC of 30 combinations. |

"Moving Average (7, flat)" holds the last 7-day average constant, whereas "MA(7)" is a moving-average time series model.

## Results and Model Comparison

The last 30 days (2 to 31 December 1959) form the test set; the earlier 335 days are training data.

| Model | MAE | RMSE | MAPE | MSE gain vs mean (%) |
|---|---:|---:|---:|---:|
| **Training mean (baseline)** | **5.57** | **6.64** | **13.3%** | **0.0%** |
| MA(7) | 5.68 | 6.78 | 13.6% | -4.2% |
| AR(7) | 5.81 | 6.99 | 14.1% | -10.8% |
| Moving average (30, flat) | 6.27 | 7.12 | 15.9% | -15.1% |
| ARIMA(1,1,1) | 6.30 | 7.16 | 16.0% | -16.3% |
| Simple exp. smoothing | 6.34 | 7.20 | 16.1% | -17.7% |
| Moving average (7, flat) | 7.23 | 8.38 | 18.9% | -59.4% |

*Errors are in births per day. A negative MSE gain means the model is worse than the training average.*

**No model beat the baseline.** The training average has the lowest MAE, MSE and RMSE. Across eight 30-day windows, ARIMA(1,1,1), AR(7) and exponential smoothing averaged an MAE of 5.58, 5.58 and 5.62 against 5.61 for the plain mean, which is no real difference.

## Key Findings

- Daily counts average 42 with a standard deviation of 7.3, close to the 6.5 expected from pure chance (the square root of the mean).
- Both a weekly effect (Sunday lowest at 38.9, Tuesday and Wednesday highest at 43.8) and a monthly effect (May 39.0 up to September 48.2) are statistically significant but small compared with the daily noise.
- ADF says the series is stationary (p = 0.0001) but KPSS disagrees (p = 0.01) because of an upward drift through the year; the first difference passes both tests.
- Ljung-Box shows weak autocorrelation (lag-1 ACF about 0.22), with small spikes at lags 7 and 21.
- ARIMA residuals are clean, so the model captured the linear structure there is, which is not enough to beat the average.
- Because the data are mostly noise, planning should use the average and a range rather than daily forecasts.

### 30-Day Forecast and Planning Note

ARIMA(1,1,1) refitted on all 365 days gives a flat forecast of about **43.8 births per day** with a 95% interval of roughly 29.7 to 58.0.

**Note for a hospital administrator:** plan around the average (about 42 female births a day, roughly double for total births) and a planning range of 27 to 57 that covers about 95% of days; adjust rosters for the small weekday and seasonal patterns (quieter Sundays, busier autumn); review the average and range monthly; and prefer a simple, explainable average over complex models.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Jupyter Notebook | Analysis and experimentation |
| Pandas | Data loading, manipulation and time-series indexing |
| NumPy | Numerical operations |
| Matplotlib | Data visualisation |
| Statsmodels | Decomposition, stationarity tests, smoothing, ARIMA and SARIMA |
| Scikit-learn | Forecast evaluation metrics |
| SciPy | One-way ANOVA (F-test) for weekly and monthly effects |

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/AmjadAzward/Daily_Births_Forecasting.git
cd Daily_Births_Forecasting
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv venv
```

Activate it:

**macOS / Linux**

```bash
source venv/bin/activate
```

**Windows**

```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install pandas numpy scipy matplotlib statsmodels scikit-learn jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `daily_births_forecasting.ipynb` and run the cells from top to bottom (Kernel > Restart & Run All). The notebook also works in Google Colab.

> **Dataset note:** Keep `daily_female_births.csv` in the same directory as the notebook. If it is missing, the notebook downloads it from the original public source (internet connection required).

## Project Structure

```text
Daily_Births_Forecasting/
│
├── daily_births_forecasting.ipynb
│   └── Complete five-stage analysis and forecasting workflow (executed, with outputs)
│
├── daily_female_births.csv
│   └── California daily female births (1959)
│
├── daily_births_forecasting_report.pdf
│   └── Project report: findings, charts and model evaluation
│
├── daily_births_forecasting_report.docx
│   └── Editable Word version of the report
│
├── figures/
│   └── Charts used in the report
│
├── results/
│   └── Metric tables and forecasts exported as CSV
│
└── README.md
    └── Project documentation
```

*The notebook creates the `figures/` and `results/` folders when it is run.*

## Future Improvements

- Use several years of total births instead of one year of female births.
- Add weekday and holiday indicators.
- Test count-data models such as Poisson or negative binomial regression.
- Include information on scheduled deliveries.

## References

1. Total daily female births in California, 1959. Time Series Data Library (R. J. Hyndman), originally from Newton, H. J. (1988), *TIMESLAB: A Time Series Analysis Laboratory*. https://github.com/jbrownlee/Datasets
2. Box, G. E. P., Jenkins, G. M., Reinsel, G. C., & Ljung, G. M. *Time Series Analysis: Forecasting and Control*. Wiley.
3. Hyndman, R. J., & Athanasopoulos, G. *Forecasting: Principles and Practice*. https://otexts.com/fpp3/
4. Statsmodels documentation. https://www.statsmodels.org/
5. Scikit-learn documentation. https://scikit-learn.org/stable/

## Author

**Amjad Azward**

- GitHub: [@AmjadAzward](https://github.com/AmjadAzward)
- Email: amjadazward693@gmail.com

---

<div align="center">

**Daily Births (Healthcare Demand) Forecasting | Time Series Analysis | Python**

</div>
