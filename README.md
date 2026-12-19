# Apollo Hospitals – Appointment & No-Show Analysis

## Project Overview

Healthcare organisations depend on efficient appointment management to improve patient experience, optimise doctor utilisation, and maximise operational revenue.

This project analyses appointment data from Apollo Hospitals to understand patient booking behaviour, identify factors associated with appointment no-shows, evaluate reminder effectiveness, and assess financial and operational performance.

The objective is to transform raw appointment data into actionable business insights that can help improve appointment attendance, resource allocation, and overall hospital efficiency.

## Business Problem

Apollo Hospitals operates across multiple Indian cities and receives appointments through different booking channels, including its mobile application, website, call centre, walk-ins, and partner applications.

Patient no-shows and cancellations can create challenges such as:

- Reduced utilisation of doctors and available appointment slots.
- Potential loss of consultation revenue.
- Inefficient scheduling and resource allocation.
- Disruption to patient care and appointment availability.

This analysis aims to answer key business questions and identify opportunities to improve appointment management.

## Dataset Description

The analysis uses two datasets:

| Dataset | Description | Records |
|---|---|---:|
| `apollo_appointments_fact.csv` | Appointment-level transactional data | 75,000 |
| `apollo_doctors_dim.csv` | Doctor-level information | 320 |

**Appointments Dataset:** Contains appointment dates, booking channels, patient demographics, appointment status, consultation fees, reminders, revenue, waiting time, and satisfaction scores.

**Doctors Dataset:** Contains doctor information such as specialty, experience, consultation fees, ratings, availability, and teleconsultation support.

The two datasets are connected using `doctor_id`.

## Tools & Technologies

- **Python** – Data analysis and manipulation
- **Pandas** – Data cleaning, transformation, and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualisation
- **Seaborn** – Statistical visualisation
- **Google Colab** – Development environment
- **GitHub** – Project documentation and version control

## Project Workflow & Analysis

### 1. Business Overview
- Analyse appointment volume across years, months, and quarters.
- Examine appointment status distribution.
- Understand booking channel contribution.
- Identify overall appointment trends.

### 2. No-Show Analysis
- Calculate the overall appointment no-show rate.
- Analyse no-shows across medical specialties and cities.
- Evaluate the impact of booking lead time.
- Examine no-show patterns by day of the week and time of day.
- Compare attendance across appointment types and booking channels.

### 3. Reminder & Patient Engagement Analysis
- Compare no-show rates across different reminder combinations.
- Evaluate the relationship between previous no-shows and future attendance.
- Analyse appointment attendance among Apollo members and non-members.
- Compare first-time and repeat patient attendance patterns.

### 4. Patient & Demographic Segmentation
- Analyse appointment behaviour across age groups and gender.
- Examine no-show patterns among patients with different chronic conditions.
- Explore visit reasons and patient demographics.
- Study age distribution across selected medical specialties.

### 5. Financial Performance Analysis
- Estimate the gross potential consultation fee value associated with no-show appointments.
- Analyse realised revenue across specialties and cities.
- Compare revenue across appointment types.
- Examine payment methods and insurance coverage.
- Evaluate patient out-of-pocket payments.

### 6. Doctor Utilisation & Service Quality
- Analyse doctor utilisation across specialties.
- Evaluate average patient waiting time.
- Compare waiting time across specialties and appointment periods.
- Examine the relationship between consultation duration and patient satisfaction.
- Explore the association between doctor experience and standard consultation fees.

## Key Findings

The analysis produced the following observations:

| Metric | Finding |
|---|---:|
| Total appointments | 75,000 |
| Overall no-show rate | 15.94% |
| Estimated gross potential fee value of no-shows | ₹1.97 crore |
| Average patient waiting time | 11.55 minutes |
| Highest revenue-generating city | Bengaluru |
| Highest average revenue appointment type | Home Visit |
| Highest doctor utilisation specialty | Gastroenterology |
| Experience vs. standard consultation fee correlation | 0.278 |
| Consultation duration vs. satisfaction correlation | -0.004 |

### Important Observations

- Appointment no-shows represent an opportunity to improve scheduling and patient engagement.
- Reminder combinations are associated with differences in appointment attendance.
- Previous patient no-show behaviour is useful for identifying groups that may require additional engagement.
- Bengaluru contributes the highest realised revenue among the analysed cities.
- The relationship between doctor experience and standard consultation fees is weakly positive.
- Consultation duration has almost no linear correlation with patient satisfaction in this dataset.

*Note: These are descriptive and observational findings. They do not establish causation.*

## Business Recommendations

Based on the analysis, the following actions could be considered:

1. **Improve reminder strategies:** Use appointment reminders to encourage attendance, particularly for patient segments with higher observed no-show rates.
2. **Prioritise high-risk appointments:** Identify patterns involving previous no-shows, booking lead time, appointment type, and booking channel.
3. **Optimise appointment scheduling:** Review high-demand periods and specialty-level utilisation to improve slot allocation.
4. **Improve patient engagement:** Develop targeted engagement strategies for first-time patients and patients with a history of missed appointments.
5. **Monitor financial performance:** Track realised revenue, appointment completion, and potential fee opportunities associated with missed appointments.
6. **Enhance service quality:** Monitor waiting times and doctor utilisation to identify opportunities for operational improvement.


## Skills Demonstrated

- Exploratory Data Analysis (EDA)
- Data Cleaning and Preprocessing
- Data Aggregation and Grouping
- Business KPI Analysis
- Patient Segmentation
- Financial and Revenue Analysis
- Healthcare Operations Analysis
- Data Visualisation
- Business Insights and Recommendations

## Project Outcome

This project demonstrates how Python-based exploratory data analysis can be used to investigate healthcare appointment patterns, understand operational challenges, and generate business insights.

It provides a data-driven foundation for improving patient attendance, doctor utilisation, appointment scheduling, and hospital operational efficiency.

---

## Link to the .ipynb file

https://colab.research.google.com/drive/1dUBywMCmbjm-uVpxCqAtYX4F3h172pp_?usp=sharing
