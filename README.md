# Hospital Readmissions SQL Analysis

![Hospital](https://images.unsplash.com/photo-1587351021759-3e566b6af7cc?auto=format&fit=crop&w=1200&q=80)

## Business Problem

Hospitals may face financial penalties when patients are readmitted within 30 days of discharge. This project examines ten years of data from 130 US hospitals to identify patient, diagnosis, and care patterns associated with higher readmission risk. The goal is to help care teams identify patients who may need additional support, focus follow-up resources, and reduce avoidable readmissions.

## Dataset

**Diabetes 130-US Hospitals for Years 1999–2008**

The dataset contains hospital encounters for patients with diabetes, collected from 130 US hospitals over ten years.

**Citation:** Clore, J., Cios, K., DeShazo, J., & Strack, B. (2014). *Diabetes 130-US Hospitals for Years 1999-2008* [Dataset]. UCI Machine Learning Repository. [https://doi.org/10.24432/C5230J](https://doi.org/10.24432/C5230J).

## Tools

- MySQL Workbench

## Data Cleaning and Preparation

The SQL workflow performs these preparation steps:

- Inspects the source tables and counts their rows.
- Replaces `?` markers with SQL `NULL` in selected fields: race, weight, payer code, medical specialty, and diagnosis fields.
- Changes `diag_1` to `VARCHAR(20)` and attempts to replace remaining `?` values with `NULL`.
- Calculates missing-value percentages for selected columns.
- Drops `weight` because it has a high proportion of missing values.
- Checks repeated patient records and creates `diabetic_data_dedup` using the minimum encounter ID for each patient.
- Deletes selected discharge disposition IDs associated with hospice, expiration, or invalid/unknown categories.
- Creates and populates admission source and discharge disposition lookup tables.
- Adds `age_midpoint` based on the age bracket.

## Key SQL Techniques

- `SELECT`, filtering with `WHERE`, sorting with `ORDER BY`, and limiting results with `LIMIT`
- Aggregations using `COUNT`, `SUM`, and `AVG`
- Group summaries with `GROUP BY` and aggregate filtering with `HAVING`
- Missing-value handling with `NULLIF`, `IS NULL`, and `CASE`
- Table creation and modification with `CREATE TABLE` and `ALTER TABLE`
- Data changes with `UPDATE`, `INSERT`, and `DELETE`
- Joins between encounter and mapping tables
- Common table expressions (CTEs)
- Window functions: `RANK()` and `NTILE()`
- Diagnosis categorization with `LIKE`, `LEFT`, and `CAST`
- Rate calculations and rounding with `ROUND`

## Findings and Analysis

The SQL workflow is designed to produce these findings from the dataset:

- Encounter counts and shares by readmission status.
- Under-30-day readmission counts and rates by age bracket.
- Readmission rates by admission type.
- Primary diagnosis categories whose readmission rate is above the categorized-record average.
- Discharge disposition groups with more than 100 encounters, ranked by readmission rate.
- Readmission rates by A1C result.
- Medication burden rankings within age groups and inpatient utilization quartiles.

## Recommendations

Use the query outputs to guide follow-up planning:

- Review patient groups with higher observed 30-day readmission rates and consider timely post-discharge contact.
- Coordinate follow-up with clinicians for diagnosis categories that exceed the overall categorized-record rate.
- Examine discharge transitions associated with higher rates and assess whether handoffs, medication instructions, and follow-up appointments can be strengthened.
- Use age, medication burden, inpatient utilization, and A1C results as prompts for clinical review, not as standalone decisions about individual patients.
- Validate any proposed intervention with clinical teams and monitor readmission outcomes after implementation.

## Running the SQL

Run the data preparation sections before the analysis sections, preferably against a development copy. The script updates data, changes table structure, drops a column, creates tables, and deletes selected records. It requires permission to perform these operations.

The workflow expects source tables in the `_readmissionshospital` schema: `diabetic_data_raw` and `ids_mapping_raw`.

## Notes

- `diabetic_data_dedup` keeps the minimum `encounter_id` per patient, so it retains one encounter per patient rather than all encounters.
- Some map descriptions are inserted as the literal text `'NULL'`, not SQL `NULL`.
- One business-question query groups by the literal `'change'`; it does not analyze medication changes by itself.
- Age midpoint matching depends on the stored age bracket strings matching the values in the `CASE` expression.

## Repository Contents

- `readmissions_analysis.sql` — data preparation and analysis queries
- `README.md` — project overview and run guidance
