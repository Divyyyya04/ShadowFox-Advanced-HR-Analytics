# ShadowFox Advanced Data Analytics Project
## Employee Attrition & Workforce Analytics Dashboard

### Business objective
Analyze the IBM HR Analytics employee sample to understand employee attrition patterns and provide evidence-based questions and recommendations for HR stakeholders.

### Dataset
- Source file: `WA_Fn-UseC_-HR-Employee-Attrition.csv` (provided by the project user)
- Records: 1,470
- Original fields: 35
- Analysis fields added: `AttritionFlag` and `AgeGroup`
- Note: This is a commonly circulated sample HR analytics dataset, not live company data.

### Project files
- `HR_Cleaned_Data.csv` — cleaned dataset for Power BI import
- `HR_Analytics_Workbook.xlsx` — cleaned data, KPI summary and breakdown tables
- `DAX_Measures.txt` — DAX measures to create in Power BI
- `Business_Insights.pdf` — executive summary and recommendations
- `PowerBI_Build_Guide.md` — dashboard layout and build instructions

### Data preparation performed
1. Loaded the source CSV and retained the original 35 fields.
2. Trimmed leading/trailing whitespace in text columns and standardized Yes/No-style fields.
3. Checked `EmployeeNumber` for duplicates; duplicate IDs found: 0.
4. Checked missing values; missing cells after cleaning: 0.
5. Added `AttritionFlag` (1 = Yes, 0 = No) for analysis.
6. Added `AgeGroup` for age-band comparisons.
7. Retained all original columns to avoid removing potentially useful information.

### Executive KPIs
| KPI | Value |
|---|---:|
| Total employees | 1,470 |
| Employees left | 237 |
| Employees retained | 1,233 |
| Attrition rate | 16.1% |
| Average age | 36.9 |
| Average monthly income | 6,503 |

### Key findings
- The dataset contains 1,470 employee records. 237 employees are marked as having left and 1,233 are marked as retained. Overall attrition is 16.1%.\n- Sales has the highest department attrition rate (20.6%); Human Resources is 19.0% and Research & Development is 13.8%.\n- Overtime employees show 30.5% attrition compared with 10.4% for employees not working overtime. This is an association in this dataset, not proof that overtime causes attrition.\n- Sales Representative has the highest job-role attrition rate at 39.8% (n=83). Interpret small groups carefully.\n- The Under 25 age group has the highest attrition rate at 39.2% (n=97).\n- Employees reporting job satisfaction level 1 have 22.8% attrition; level 4 have 11.3%. Satisfaction is rated on a 1–4 scale in this dataset.\n
### Important limitations
- The data is a sample snapshot and does not contain a reliable employee exit date or monthly time series; do not claim monthly trends.
- The dataset is observational. Differences between groups do not establish causation.
- Always show headcount with attrition rate so small groups are not over-interpreted.
- Salary values are dataset units; do not assume a currency unless independently established.

### Dashboard
The `.pbix` file must be created and saved from Power BI Desktop. The provided files prepare the data, analysis, measures and build plan; they are not a substitute for the native Power BI report file.
