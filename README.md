# HR Employee Analytics Dashboard (Power BI)

## Project Objective
To understand the workforce and find which groups of employees leave the company most often, so HR can focus its retention efforts.

## Business Problem
When employees leave, a company spends time and money replacing them. This dashboard shows who is leaving, so HR knows where to look first.

## Dataset used
- <a href="https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset">IBM HR Analytics Employee Attrition (fictional data, 1,470 employees)</a>
- <a href="HR%20Analytics%20Dashboard.pbix">Power BI file</a>

## Questions (KPIs)
- How many employees are there, and how many have left?
- What is the attrition rate?
- Which departments, job roles and age groups have the highest attrition?
- How is attrition related to overtime and business travel?
- How do income and experience differ across job roles?

## Process
- Loaded the CSV into Power Query and set data types.
- Removed the EmployeeCount, Over18 and StandardHours columns.
- Renamed EmployeeNumber to EmployeeID.
- Added Age Group columns and DAX measures, including Attrition Rate.
- Built three report pages with KPI cards, charts and slicers.

## DAX Measures
```
Total Employees = DISTINCTCOUNT(Employee_Data[EmployeeID])

Attrition Rate =
DIVIDE(
    CALCULATE(DISTINCTCOUNT(Employee_Data[EmployeeID]), Employee_Data[Attrition] = "Yes"),
    DISTINCTCOUNT(Employee_Data[EmployeeID]),
    0
)
```

## Dashboard
### HR Overview
Headcount, active employees, leavers and attrition rate, with the workforce split by department, job role, age and gender.

![HR Overview](overview.png)

### Attrition
Who has left, by job role, department, age group, overtime and business travel.

![Attrition](attrition.png)

### Employee Insights
Income, salary hikes, experience and training across departments and job roles.

![Employee Insights](employee_insights.png)

## Project Insight
- 237 of 1,470 employees left, an attrition rate of 16.1%.
- Sales has the highest department attrition (20.6%), while Research & Development has the most leavers (133).
- Sales Representatives have the highest job role attrition (39.8%).
- Employees under 25 have the highest age group attrition (39.2%).
- Attrition is 30.5% among employees who work overtime, compared with 10.4% among those who do not.
- Frequent travellers have 24.9% attrition, compared with 8.0% for non-travellers.
- Leavers earned less on average ($4,787 per month) than those who stayed ($6,833).

## Highest Attrition Rates
The charts on the Attrition page show numbers of leavers. Rates allow fair comparison between groups of different sizes.

| Group | Left / Total | Attrition Rate |
|---|---|---|
| Sales Representatives | 33 / 83 | 39.8% |
| Under 25 | 38 / 97 | 39.2% |
| Works overtime | 127 / 416 | 30.5% |
| Travels frequently | 69 / 277 | 24.9% |
| Laboratory Technicians | 62 / 259 | 23.9% |

## Recommendations
- Review overtime levels and workload.
- Check pay and career paths for Sales Representatives, who have the lowest average monthly income ($2,626).
- Strengthen onboarding and mentoring for employees under 25.
- Ask leavers why they are going, to test what these patterns suggest.

## Final Conclusion
HR should look first at overtime, Sales Representative roles and support for employees under 25. These patterns show links with attrition, not proven causes.
