# Power BI Dashboard Build Guide

## 1. Import data
1. Open Power BI Desktop.
2. Select **Get data → Text/CSV**.
3. Choose `HR_Cleaned_Data.csv`.
4. Select **Load** (the file is already prepared for analysis).

## 2. Create measures
1. In the Fields pane, select the imported table.
2. Select **Modeling → New measure**.
3. Open `DAX_Measures.txt`, copy one measure at a time, and paste into the formula bar.
4. The assumed table name is `HR_Employee_Data`. If Power BI uses a different name, rename the table or replace the name in each formula.

Format `Attrition Rate` and `Overtime Attrition Rate` as Percentage.

## 3. Suggested executive layout
Top row — KPI cards:
- Total Employees
- Employees Left
- Attrition Rate
- Average Age

Middle row:
- Clustered bar: Attrition count by Department
- Bar: Attrition rate by JobRole
- Column: Attrition rate by AgeGroup

Bottom row:
- Donut: Employees by Attrition (Yes/No)
- Bar: Attrition rate by OverTime
- Bar: Attrition count by JobSatisfaction

## 4. Add slicers
Add slicers for:
- Department
- Gender
- JobRole
- OverTime
- BusinessTravel

## 5. Design guidance
- Use a clean light or dark background with consistent typography.
- Put KPI cards across the top.
- Use descriptive chart titles and data labels where helpful.
- Keep attrition rates formatted as percentages.
- Avoid too many colors; use one accent color to highlight attrition.
- Check that slicers filter all relevant visuals.

## 6. Save and export
1. Save as `ShadowFox_HR_Attrition_Dashboard.pbix`.
2. Export a PDF or take clear screenshots for the repository.
3. Put the `.pbix` and screenshots in the project folders before final GitHub submission.

## 7. Suggested dashboard title
**Workforce Attrition | Executive HR Overview**

## 8. Data interpretation
This is a cross-sectional sample. It supports comparisons across departments, roles, age bands and other employee attributes, but it does not support time-based trend claims or causal conclusions.
