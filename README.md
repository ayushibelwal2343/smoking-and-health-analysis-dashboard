# Smoking and Health Analysis Dashboard

## Project Overview
This project analyzes patient smoking behaviors, demographic distributions, and clinical health indicators using Microsoft Power BI (`Smoking_Health_Analysis.csv`). The interactive dashboard supports exploratory analysis across age groups, blood pressure risk categories, smoking statuses, gender, and geographic regions.

## Repository Structure
- `data/Smoking_Health_Analysis.csv`: Original, unedited source dataset.
- `dashboard/Smoking_and_Health_Analysis_Dashboard.pbix`: Interactive Power BI Desktop dashboard file.
- `dashboard/Smoking_and_Health_Analysis_Dashboard.pdf`: Static PDF export of the finished dashboard page.
- `screenshots/dashboard.png`: Full-screen screenshot of the completed dashboard.
- `README.md`: Documentation covering data preparation, DAX formulas, key findings, and recommendations.

## Data Checks & Preparation
1. **Power Query Cleaning & Validation**:
   - Verified data types for clinical numeric fields (`Systolic_BP`, `Diastolic_BP`, `Total_Cholesterol`, `Resting_Heart_Rate`, `Cigarettes_Per_Day`) and categorical attributes (`Gender`, `Region`, `Smoking Status`, `Diagnosed_Organ`, `Health_Condition`).
   - Checked for missing, blank, or inconsistent text values and standardized category labels while keeping the original CSV untouched inside `data/`.
2. **Calculated Columns (DAX)**:
   - **`Age Group`**: Groups patient ages into brackets (`18-29`, `30-39`, `40-49`, `50-59`, `60+`) to evaluate smoking prevalence across age cohorts.
   - **`BP Risk Category`**: Classifies patients into blood pressure risk tiers (`Normal Range`, `Elevated`, `High`) based on systolic and diastolic readings.
   - **`Estimated Smoking Exposure`**: Categorizes cumulative smoking intensity (`Minimal / No Exposure`, `Low Exposure`, `Moderate Exposure`, `High Exposure`) to examine health condition distribution across exposure tiers.

## KPI Formulas & Measures (DAX)
All KPI cards and charts are dynamically driven by DAX measures and respond interactively to the **Gender** and **Region** slicers:
Total Current Smokers = CALCULATE(COUNTROWS('Smoking_Health_Analysis'), 'Smoking_Health_Analysis'[Smoking Status] = "Current Smoker")
Patients with Elevated BP = CALCULATE(COUNTROWS('Smoking_Health_Analysis'), 'Smoking_Health_Analysis'[BP Risk Category] <> "Normal Range")
Patients with Health Condition = CALCULATE(COUNTROWS('Smoking_Health_Analysis'), 'Smoking_Health_Analysis'[Health_Condition] <> "None")
Avg Cigarettes Per Day = AVERAGE('Smoking_Health_Analysis'[Cigarettes_Per_Day])
Avg Total Cholesterol = AVERAGE('Smoking_Health_Analysis'[Total_Cholesterol])
Key Findings
​Active Smoking Prevalence: Out of 10,000 (10K) total patient records, approximately 3,000 (3K) (30%) are active Current Smokers, averaging roughly 15–18 cigarettes per day, whereas Former Smokers and Never Smokers average near zero daily intake.
​Higher Smoker Concentration in Older Age Groups: Current smokers are most concentrated in the 60+ age group (the largest cohort at over 1,000 active smokers), followed by the 30–39, 40–49, and 50–59 age brackets.
​Widespread Clinical Risk & Conditions: Roughly 7,000 (7K) patients (70% of the cohort) have a recorded health condition, and 6,000 (6K) fall into elevated or high blood pressure risk categories.
​Borderline-High Cholesterol Across All BP Tiers: Average total cholesterol remains elevated around 195–200 mg/dL across High, Elevated, and Normal Range blood pressure categories, showing that normal blood pressure does not rule out elevated cholesterol.
​Organ & Exposure Patterns: Cardiovascular (Heart), respiratory (Lungs), and Liver conditions appear across smoking exposure tiers, reinforcing the link between cumulative smoking exposure and multi-organ morbidity.
​Recommendations
​Prioritize Cessation Outreach for 60+ and Mid-Life Adults: Focus smoking cessation programs, counseling, and nicotine-replacement resources on the 60+ and 30–59 age cohorts, where active smoker counts are highest.
​Bundle Cholesterol Screening with Routine BP Checks: Because average total cholesterol remains elevated (~195–200 mg/dL) even among patients in the Normal Range BP tier, clinicians should pair lipid panels with standard blood pressure screenings.
​Use Smoking Exposure Flags for Early Preventive Screening: Incorporate smoking status and cumulative exposure categories into patient intake workflows to trigger early cardiovascular and pulmonary evaluations.
- **Total Patients** (`10K` / `10,000` overall):
  ```dax
  Total Patients = COUNTROWS('Smoking_Health_Analysis')
