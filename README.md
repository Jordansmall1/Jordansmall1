
## About Me

I am a senior majoring in **Quantitative Economics** at **Indiana University Indianapolis** specializing in **SQL analytics, Python data workflows, and Excel-based financial modeling**.

I transform operational data into **dashboards, forecasts, and pricing tools** that support real business decision-making.
 
---

## Featured Projects

| Project | Description |
|--------|-------------|
| **[Indy Parks Revenue & Elasticity Model](https://github.com/Jordansmall1/Indy-Parks-Revenue-Model)** | Multi-tab Excel system for dashboards, elasticity estimation, revenue forecasting, cost-recovery analysis, and peer-city pricing comparisons |
| **[U.S. Housing & Land Price Forecasting](https://github.com/Jordansmall1/Indiana-University-Housing-Land-Prices-Research)** | ARIMA, AR(1)/AR(2), Holt-Winters models with 95% confidence interval forecasts |
| **[Heart Disease Risk Dashboard](https://github.com/Jordansmall1/Heart_Disease_Risk_Analytics)** | PostgreSQL schemas powering Power BI automation pipelines |

---
## 📊 Featured Analytics Project – Heart Disease Risk Dashboard

<a href="https://github.com/Jordansmall1/Heart_Disease_Risk_Analytics">
  <img src="https://raw.githubusercontent.com/Jordansmall1/Heart_Disease_Risk_Analytics/main/images/J.S heart anlytics-1.png" width="100%" />
</a>

### Heart Disease Risk Analytics  
**Tools:** SQL • Power BI • Excel • CSV Healthcare Data

This project analyzes patient-level heart disease data to identify high-risk populations and key clinical indicators using structured SQL logic and Power BI visualization.

**Key Features**
- Overall disease prevalence and patient KPIs  
- Disease risk segmented by **age group** and **gender**  
- Chest pain classification distribution  
- Cholesterol risk bucket analysis  

### SQL Example – Cholesterol Risk Bucketing

```sql
SELECT
    CASE
        WHEN chol >= 240 THEN 'High (240+)'
        WHEN chol BETWEEN 200 AND 239 THEN 'Borderline (200–239)'
        ELSE 'Normal (<200)'
    END AS chol_risk
FROM public.heart_patient_data;

```
## Technical Skills

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,postgres,excel,powerbi,r,github,vscode,stata" />
</p>

**Programming:** Python, SQL (PostgreSQL), R  
**Analytics:** Regression analysis, time-series forecasting, hypothesis testing  
**Visualization:** Power BI, Matplotlib, Excel dashboards  
**Tools:** GitHub, Jupyter Notebook, VS Code, Stata

## Experience

### Indianapolis Mayor’s Office — Intern  
**Office of Parks & Recreation | Fall 2025**
- Built Excel-based **elasticity and pricing optimization models** evaluating 500+ pricing scenarios for 2026 fee proposals  
- Analyzed **demand elasticity, cost-recovery ratios, and optimal pricing bands**  
- Conducted peer-city benchmarking across 5 U.S. cities  
- Supported CFO-level revenue strategy decisions

### Undergraduate Researcher — Department of Economics  
**Indiana University | 2025–2026**
- Built **AR(1)/AR(2) and ARIMA forecasting models** for U.S. housing prices  
- Performed ACF/PACF diagnostics, log-differencing, and Dickey-Fuller testing  
- Implemented Holt-Winters, naïve, drift, and exponential smoothing models  
- Presented findings at **IU Graduate Day of Scholarship**

---

## Contact

📧 **jordsmal@iu.edu**  
🔗 **https://linkedin.com/in/jordan-small-6b142425a**
