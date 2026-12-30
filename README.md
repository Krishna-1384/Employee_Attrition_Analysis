# Employee Attrition Analysis

## Project Overview

An end-to-end exploratory data analysis project focused on identifying employee characteristics associated with attrition and providing data-driven employee retention recommendations.

## Dataset Details

- **Dataset:** IBM HR Analytics Employee Attrition & Performance
- **Total records:** 1,470
- **Original columns:** 35
- **Processed columns:** 33
- **Domain:** Human Resources Analytics
- **Target variable:** Attrition (Yes/No)

## Tools and Technologies

- Python
- Pandas
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook

## Project Workflow

1. Data loading and inspection
2. Data quality assessment
3. Data cleaning and preprocessing
4. Feature engineering
5. Descriptive statistics and KPI calculation
6. Exploratory data analysis
7. Data visualization
8. Correlation analysis
9. Statistical hypothesis testing
10. Business recommendations

## Key Performance Indicators

| Metric | Value |
|---|---:|
| Total Employees | 1,470 |
| Employees Left | 237 |
| Employees Retained | 1,233 |
| Attrition Rate | 16.12% |
| Retention Rate | 83.88% |

## Key Findings

- Employees working overtime exhibited an attrition rate of 30.53%, compared with 10.44% among employees not working overtime.
- Employees who left earned approximately 30% less on average than retained employees.
- Employees who left had shorter average organizational tenure.
- Sales Representatives exhibited the highest observed attrition rate among job roles.

## Statistical Analysis

- Pearson correlation analysis
- Chi-square test of independence for overtime and attrition
- Welch's t-test for monthly income
- Welch's t-test for employee tenure
- Significance level: 0.05

## Business Recommendations

- Review workload and overtime policies.
- Evaluate compensation competitiveness.
- Strengthen employee onboarding and early-career support.
- Investigate retention challenges in high-attrition job roles.
- Monitor employee satisfaction and work-life balance.

## How to Run

1. Clone the repository.
2. Install dependencies using `pip install -r requirements.txt`.
3. Open `notebook/employee_attrition_analysis.ipynb`.
4. Run all notebook cells.

## Limitations

The analysis identifies statistical associations rather than causal relationships. The observed attrition proportion does not represent an annual turnover rate. No predictive machine learning model was developed.

## Author

Krishna Gond