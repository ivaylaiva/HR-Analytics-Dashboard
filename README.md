# HR Analytics Dashboard | Tableau

An interactive Human Resources analytics dashboard built in **Tableau** using an employee dataset. The dashboard explores workforce size, employee attrition, demographics, departments, education fields, age groups, and job satisfaction.


## Dashboard overview

The dashboard includes the following KPI cards and visual analyses:

### Key performance indicators
- **Employee Count** — total employee count in the dataset.
- **Attrition Count** — number of employees marked as having left.
- **Attrition Rate** — attrition count divided by employee count.
- **Active Employees** — employee count less attrition count.
- **Average Age** — average employee age.

### Visualizations
- **Attrition by Gender**
- **Department-wise Attrition**
- **Number of Employees by Age Group**
- **Job Satisfaction Rating**
- **Education Field-wise Attrition**
- **Attrition Rate by Gender for Different Age Groups**

The workbook also includes an age-bin size parameter used by the age-group analysis.

## Files in this project

Suggested repository structure:

```text
HR-Analytics-Dashboard/
│
├── README.md
├── HR_Analytics_Dashboard.twb
├── HR Data.xlsx
├── HR_background.png

```

| File | Description |
|---|---|
| `HR_Analytics_Dashboard.twb` | Tableau workbook containing the dashboard and worksheets. |
| `HR Data.xlsx` | Excel data source used by the workbook. It contains one sheet named `HR data`. |
| `HR_background.png` | Background image used to style the dashboard. |


There are two identical `.twb` files in the supplied project folder. Keep just one copy in GitHub to avoid confusion. The suggested filename above is the one to use.

## Tools used

- **Tableau Desktop / Tableau Public** — data visualization and dashboard development.
- **Microsoft Excel (.xlsx)** — source data.
- **PNG image** — dashboard background.

## Dataset

The workbook connects to an Excel file with a single worksheet named `HR data`. The source contains 39 columns, including fields such as:

- Employee Number and Employee Count
- Age and Gender
- Department and Job Role
- Attrition and Over Time
- Education and Education Field
- Business Travel and Marital Status
- Job Satisfaction and Environment Satisfaction
- Monthly Income and Total Working Years
- Years at Company and Years in Current Role

The dashboard uses these fields to examine workforce composition and attrition patterns.

## Dashboard Preview

![HR Analytics Dashboard](HR%20ANALYTICS%20DASHBOARD.png)










