# Hospital Readmissions SQL Analysis

![Hospital](https://images.unsplash.com/photo-1587351021759-3e566b6af7cc?auto=format&fit=crop&w=1200&q=80)

## Business Problem

Hospitals may face financial penalties when patients are readmitted within 30 days of discharge. This project examines ten years of data from 130 US hospitals to identify patient, diagnosis, and care patterns associated with higher readmission risk. The goal is to help care teams identify patients who may need additional support, focus follow-up resources, and reduce avoidable readmissions.

## Dataset and Tool Used

**Diabetes 130-US Hospitals for Years 1999–2008**

The dataset contains hospital encounters for patients with diabetes, collected from 130 US hospitals over ten years.

**Citation:** Clore, J., Cios, K., DeShazo, J., & Strack, B. (2014). *Diabetes 130-US Hospitals for Years 1999-2008* [Dataset]. UCI Machine Learning Repository. [https://doi.org/10.24432/C5230J](https://doi.org/10.24432/C5230J).

## Tools / Technique

- Database: MySQL Workbench
-  Technique: CTEs, Window Functions (RANK, NTILE), CASE-based tiering, correlated subqueries, and multi-table joins

## Approach and Methodology

The SQL workflow performs these preparation steps:

- Inspects the source tables and counts their rows.
- Replaces `?` markers with SQL `NULL` in selected fields: race, weight, payer code, medical specialty, and diagnosis fields.
- Changes `diag_1` to `VARCHAR(20)` and replaces remaining `?` values with `NULL`.
- Calculates missing-value percentages for selected columns.
- Drops `weight` because it has a high proportion of missing values.
- Checks repeated patient records and creates `diabetic_data_dedup` using the minimum encounter ID for each patient.
- Deletes selected discharge disposition IDs associated with hospice, expiration, or invalid/unknown categories.
- Creates and populates admission source and discharge disposition lookup tables.
- Adds `age_midpoint` based on the age bracket.

## Key SQL Techniques

- Common table expressions (CTEs)
-  Window functions: `RANK()` `OVER` (PARTITION BY) to rank medication burden within age groups, `NTILE()` to build rank qurtiles.
-  `CASE` - base tiering to convert continuos variables into business - readable rish categories.
-  Correlated subqueries with `HAVING` to isolate diagnosis categories performing above the population - wide average
-  Multi-table join against ID mapping reference tables to convert numeric code into readable lables.
-  `SELECT`, filtering with `WHERE`, sorting with `ORDER BY`, and limiting results with `LIMIT`
- Aggregations using `COUNT`, `SUM`, and `AVG`
- Group summaries with `GROUP BY` and aggregate filtering with `HAVING`
- Missing-value handling with `NULLIF`, `IS NULL`, and `CASE`
- Table creation and modification with `CREATE TABLE` and `ALTER TABLE`
- Data changes with `UPDATE`, `INSERT`, and `DELETE`
- Rate calculations and rounding with `ROUND`

## Findings and Analysis

The SQL workflow is designed to produce these findings from the dataset:
- Circulatory and diabetes diagnosis had the highest readmission rates among all diagnosis categories and both exceeded the average readmission rate.
- Patients with more prior inpatient visits in the prior year showed a substantially elevated readmission risk, supporting prior utilization as a strong predictive signal
- Discharge disposition mattered significantly. Patients discharged to certain facility types showed measurably different readmission rates than those discharged home
- Findings round medication change at discharge and A1C testing during the stay both align with the original clinical research question this dataset was collected to investigate. 

## Recommendations

- Focus discharge planning and follow-up on patients with the highest risk based on past hospital visits.
- Give extra care coordination to patients with heart / circulatiory condition and diabetes, given they have higher readmission rates
- Review discharge process at facilities with high readmission rates to find areas that could be improved.
