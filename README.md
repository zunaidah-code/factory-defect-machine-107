# 🏭 Manufacturing Defect Analysis: Machine 107
![Factory Defect Dashboard](dashboard.png)
### Machine 107 defect increase from 2.55% to 7.72% due to overheat | 1,844 inspection records

### Investigating a Threefold Increase in Machine Defect Rate

An end-to-end manufacturing quality analytics case study using 1,844 simulated inspection records to investigate defect patterns, identify potential contributing factors and recommend corrective actions.

![Excel](https://img.shields.io/badge/Microsoft_Excel-Data_Cleaning-217346?logo=microsoftexcel)
![Power BI](https://img.shields.io/badge/Power_BI-Dashboard-F2C811?logo=powerbi)
![Analytics](https://img.shields.io/badge/Analytics-Exploratory_Data_Analysis-0078D4)
![Dataset](https://img.shields.io/badge/Dataset-Synthetic-8B5CF6)
![Industry](https://img.shields.io/badge/Industry-Manufacturing-64748B)

---

## 1. Project Overview

This portfolio project presents a simulated manufacturing quality case study designed to demonstrate the application of data analytics to industrial quality management.

Using synthetic manufacturing inspection and machine downtime records, the project investigates defect patterns, machine performance and potential operational factors associated with declining production quality.

The analysis demonstrates an end-to-end analytical workflow, from data preparation and exploratory data analysis to dashboard development and evidence-based business recommendations.

| Project Information | Description |
|---|---|
| Industry Domain | Manufacturing |
| Project Type | Descriptive and Diagnostic Analytics |
| Dataset Type | Synthetic (Simulated Manufacturing Data) |
| Project Purpose | Data Analytics Portfolio |
| Analysis Period | February – June 2026 |
| Inspection Records | 1,844 |
| Downtime Records | 64 |
| Machines | 12 |
| Production Lines | 4 |
| Tools | Microsoft Excel and Power BI |
| Maximum Acceptable Defect Rate | 2.50% |

---

## 2. Executive Summary

Machine 107 was identified as a priority for further investigation following a significant increase in its defect rate from 2.55% in February to 7.72% in June.

During the same period, its recorded operating temperature increased from 61.7°C to 75.4°C, suggesting overheating as a potential contributing factor.

| Key Performance Indicator | Finding |
|---|---|
| Machine 107 Defect Rate | 2.55% → 7.72% |
| Absolute Increase in Defect Rate | 5.17 percentage points |
| Relative Increase in Defect Rate | 202.7% |
| Temperature Increase | +13.7°C |
| Line C Defect Rate | 3.19% |
| Machine 107 Total Downtime | 1,645 minutes |
| Overheating-Related Downtime | 85% of Machine 107 downtime |

The findings support prioritising Machine 107 for technical inspection, corrective maintenance and subsequent performance monitoring within the simulated manufacturing scenario.

---

## 3. Business Problem

In the simulated manufacturing environment, Production Line C exceeded the maximum acceptable defect rate of 2.50%, raising concerns regarding operational efficiency and product quality.

Management requires a data-driven investigation to identify machines requiring corrective action and potential operational factors associated with elevated defect rates.

### Business Questions

1. Which production lines exceed the maximum acceptable defect rate?
2. Which machines require priority investigation?
3. How do machine defect rates change over time?
4. Is elevated operating temperature associated with increased defect rates?
5. What are the major recorded causes of machine downtime?
6. Are there differences in defect rates between day and night shifts?
7. What corrective actions should management prioritise?

### Project Objectives

- Identify production lines and machines with elevated defect rates.
- Investigate patterns in machine temperature, defect rates and downtime.
- Develop a Power BI dashboard to communicate manufacturing performance.
- Formulate evidence-based recommendations to support quality improvement.

---

## 4. Analytical Workflow

```mermaid
flowchart TD
    A[Business Understanding] --> B[Data Understanding]
    B --> C[Data Cleaning and Validation]
    C --> D[Exploratory Data Analysis]
    D --> E[Power BI Dashboard]
    E --> F[Business Insights]
    F --> G[Corrective Action Recommendations]
    G --> H[Proposed Performance Monitoring]
```

The project follows a structured analytical workflow that connects business requirements, data preparation, analysis, visualisation and decision-making.

---

## 5. Tools and Technical Skills

### Tools Used

| Tool | Application |
|---|---|
| Microsoft Excel | Data cleaning, preparation and validation |
| Microsoft Power BI | Data analysis, interactive visualisation and dashboard development |
| Descriptive Analytics | Defect rate calculation and performance comparison |
| Diagnostic Analytics | Investigation of potential contributing factors |
| Data Storytelling | Communication of analytical findings and business recommendations |

### Technical Competencies Demonstrated

- Data cleaning and preprocessing
- Data quality assessment
- Data validation
- Exploratory Data Analysis (EDA)
- Key Performance Indicator (KPI) analysis
- Trend analysis
- Comparative analysis
- Manufacturing quality analysis
- Dashboard development
- Business intelligence

### Business Competencies Demonstrated

- Business problem formulation
- Critical thinking
- Evidence-based decision-making
- Operational performance evaluation
- Analytical reporting
- Data storytelling
- Continual Quality Improvement (CQI)

---

## 6. Dataset Overview

This project uses synthetic manufacturing data representing a simulated factory environment.

The dataset contains manufacturing inspection and machine downtime records representing operational scenarios, including product defects, temperature variations, machine downtime and data quality inconsistencies.

### Dataset Scope

| Data Category | Description |
|---|---|
| Inspection Records | 1,844 records |
| Downtime Records | 64 records |
| Machines | 12 machines |
| Production Lines | 4 production lines |
| Production Shifts | Day and night shifts |
| Time Period | February – June 2026 |

### Inspection Data

The inspection records contain information related to:

- Inspection dates
- Machine identification
- Production lines
- Production shifts
- Quantity of units
- Defect quantities
- Machine temperature

### Machine Downtime Data

The downtime records contain information related to:

- Machine identification
- Downtime duration
- Recorded causes of downtime

### Data Disclosure

- **Dataset type:** Synthetic (simulated data)
- **Industry domain:** Manufacturing
- **Purpose:** Analytical practice and portfolio development
- **Data confidentiality:** No actual manufacturing or commercially sensitive records are used.

The dataset is used to demonstrate analytical methodology, technical competencies and business problem-solving skills rather than to evaluate the performance of an actual manufacturing facility.

---

## 7. Data Cleaning and Preparation

Data cleaning was performed using Microsoft Excel to improve data quality, consistency and reliability before further analysis.

### Data Quality Issues and Corrective Actions

| Data Quality Issue | Records Affected | Corrective Action |
|---|---:|---|
| Duplicate records | 20 | Removed |
| Missing quantity values | 74 | Removed |
| Defect quantities exceeding total units | 10 | Removed |
| Inconsistent shift labels | 266 | Standardised |
| Inconsistent date entries | 176 | Corrected |
| Missing or invalid temperature readings | 69 | Retained and documented |

### Data Cleaning Summary

- Removed 104 invalid or duplicate records.
- Standardised 266 shift labels.
- Corrected 176 date entries.
- Retained 69 records without valid temperature readings for other relevant analyses.

Records without valid temperature readings were retained because they could still provide useful information for analyses that did not require temperature data.

This approach preserves usable data while maintaining transparency regarding data quality limitations.

### Data Quality Principles

The following data quality dimensions were considered:

| Dimension | Application |
|---|---|
| Accuracy | Identification of invalid defect quantities |
| Completeness | Identification of missing values |
| Consistency | Standardisation of shift labels and dates |
| Uniqueness | Removal of duplicate records |
| Validity | Identification of invalid temperature readings |

---

## 8. Key Performance Indicators

The analysis focuses on the following manufacturing quality and operational performance indicators.

| KPI | Purpose |
|---|---|
| Defect Rate (%) | Evaluate manufacturing quality |
| Machine Temperature (°C) | Monitor machine operating conditions |
| Total Downtime (minutes) | Evaluate operational disruption |
| Downtime by Cause | Identify maintenance priorities |
| Production Line Defect Rate (%) | Compare production line performance |
| Shift Defect Rate (%) | Compare quality performance between shifts |

### Defect Rate Formula

**Defect Rate (%) = (Total Defective Units / Total Units) × 100**

The maximum acceptable defect rate for this simulated case study is **2.50%**.

### Performance Classification

| Defect Rate | Performance Status |
|---|---|
| At or below 2.50% | Within acceptable limit |
| Above 2.50% | Exceeds acceptable limit |

---

## 9. Exploratory Data Analysis (EDA)

Exploratory data analysis was conducted to identify patterns, performance differences and potential factors associated with manufacturing defects.

### 9.1 Production Line Performance

Compared defect rates across four production lines against the maximum acceptable defect rate of 2.50%.

**Purpose:** Identify production lines requiring corrective action.

### 9.2 Machine Performance

Investigated machine-level defect rates and compared performance across 12 machines.

**Purpose:** Identify machines requiring priority investigation.

### 9.3 Monthly Defect Trends

Examined changes in defect rates throughout the analysis period.

**Purpose:** Identify deterioration or improvement in manufacturing quality.

### 9.4 Temperature and Defect Trends

Compared changes in recorded machine temperatures and defect rates over time.

**Purpose:** Investigate temperature as a potential contributing factor to manufacturing defects.

### 9.5 Machine Downtime

Examined recorded downtime duration and downtime causes.

**Purpose:** Identify potential maintenance priorities and sources of operational disruption.

### 9.6 Production Shift Performance

Compared defect rates between day and night shifts.

**Purpose:** Identify potential differences in production quality across operating shifts.

---

## 10. Power BI Dashboard

![Manufacturing Defect Analysis Dashboard](dashboard.png)

The Power BI dashboard presents manufacturing quality indicators and operational performance insights to support data-driven decision-making.

The dashboard communicates findings related to:

- Production line performance
- Machine-level defect rates
- Monthly defect trends
- Machine temperature
- Machine downtime
- Production shift performance

[View Full Dashboard](dashboard.png)

---

## 11. Key Findings and Business Insights

### Finding 1: Production Line C Exceeded the Acceptable Defect Rate

Production Line C recorded a defect rate of **3.19%**, exceeding the maximum acceptable rate of 2.50% by 0.69 percentage points.

| Indicator | Value |
|---|---:|
| Maximum Acceptable Defect Rate | 2.50% |
| Line C Defect Rate | 3.19% |
| Difference | +0.69 percentage points |
| Relative Exceedance | 27.6% |

Line C was the only production line that exceeded the specified threshold.

**Business implication:**

Production Line C should be prioritised for further investigation to identify potential sources of quality deterioration.

### Finding 2: Machine 107 Demonstrated Significant Quality Deterioration

Machine 107 recorded a substantial increase in its defect rate between February and June.

| Indicator | February | June | Change |
|---|---:|---:|---:|
| Defect Rate | 2.55% | 7.72% | +5.17 percentage points |
| Machine Temperature | 61.7°C | 75.4°C | +13.7°C |

The defect rate increased by approximately **202.7%**, reaching approximately three times its February level.

The increase occurred alongside rising machine temperature, suggesting overheating as a potential contributing factor.

However, the observed relationship does not establish causation.

**Business implication:**

Machine 107 should be prioritised for technical inspection, particularly its temperature-related operating conditions.

### Finding 3: Overheating Dominated Machine 107 Downtime

Machine 107 recorded a total downtime of **1,645 minutes**, equivalent to approximately 27.4 hours.

| Indicator | Value |
|---|---:|
| Total Downtime | 1,645 minutes |
| Total Downtime in Hours | 27.4 hours |
| Proportion Attributed to Overheating | 85% |

Overheating was the dominant recorded cause of downtime for Machine 107.

**Business implication:**

Inspection of the cooling system and other temperature-related components should be prioritised to reduce operational disruption.

### Finding 4: Night Shift Recorded a Higher Defect Rate

The night shift recorded a higher defect rate than the day shift.

| Production Shift | Defect Rate |
|---|---:|
| Day Shift | 2.05% |
| Night Shift | 2.43% |
| Absolute Difference | 0.38 percentage points |
| Relative Difference | 18.5% |

Although both overall shift-level defect rates remained below the maximum acceptable threshold, the observed difference warrants further investigation.

**Business implication:**

Operating conditions across shifts should be reviewed to identify potential differences affecting production quality.

---

## 12. Business Recommendations

Based on the analytical findings, the following corrective and preventive actions are proposed for the simulated manufacturing scenario.

| Priority | Recommended Action | Expected Outcome |
|---|---|---|
| High | Inspect Machine 107's cooling system, temperature sensors and mould. | Identify potential technical causes of elevated temperature and defects. |
| High | Implement corrective maintenance based on technical inspection findings. | Improve machine reliability and manufacturing quality. |
| High | Monitor Machine 107 for four weeks following corrective maintenance. | Evaluate the effectiveness of corrective actions. |
| Medium | Establish routine temperature and defect rate monitoring. | Support early identification of abnormal performance trends. |
| Medium | Investigate operating conditions between day and night shifts. | Identify opportunities to improve production consistency. |
| Medium | Review maintenance and quality performance indicators periodically. | Support continual quality improvement. |

---

## 13. Proposed Performance Monitoring

The following indicators are recommended to evaluate the effectiveness of the proposed corrective actions.

| Performance Indicator | Current Baseline | Proposed Target |
|---|---|---|
| Machine 107 Defect Rate | 7.72% in June | Below 2.50% |
| Line C Defect Rate | 3.19% | At or below 2.50% |
| Total Machine 107 Downtime | 1,645 minutes over the analysis period | Reduction over a comparable period |
| Overheating-Related Downtime | 85% of total machine downtime | Reduction from baseline |
| Temperature | 75.4°C in June | Within validated machine operating specifications |

### Proposed Monitoring Process

```mermaid
flowchart TD
    A[Technical Inspection] --> B[Corrective Maintenance]
    B --> C[Four-Week Performance Monitoring]
    C --> D[Evaluate Defect Rate and Operating Conditions]
    D --> E{Performance Targets Achieved?}
    E -->|Yes| F[Standardise Improvements]
    E -->|No| G[Further Investigation]
    G --> B
    F --> H[Continual Performance Monitoring]
```

The targets represent proposed success measures rather than achieved results.

Actual post-maintenance data would be required to evaluate the effectiveness of corrective actions.

---

## 14. Limitations

The following limitations should be considered when interpreting the findings:

- The analysis is based on synthetic manufacturing data and does not represent the actual performance of a manufacturing facility.
- Observed relationships may reflect assumptions embedded within the simulated dataset.
- The concurrent increase in machine temperature and defect rates does not establish a causal relationship.
- Some inspection records contain missing or invalid temperature readings.
- The five-month analysis period may not adequately represent long-term manufacturing performance.
- Other potential contributing factors require additional operational data and technical investigation.
- The proposed corrective actions require validation using actual operational data before real-world implementation.
- The effectiveness of the proposed recommendations has not been empirically validated.

---

## 15. Future Enhancements

The project can be extended to incorporate advanced statistical analysis, predictive analytics and automated quality monitoring.

| Enhancement | Proposed Method | Business Purpose |
|---|---|---|
| Statistical Analysis | Pearson or Spearman correlation | Assess the relationship between machine temperature and defect rates |
| Hypothesis Testing | Appropriate statistical significance tests | Evaluate differences between production shifts |
| Statistical Process Control | Control charts | Identify abnormal process variation |
| Regression Analysis | Suitable regression models | Investigate potential predictors of manufacturing defects |
| Predictive Analytics | Python and machine learning | Predict elevated defect rates based on operating conditions |
| Automated Monitoring | Automated data pipelines and dashboards | Improve monitoring efficiency |
| Early Warning System | Threshold-based or predictive alerts | Support timely corrective action |

### Proposed Project Progression

```mermaid
flowchart TD
    A[Descriptive and Diagnostic Analytics] --> B[Statistical Analysis]
    B --> C[Predictive Analytics]
    C --> D[Automated Quality Monitoring]
    D --> E[Data-Driven Decision Support]
```

The current project focuses on descriptive analytics, diagnostic exploration and business intelligence. Advanced statistical modelling and machine learning are proposed as future enhancements.

---

## 16. Repository Structure

```text
factory-defect-machine-107/
│
├── README.md
│   └── Project documentation
│
├── factory_practice.xlsx
│   └── Original simulated dataset
│
├── factory_practice clean.xlsx
│   └── Cleaned and prepared dataset
│
├── dashboard.png
│   └── Power BI dashboard screenshot
│
└── Project 1 - Factory Defect Analysis Machine 107.pdf
    └── Full analytical report
```

---

## 17. Project Deliverables

| Deliverable | Description |
|---|---|
| [Original Dataset](factory_practice.xlsx) | Original synthetic manufacturing dataset |
| [Cleaned Dataset](factory_practice%20clean.xlsx) | Prepared and validated dataset |
| [Power BI Dashboard](dashboard.png) | Visual representation of manufacturing performance and analytical findings |
| [Full Analytical Report](Project%201%20-%20Factory%20Defect%20Analysis%20Machine%20107.pdf) | Detailed analysis, findings and recommendations |

---

## 18. Conclusion

This simulated manufacturing case study demonstrates the application of data analytics to quality management, operational performance evaluation and evidence-based decision-making.

Through systematic data cleaning, exploratory data analysis and Power BI visualisation, Machine 107 was identified as a priority for further investigation within the simulated manufacturing environment.

The project demonstrates how analytical findings can be translated into actionable maintenance recommendations, performance monitoring strategies and continual quality improvement initiatives.

Although the dataset is synthetic, the analytical methodology is transferable to real-world manufacturing and quality assurance applications, subject to appropriate validation.

---

## About the Author

**Zunaidah binti Sabudin**

Industrial Physics | Quality Assurance | Data Analytics

With a background in Industrial Physics and Institutional Academic Quality Assurance, I am interested in applying data analytics and data science to quality management, organisational performance and evidence-based decision-making.

My professional interests include:

- Data analytics and data science
- Business intelligence and data visualisation
- Quality management and performance monitoring
- Continual quality improvement
- Evidence-based decision-making

[GitHub Profile](https://github.com/zunaidah-code)

---

### Project Keywords

`Data Analytics` `Manufacturing Analytics` `Quality Assurance` `Business Intelligence` `Exploratory Data Analysis` `Data Cleaning` `Microsoft Excel` `Power BI` `Synthetic Data` `Defect Analysis` `Diagnostic Analytics` `Continual Quality Improvement`
