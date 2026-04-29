# California Pay Equity Analysis (1st Place Datathon Winner 🏆)

**1st Place Winner — Datathon 2026 (Los Angeles)**

This project analyzed long-term wage inequality in the United States using the **NLSY97 longitudinal labor market dataset** to answer a major policy question:

> Did California’s 2018 Salary History Ban reduce gender wage inequality?

Our team built an end-to-end labor economics analysis pipeline that combined:

- Data Cleaning
- Exploratory Data Analysis
- Econometric Modeling
- Causal Inference
- Policy Recommendations
- Executive-Level Visual Storytelling

---

# Competition Achievement

🏆 **1st Place — Datathon 2026 (Los Angeles)**

Our project was selected as the top submission for combining:

- Strong statistical rigor
- Clear business/policy storytelling
- Effective visualization design
- Actionable policy recommendations

:contentReference[oaicite:1]{index=1}

---

# Business Problem

Despite decades of equal pay legislation:

- Gender wage gaps persist
- Racial wage gaps persist
- Economic mobility remains uneven

We wanted to determine:

1. How large is the unexplained gender wage gap?
2. Does California’s salary history ban reduce wage inequality?
3. What policy actions should organizations and governments take?

:contentReference[oaicite:2]{index=2}

---

# Dataset

**National Longitudinal Survey of Youth (NLSY97)**

The dataset tracks U.S. workers from adolescence into adulthood.

### Dataset Size

- **194,545 total observations**
- **26 variables**
- **1997–2021 time horizon**
- **8,984 individuals**

:contentReference[oaicite:3]{index=3}

---

# Data Cleaning Pipeline

We cleaned and transformed raw labor market data by:

- Removing invalid wage records
- Filtering wages below federal minimum wage
- Decoding demographic variables
- Creating age features
- Creating employment duration features
- Creating policy treatment variables

Created variables:

- `Post2018`
- `CA_Proxy`
- `Treated`

:contentReference[oaicite:4]{index=4}

---

# Exploratory Data Analysis

We analyzed:

- Wage distributions
- Job mobility trends
- Occupation wage differences
- Education returns
- Gender wage differences
- Regional wage trends

### Key Finding

Women consistently earned less than men across nearly every major category.

:contentReference[oaicite:5]{index=5}

---

# Econometric Models

We built multiple models to test wage inequality:

### 1. Baseline OLS
Measured unexplained wage differences after controlling for:

- Education
- Tenure
- Occupation
- Region
- Time effects

### 2. Difference-in-Differences (DiD)

Used California’s salary history ban as a policy experiment:

- Treatment group = West (California proxy)
- Control group = Rest of U.S.
- Post-treatment = Post-2018

### 3. Sex-Stratified OLS

Measured how wage drivers differ between men and women.

### 4. Race-Stratified OLS

Measured wage differences within racial groups.

:contentReference[oaicite:6]{index=6}

---

# Key Findings

### Gender Wage Gap

- Male average wage: **$14.33**
- Female average wage: **$12.96**

Median gender wage gap:

**4.8 cents on the dollar**

:contentReference[oaicite:7]{index=7}

---

# California Salary Ban Findings

The policy did **not show strong evidence of immediately reducing wage inequality.**

Post-2018:

- West wages increased
- Rest of U.S. wages increased
- Gender gaps persisted

There was no strong visual evidence of a major post-policy break.

:contentReference[oaicite:8]{index=8}

---

# Tools Used

- R
- Tidyverse
- Econometrics
- Difference-in-Differences
- Regression Modeling
- Data Visualization

---

# Repository Structure

```bash
california-pay-equity-analysis/
│
├── data_cleaning/
├── exploratory_analysis/
├── modeling/
├── visualizations/
├── presentation/
└── README.md
```

---

# Why This Project Matters

This project demonstrates:

✅ Econometrics  
✅ Causal Inference  
✅ Policy Analytics  
✅ Data Cleaning  
✅ Statistical Modeling  
✅ Executive Storytelling  
✅ Data Visualization  

And most importantly:

🏆 **Winning analytical work under competition constraints**
