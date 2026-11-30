# HR Analytics Dashboard | Power BI

## Project Overview

The HR Analytics Dashboard is an interactive Power BI project designed to analyse employee attrition and explore workforce trends.

The dashboard helps HR teams understand how employee attrition is distributed across different categories, including age, gender, education, department, job role, salary slab, and years at the company.

It provides a visual overview of workforce data and helps identify patterns that HR teams can investigate further to support employee retention and workforce planning.

## Business Objectives

- Analyse overall employee attrition.
- Understand attrition trends across different age groups and genders.
- Identify job roles and salary slabs with higher attrition.
- Explore attrition across education levels and departments.
- Provide an interactive dashboard for exploring HR data.

## Tools and Technologies

- **Microsoft Power BI Desktop** – Dashboard development and data visualisation.
- **Power Query** – Data cleaning and transformation.
- **DAX** – Creating measures and performing calculations.
- **CSV** – Source dataset.

## Key Performance Indicators (KPIs)

The dashboard includes the following KPIs:

1. **Employee Count** – Total number of employees represented in the dataset.
2. **Attrition Count** – Number of employees who left the organisation.
3. **Attrition Rate** – Percentage of employees who left.
4. **Average Age** – Average age of employees.
5. **Average Years at Company** – Average employee tenure.
6. **Average Monthly Income** – Average monthly income of employees.

## Dashboard Visualisations

The dashboard includes:

- **Attrition by Education** – Donut chart showing attrition across education levels.
- **Attrition by Age Group** – Column chart showing attrition across age groups.
- **Job Role vs Job Satisfaction** – Matrix comparing job roles and satisfaction levels.
- **Attrition by Salary Slab** – Bar chart analysing attrition across salary categories.
- **Attrition by Job Role** – Bar chart comparing attrition across different job roles.
- **Attrition by Years at Company** – Area chart showing attrition across employee tenure.
- **Attrition by Gender** – Treemap displaying attrition distribution by gender.
- **Department Slicer** – Allows users to filter the dashboard by department.

## Interactive Features

- Department-level filtering using a slicer.
- Interactive visualisations.
- Dynamic KPI updates based on selected filters.
- Cross-filtering between connected visuals.

## Data Preparation

Power Query was used to prepare the dataset before building the report.

The preparation process included:
- Reviewing the dataset.
- Reviewing the dataset and its columns.
- Checking data quality and missing values.
- Removing the YearsWithCurrManager column as part of the data-cleaning process.
- Proceeding with KPI creation and dashboard development using the remaining columns.

## DAX and Calculations

DAX measures are used to calculate and display key HR metrics.

Example measures:

**Total Employees**
```dax
Total Employees =
DISTINCTCOUNT(HR_Analytics[EmpID])
```

**Attrition Count**
```dax
Attrition Count =
CALCULATE(
    DISTINCTCOUNT(HR_Analytics[EmpID]),
    HR_Analytics[Attrition] = "Yes"
)
```

**Attrition Rate**
```dax
Attrition Rate =
DIVIDE(
    [Attrition Count],
    [Total Employees],
    0
)
```

*Note: These are example measures for calculating employee-level metrics. The table name and measures should match the final Power BI model.*

## Challenges and Learnings

During this project, I gained practical experience in:

- Understanding and preparing HR datasets.
- Working with Power Query for data transformation.
- Creating DAX measures for HR KPIs.
- Selecting suitable visualisations for different business metrics.
- Building interactive reports using slicers.
- Understanding how filters affect dashboard calculations.
- Presenting workforce insights through visual reporting.

## Business Value

The dashboard provides HR teams with a consolidated view of employee attrition and workforce patterns.

It helps identify areas where attrition is comparatively higher, allowing HR teams to investigate potential issues and make more informed workforce decisions.

## Conclusion

This project helped me develop practical skills in Microsoft Power BI, Power Query, DAX, and data visualisation. It also improved my understanding of how business data can be transformed into meaningful insights through interactive dashboards.

