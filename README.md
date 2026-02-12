# Telecom Subscription Credit Risk Modeling using IBM SPSS Modeler

## Project Overview

This project focuses on identifying telecom subscribers who are likely to default on payments within 30, 60, and 90 days.

The analysis was conducted using IBM SPSS Modeler (Clementine) by applying both statistical and artificial intelligence-based algorithms. The entire workflow follows the CRISP-DM methodology.

The dataset contains 25,000 subscriber records created on 01.03.2018.

## Business Objective

To predict the probability of non-payment (default) within:

- 30 days
- 60 days
- 90 days

The objective is to support telecom operators in reducing financial risk by identifying high-risk subscribers and enabling proactive intervention strategies.

---

## Methodology: CRISP-DM Framework

### 1. Business Understanding

- Define risk prediction problem.
- Identify key financial and behavioral risk indicators.
- Determine performance metrics for model comparison.
- Establish integration path into decision support systems.

---

### 2. Data Understanding

Dataset: Ecmp_Crdt_Scr_BA.xls

Key concepts included:

- Active Line Count
- Inactive Line Count
- MO (Mobile Originated) SMS
- MT (Mobile Terminated) SMS
- Overdue Count
- Overdue Sequential behavior
- LST6 (Last 6 Months)
- LST12 (Last 12 Months)

Initial steps:

- Variable type analysis
- Missing value detection
- Outlier identification
- Correlation analysis
- Distribution visualization

---

### 3. Data Preparation

Feature engineering was performed to enrich predictive power:

New variables created:

- Subscriber_Age = Current_Date - Birth_Date
- Average usage metrics
- Ratio-based indicators
- Overdue frequency rates
- Activity flags (binary variables)
- Behavioral trend indicators (LST6, LST12 metrics)

Data preprocessing included:

- Missing value treatment
- Outlier handling
- Variable transformation
- Normalization where necessary
- Target variable creation (30, 60, 90 day default flags)

---

### 4. Modeling

Two different modeling approaches were applied:

#### Statistical Model

- Logistic Regression

Performance evaluation:
- ROC Curve
- AUC
- Confusion Matrix
- Accuracy
- Precision
- Recall

Model interpretation:
- Coefficient analysis
- Variable significance
- Odds ratio interpretation

#### Artificial Intelligence Model

- Decision Tree / Neural Network (AI-based algorithm)

Performance evaluation:
- ROC Curve
- AUC
- Gain Chart
- Lift Analysis
- Classification metrics

Model interpretation:
- Feature importance ranking
- Non-linear pattern detection

---

### 5. Model Evaluation

Comparative analysis included:

- AUC comparison
- Stability analysis
- Sensitivity vs specificity trade-off
- Business cost impact evaluation

Findings:

- AI model captured non-linear risk behaviors more effectively.
- Logistic Regression provided higher interpretability.
- Combined usage improves decision-making reliability.

---

### 6. Model Integration (Deployment)

Proposed integration:

- Risk segmentation scoring
- Threshold-based intervention triggers
- Automated flagging of high-risk subscribers
- Integration into Decision Support Systems

Possible use cases:

- Early collection campaigns
- Credit limit adjustment
- Proactive customer retention strategies

---

## Model Combination Strategy

When both models are used together:

- Logistic regression provides explainability.
- AI model improves predictive accuracy.
- Ensemble approach increases robustness.
- Risk bands can be created based on consensus scoring.

---

## Skills Demonstrated

- End-to-end CRISP-DM implementation
- Telecom risk modeling
- Feature engineering
- Statistical modeling
- Artificial intelligence modeling
- Model performance comparison
- Business interpretation of predictive models
- Decision support system integration
- SPSS Modeler stream design with SuperNodes

---

## Tools Used

- IBM SPSS Modeler (Clementine)
- Excel (Data Source)
- Statistical Modeling Techniques
- Artificial Intelligence Algorithms

---

## Key Outcomes

- Identified high-risk subscriber segments
- Developed predictive models for 30/60/90 day default probability
- Compared statistical and AI-based performance
- Proposed model integration into business processes

---

## Future Improvements

- Implement ensemble stacking
- Add time-series behavioral modeling
- Perform cross-validation stability testing
- Develop real-time scoring API
- Automate reporting dashboard
