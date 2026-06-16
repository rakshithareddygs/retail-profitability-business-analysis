# Retail Profitability & Business Performance Analysis

### Identifying Margin Drains, Discount Thresholds, and Sustainable Growth Drivers

## Project Overview

This project explores retail sales and profitability patterns to identify business drivers, evaluate operational performance, and generate actionable insights through data analysis and visual exploration.

---

## Business Questions

### 1. Where are the major systemic margin drains?

Analyzed category, sub-category, sales contribution, profit contribution, and margin efficiency.

### 2. At what discount threshold does profitability deteriorate?

Evaluated discount behavior and its relationship with profit erosion.

### 3. Which customer segments and regions generate sustainable business performance?

Compared transaction volume, profitability, and segment-level efficiency.

### 4. Which states and cities create a sales–profit paradox?

Identified locations producing high revenue but weak or negative profitability.

### 5. Does logistics performance influence business outcomes?

Measured whether shipping turnaround materially impacts sales and profitability.

### 6. Which quarter performs best?

Evaluated seasonal performance patterns and growth behavior.

---

## Dataset Preparation

### Data Inspection

- Dataset structure validation
- Data type assessment
- Missing value analysis
- Duplicate detection

### Strategic Data Cleaning

- Removed identifier columns with no analytical contribution
- Evaluated postal code usability
- Categorized variables into numerical, categorical, and temporal groups
- Created engineered variables for downstream analysis

### Outlier Treatment

- Identified outliers using IQR-based methods
- Applied controlled treatment while preserving business interpretability

---

## Exploratory Data Analysis

### Key Findings

#### Profitability is not driven by sales volume alone

High revenue categories did not always translate into stronger margins.

#### Discounting emerged as the strongest profitability suppressor

Increasing discount levels showed a clear negative relationship with profit.

#### Regional performance varied significantly

West and East consistently outperformed Central regions in profitability.

#### Sales–Profit Paradox exists

Several states and cities generated strong revenue but produced limited or negative profit.

#### Operational delay showed minimal influence

Shipping duration demonstrated weaker business impact compared with pricing and category decisions.

#### Quarter 4 delivered the strongest performance

Sales and profitability exhibited a clear upward seasonal trend.

---

## Modelling

To validate whether profitability patterns could be learned from engineered variables:

Models explored:

- Logistic Regression
- Random Forest

---

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## Repository Structure

```text
├── README.md
├── Sample - Superstore.csv 
├── Superstore_Sales_and_Profit_analysis.ipynb 
```

---

## Business Outcome

This project demonstrates an analytical workflow that combines:

Business Understanding → Data Cleaning → EDA → Insight Generation → Decision Support → Validation

The analysis prioritizes actionable business interpretation and business-oriented decision making.
