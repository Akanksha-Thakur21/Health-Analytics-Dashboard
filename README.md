# Heart Failure Prediction & Health Analytics Dashboard

## Project Overview

This project focuses on data cleaning, reporting automation, and healthcare data visualization using Power BI. 
The Heart Failure Prediction dataset was analyzed to generate meaningful insights through interactive dashboards.

## Objectives

- Clean and transform raw healthcare data
- Handle missing and inconsistent values
- Improve dataset readability
- Build interactive dashboard visualizations
- Automate report updates using refresh functionality

## Dataset Information

The dataset contains patient health-related information such as:

- Age
- Gender
- Anaemia
- Diabetes
- High Blood Pressure
- Smoking Status
- Platelet Count
- Heart Pump Efficiency
- Kidney Function Level
- Blood Sodium Level
- Follow-up Days
- Patient Outcome

## Data Cleaning & Transformation

The following preprocessing steps were performed using Power Query:

- Removed duplicate records
- Checked and handled missing values
- Converted data types
- Replaced binary values with readable labels:
  - 0 → No / Female / Survived
  - 1 → Yes / Male / Death
- Renamed medical columns for better understanding

## Dashboard Features

### KPI Cards
- Total Patients
- Average Age
- Death Cases
- Survival Rate

### Visualizations
- Donut Chart: Patient Outcome Distribution
- Bar Chart: Patient Outcomes Across Age Groups
- Column Chart: Smoking Impact on Outcomes
- Column Chart: Diabetes Impact on Outcomes
- Line Chart: Heart Performance Trend Over Time
- Donut Chart: High Blood Pressure Distribution by Gender

### Filters
- Gender
- Smoking
- Diabetes
- High Blood Pressure
- Patient Outcome

## Automation Process

When new records are added to the source dataset and the report is refreshed, Power BI automatically:

- Imports updated data
- Applies predefined cleaning transformations
- Updates dashboard visualizations
- Generates updated reports

---

## Tools Used

- Power BI Desktop
- Power Query
- DAX
- Excel / CSV Dataset

---

## Outcome

This project demonstrates the use of Power BI for healthcare analytics, automated data cleaning, 
and interactive reporting to generate meaningful insights from patient health data.
<img width="1437" height="794" alt="Screenshot 2026-05-27 215717" src="https://github.com/user-attachments/assets/78fafe3d-93a7-426b-bb1a-8d3854ae3ffd" />


