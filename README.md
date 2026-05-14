# TTC Transit Delays During Major Downtown Events

Causal impact analysis and predictive modelling of Toronto Transit Commission (TTC) delays using 11 years of transit delay logs, major event schedules, weather data, and machine learning.

---

## Project Overview

Major downtown events in Toronto, including sports games and concerts, create sudden spikes in transit demand that frequently lead to TTC delays. Transit responses are often reactive, with additional staffing and operational adjustments deployed only after congestion has already formed.

This project develops a proactive, data-driven forecasting framework to identify when and where severe TTC delays are most likely during major event days.

The analysis combines:
- TTC delay incident logs
- Sports and concert event schedules
- Weather data
- Geospatial distance modelling
- Causal inference (Difference-in-Differences)
- Machine learning classification models

The project focuses on identifying operational risk zones, quantifying the causal impact of events on delays, and generating actionable recommendations for TTC event management.

---

## Key Findings

### The “Doughnut Effect”
Severe delays peak not directly at event venues, but within the surrounding 1–2 km transfer zone where passengers merge into the broader network.

![Doughnut Effect](images/doughnut_effect.png)

---

### Multi-Event Congestion Tipping Point
Multiple concurrent events create a super-additive congestion effect, sharply increasing severe delay risk across the network.

![Multi Event Impact](images/multi_event_impact.png)

---

### Causal Evidence Using Difference-in-Differences
Events causally increase TTC delay severity within the 1–2 km transfer ring.

Key estimated effects:
- +6.56 minutes average delay increase
- +7.05 percentage point increase in severe delay probability
- Highly significant treatment effects (p < 0.001)

![DiD Analysis](images/did_analysis_2x2.png)

---

### Predictive Modelling Performance
A classification framework was developed to predict severe delays (≥15 minutes) using event, spatial, weather, and temporal features.

Best model:
- Logistic Regression
- ROC AUC ≈ 0.72

![ROC Curve](images/roc_curve.png)

---

### Key Predictors of Severe Delays

Important predictive factors included:
- Distance to event venue
- Multi-event nights
- Rush hour
- Snowfall
- Weather severity
- Transit mode

![Feature Importance](images/feature_importance.png)

---

## Business Problem

The TTC frequently experiences operational stress during large downtown events. Current management approaches are largely reactive and struggle to prevent crowding, severe delays, and cascading network disruptions.

This project addresses several operational questions:

- Which stations experience the greatest event-related disruption?
- Do events causally increase delays?
- Which conditions create the highest operational risk?
- Can severe delays be predicted before they occur?
- How should TTC allocate resources proactively during major events?

---

## Methodology

### 1. Data Engineering
- Integrated 62,702 TTC delay incidents (2014–2025)
- Merged sports and concert event schedules (~3,195 events)
- Added hourly weather observations using Meteostat
- Created geospatial distance bands relative to venues
- Engineered event, weather, temporal, and spatial features

### 2. Exploratory Data Analysis
- Delay severity by distance band
- Event vs non-event comparisons
- Station hotspot analysis
- Multi-event congestion effects
- Weather interaction analysis

### 3. Causal Inference
A Difference-in-Differences (DiD) framework was implemented:

- Treatment group: stations 1–2 km from event venues
- Control group: stations 3–5 km away

The model estimated the causal impact of events while controlling for:
- Weather
- Rush hour
- Weekday/weekend
- Station fixed effects
- Month fixed effects

### 4. Predictive Modelling
Classification models:
- Logistic Regression
- Random Forest
- XGBoost

Regression models:
- Linear Regression
- Random Forest Regressor
- XGBoost Regressor

Classification successfully identified severe delay risk, while regression analysis showed that delay duration is primarily driven by incident type rather than external factors.

---

## Recommendations

The project proposes a 3-tier TTC Event Risk Framework:

| Risk Level | Scenario | Operational Response |
|---|---|---|
| Level 1 – Moderate | Single event, normal weather | Standard monitoring |
| Level 2 – High | Multiple events or rush-hour overlap | Surge staffing, standby vehicles |
| Level 3 – Critical | Multi-event + snow/ice | Event command response, crowd-control deployment |

Additional recommendations:
- Prioritise staffing in the 1–2 km transfer zone
- Deploy gap trains during high-risk evenings
- Integrate weather-conditioned operational planning
- Move toward headway-based operations

---

## Tech Stack

| Category | Tools |
|---|---|
| Programming | Python |
| Data Analysis | pandas, numpy |
| Visualisation | matplotlib, seaborn, plotly |
| Machine Learning | scikit-learn, XGBoost |
| Statistical Modelling | statsmodels |
| Weather API | Meteostat |
| Notebook Environment | Jupyter Notebook |

---

## Repository Structure

```text
ttc-transit-delay-analysis/
├── Final_Project_TTC.ipynb
├── report/
│   └── TTC_Transit_Delays_Report.pdf
├── images/
│   ├── doughnut_effect.png
│   ├── multi_event_impact.png
│   ├── did_analysis_2x2.png
│   ├── roc_curve.png
│   └── feature_importance.png
├── data/
│   └── README.md
├── requirements.txt
├── .gitignore
└── README.md
```

---

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/ttc-transit-delay-analysis.git
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Download required datasets

Instructions are provided in:

```text
data/README.md
```

### 4. Run the notebook

Open:

```text
Final_Project_TTC.ipynb
```

and run the cells sequentially.

---

## Report

The complete written report containing:
- methodology
- statistical analysis
- Difference-in-Differences results
- predictive modelling
- operational recommendations

is available in:

```text
report/TTC_Transit_Delays_Report.pdf
```

---

## Key Portfolio Highlights

This project demonstrates:
- End-to-end analytics pipeline development
- Geospatial feature engineering
- Causal inference using Difference-in-Differences
- Predictive modelling for operational forecasting
- Explainable machine learning
- Business-focused analytics communication
- Translation of analytics into operational strategy