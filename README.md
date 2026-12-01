
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:101827,45:6D5BD0,100:22D3EE&height=190&section=header&text=TIME%20SERIES%20ANALYSIS&fontSize=35&fontColor=FFFFFF&fontAlignY=38&desc=Internship%20Task%2003%20%7C%20Airline%20Passenger%20Forecasting&descAlignY=62&descSize=15" width="100%" alt="Time Series Analysis Header"/>

<h2>✈️ Airline Passenger Trend & Forecasting</h2>

<p>
Analyzing historical monthly passenger data through trend decomposition, moving average smoothing, seasonal analysis and ARIMA-based forecasting.
</p>

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white"/>
<img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white"/>
<img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Statsmodels-4051B5?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white"/>

<br/><br/>

<img src="https://img.shields.io/badge/INTERNSHIP-TASK%2003-A78BFA?style=flat-square"/>
<img src="https://img.shields.io/badge/DATASET-144%20MONTHS-22D3EE?style=flat-square"/>
<img src="https://img.shields.io/badge/MODEL-SEASONAL%20ARIMA-FB7185?style=flat-square"/>

</div>

---

## 🎯 Project Overview

This project focuses on analyzing historical airline passenger data to understand long-term growth, recurring seasonal patterns and monthly passenger trends.

Using Python, Pandas, NumPy, Matplotlib and Statsmodels, I implemented time-series visualization, multiplicative seasonal decomposition, moving average smoothing and seasonal ARIMA forecasting.

The project also includes a chronological train-test split and Root Mean Squared Error (RMSE) evaluation to measure forecast error against unseen historical observations.

**The objective was to understand historical passenger demand patterns and evaluate a statistical forecasting approach using time-dependent data.**

## 📈 Dataset Overview

| Dataset Metric | Value |
|---|---:|
| Dataset | Airline Passengers |
| Time period | 1949–1960 |
| Total observations | **144 months** |
| Data frequency | Monthly |
| First recorded month | January 1949 |
| Last recorded month | December 1960 |
| Original features | 2 |
| Passenger count minimum | 104 |
| Passenger count maximum | 622 |
| Training observations | **132** |
| Testing observations | **12** |

### Dataset Features

| Column | Description |
|---|---|
| `Month` | Monthly date of observation |
| `Passengers` | Recorded airline passenger count |

---

## ⚙️ What I Implemented

### 01. Time-Series Data Loading & Preparation

Loaded the airline passenger CSV using Pandas, converted the `Month` column into datetime format and assigned it as the DataFrame time index.

**Outcome:** Prepared 144 monthly observations spanning 12 years for chronological time-series analysis.

### 02. Historical Trend Visualization

Created a time-series line plot to inspect passenger counts over the complete historical period.

The visualization revealed a consistent upward movement alongside recurring seasonal fluctuations.

**Outcome:** Identified long-term passenger growth and recurring patterns in monthly observations.

### 03. Trend & Seasonality Decomposition

Implemented multiplicative seasonal decomposition using `seasonal_decompose()` from Statsmodels.

Separated the time series into its main components:

- **Trend:** Long-term passenger growth.
- **Seasonality:** Repeating yearly passenger fluctuations.
- **Residual:** Remaining variation not explained by trend and seasonal components.

**Outcome:** Visualized the separate trend, seasonal and residual components to understand the structure of passenger demand.

### 04. Moving Average Smoothing

Implemented rolling averages using two different windows:

| Moving Average | Window |
|---|---:|
| Short-term moving average | 6 months |
| Long-term moving average | 12 months |

Compared both smoothed series with the original passenger data using Matplotlib.

**Outcome:** The 12-month moving average provided a smoother view of the long-term trend, while the six-month average retained more short-term variation.

### 05. Chronological Train-Test Split

Separated the historical dataset into training and testing periods without randomly shuffling time-dependent observations.

| Dataset Split | Observations |
|---|---:|
| Training data | 132 months |
| Testing data | 12 months |
| Total | 144 months |

The final 12 months were reserved as the test period for evaluating the forecast.

**Outcome:** Established a chronological evaluation setup in which earlier observations were used for model fitting and the final year was held out for testing.

### 06. Seasonal ARIMA Forecasting

Implemented an ARIMA-based time-series forecasting model with a seasonal component using Statsmodels.

**Model configuration:**

| Parameter | Value |
|---|---|
| ARIMA order | (2, 1, 1) |
| Seasonal order | (1, 1, 1, 12) |
| Seasonal period | 12 months |
| Forecast horizon | 12 months |

The fitted model generated forecasts for the final 12-month test period.

**Outcome:** Implemented a seasonal statistical forecasting pipeline to estimate passenger counts beyond the training period.

### 07. Forecast Evaluation Using RMSE

Compared the generated 12-month forecast against actual passenger counts using Mean Squared Error from Scikit-learn and calculated its square root.

**Recorded evaluation result:**

<div align="center">

<img src="https://img.shields.io/badge/RMSE-21.17%20Passengers-A78BFA?style=for-the-badge"/>

</div>

The executed notebook reported:

`RMSE = 21.16996463074816`

**Outcome:** Quantified forecast error in passenger-count units and generated a forecast-versus-actual comparison plot.

**Model limitation:** The recorded Statsmodels output included a maximum-likelihood convergence warning. Therefore, this RMSE should be treated as the recorded evaluation result of this model run, not as evidence of a fully optimized or production-ready forecasting model.

### 08. Forecast Visualization

Created a comparison plot containing the historical training series, actual test observations and predicted passenger values.

**Outcome:** Produced a visual comparison for inspecting how the model's forecast followed the historical test-period pattern.

---

## 📊 Measurable Results & Findings

### Historical Passenger Growth

| Metric | Value |
|---|---:|
| January 1949 passenger count | 112 |
| July 1960 passenger count | 622 |
| Growth between these observations | Approximately 5.55× |

### Average Monthly Passengers by Year

| Year | Average Monthly Passengers |
|---|---:|
| 1949 | 126.67 |
| 1950 | 139.67 |
| 1951 | 170.17 |
| 1952 | 197.00 |
| 1953 | 225.00 |
| 1954 | 238.92 |
| 1955 | 284.00 |
| 1956 | 328.25 |
| 1957 | 368.42 |
| 1958 | 381.00 |
| 1959 | 428.33 |
| 1960 | 476.17 |

### Seasonal Findings

The notebook's decomposition interpretation identifies July as the recurring seasonal peak and February as the lowest month.

This indicates that passenger volumes followed a repeating annual pattern alongside the longer-term upward trend.

### Forecasting Performance

| Evaluation Metric | Recorded Value |
|---|---:|
| Training period | 132 months |
| Testing period | 12 months |
| Forecast horizon | 12 months |
| Model | Seasonal ARIMA |
| RMSE | **21.17 passengers** |
| Model convergence | Warning recorded |

---

## 🧰 Technology Stack

| Technology | Application |
|---|---|
| Python | Core implementation |
| Pandas | Data loading and time-index preparation |
| NumPy | Numerical operations and RMSE calculation |
| Matplotlib | Time-series and forecast visualization |
| Statsmodels | Seasonal decomposition and ARIMA modelling |
| Scikit-learn | Mean Squared Error calculation |
| Jupyter Notebook | Interactive implementation and execution |

---

## 📁 Repository Structure

```text
Rahi022-Rahi_Patel_Task_3_Time-Series-Analysis/
│
├── airline-passengers.csv
│
├── Rahi_Patel_Task_3_Time_Series_Analysis_
│   Complete_Solution.ipynb
│
└── README.md
```

---

## ▶️ Run the Project Locally

### 1. Clone the repository

```bash
git clone https://github.com/Rahi022/Rahi022-Rahi_Patel_Task_3_Time-Series-Analysis.git

cd Rahi022-Rahi_Patel_Task_3_Time-Series-Analysis
```

### 2. Install dependencies

```bash
pip install pandas numpy matplotlib statsmodels scikit-learn jupyter
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

`Rahi_Patel_Task_3_Time_Series_Analysis_Complete_Solution.ipynb`

Execute the notebook cells in sequence to reproduce the analysis, decomposition, moving averages, forecasting and RMSE evaluation.

---

## 🔍 Project Outcome

Implemented an end-to-end time-series analysis and forecasting workflow using 144 monthly airline passenger observations covering 1949–1960.

The work included trend and seasonal decomposition, six-month and twelve-month moving average smoothing, a chronological 132/12 training-testing split, seasonal ARIMA forecasting and forecast evaluation with a recorded RMSE of 21.17 passengers.

The project demonstrates practical implementation of historical trend analysis, seasonal pattern investigation and statistical forecasting, while documenting the model convergence limitation observed during execution.

---

## 🔮 Future Improvements

- Investigate and resolve the SARIMA convergence warning.
- Compare alternative seasonal ARIMA configurations.
- Evaluate forecasts using additional metrics such as MAE and MAPE.
- Examine residual autocorrelation and forecast diagnostics.
- Compare against seasonal-naive and other baseline forecasts.

*These are proposed improvements, not completed implementations in this repository.*

---

## 👨‍💻 Author

**Rahi Patel**

B.Tech Computer Science & Engineering (AI/ML)  
GSFC University, Vadodara

<a href="https://github.com/Rahi022">
<img src="https://img.shields.io/badge/GitHub-Rahi022-101827?style=for-the-badge&logo=github&logoColor=A78BFA"/>
</a>

<a href="https://www.linkedin.com/in/rahi-patel-277637318">
<img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge"/>
</a>

---

<div align="center">

**Internship Task 03 — Time Series Analysis**

*Understanding historical patterns and evaluating data-driven forecasts.*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:101827,45:6D5BD0,100:22D3EE&height=100&section=footer" width="100%"/>

</div>
