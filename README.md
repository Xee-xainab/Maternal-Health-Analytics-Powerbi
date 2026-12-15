# Maternal Health Analytics Dashboard (Power BI)

> Where do complications and deaths concentrate, and where should care improve?

An end-to-end Power BI project analysing 200 maternal health patient records. It covers data cleaning in Power Query, a data model with DAX measures, and a five-page interactive dashboard with insights and recommendations.

## Business Problem

Maternal complications raise the risk of death and strain referral capacity. Health leaders need to know which regions, age groups, delivery types and antenatal care (ANC) patterns are linked to more complications, so limited supervision, staff and supplies go where they matter most.

## Objectives

- Measure patient volume, outcomes and complication rates
- Identify the most common and most dangerous complications
- Compare complication rates by region, age group, delivery type and ANC attendance
- Turn findings into practical recommendations

## Dataset

200 patient records (admissions January to October 2025), 9 columns, no missing values.

| Column | Description |
|---|---|
| Patient_ID | Unique patient identifier |
| Age | Age in years (15 to 45) |
| Region | South, North, West or East |
| ANC_Visits | Antenatal care visits (0 to 8) |
| Delivery_Type | C-Section or Normal |
| Complication | No Complication, Pre-eclampsia, Infection, Hemorrhage, Obstructed Labour |
| Outcome | Recovered, Referred or Deceased |
| Admission_Date / Discharge_Date | Admission and discharge dates |

## Data Cleaning and Preparation (Power Query)

1. Imported the Excel file and kept a single query
2. Profiled the data: 200 rows, 0 nulls, 0 duplicate Patient_IDs
3. Converted date columns from text to Date; set Age and ANC_Visits to whole numbers
4. Trimmed text and replaced `None` with `No Complication` (kept as text, not blank)
5. Validated the data: no discharge before admission, ages 15 to 45 plausible, 0 ANC visits valid
6. Created new columns: `LOS_Days`, `Age_Group`, `ANC_Category`, `Has_Complication`
7. Built a Calendar table from the first to the last admission date

## Data Model

- `Calendar[Date]` to `Maternal[Admission_Date]` (one-to-many, single direction)
- Calendar marked as the date table
- All measures stored in a separate `_Measures` table

## Key DAX Measures

```DAX
Total Patients = DISTINCTCOUNT(Maternal[Patient_ID])

Patients with Complication =
CALCULATE([Total Patients], Maternal[Complication] <> "No Complication")

Complication Rate = DIVIDE([Patients with Complication], [Total Patients])

Maternal Deaths = CALCULATE([Total Patients], Maternal[Outcome] = "Deceased")

Case Fatality Rate = DIVIDE([Maternal Deaths], [Total Patients])

Fatality Rate (Complicated) =
CALCULATE([Case Fatality Rate], Maternal[Complication] <> "No Complication")

C-Section Rate =
DIVIDE(CALCULATE([Total Patients], Maternal[Delivery_Type] = "C-Section"), [Total Patients])

Inadequate ANC % =
DIVIDE(CALCULATE([Total Patients], Maternal[ANC_Visits] < 4), [Total Patients])

Avg LOS = AVERAGE(Maternal[LOS_Days])
```

## Dashboard Pages

| Page | What it shows |
|---|---|
| Home | Navigation page with links to every section |
| Executive Overview | KPIs, complication rate by region, outcomes, monthly admissions |
| Complications and Risk | Complication types, age groups, outcome share by complication, region counts |
| Care Quality and Delivery | ANC visits, delivery type, length of stay |
| Insights and Recommendations | Key findings and next actions |

## Key Insights

- **South has the highest complication rate (46.3%)** against 29.8% in East, and the most complicated cases (25 of 76).
- **Pre-eclampsia is the most common and deadliest complication:** 3 of 24 patients died (12.5%), against 4.5% for all other patients.
- **C-section births show more complications** (44.2% vs 29.9%). This may reflect high-risk cases being sent for C-section; it does not prove cause.
- **Fewer than 4 ANC visits** relates to slightly more complications (41.2% vs 35.7%), but the gap is small.
- **Age alone does not flag the riskiest patients:** the 18-34 group has the highest rate (41.8%) against 33.3% for under 18 and 35+.
- Overall: 38.0% had a complication, 5.5% died, 9.0% were referred and 85.5% recovered.

## Recommendations

1. Focus supervision, staffing and supplies on the South
2. Strengthen pre-eclampsia care with blood pressure checks at every ANC visit and clear emergency and referral steps
3. Audit C-section cases to confirm each had a clear clinical reason
4. Encourage 4 or more ANC visits through reminders and community outreach
5. Improve complication recording: 5 of the 11 deaths had no complication recorded

## Limitations

- Only 200 records, so patterns are directional rather than conclusive
- No live-birth counts, so the measure is a case fatality rate, not a maternal mortality ratio
- No clinical risk factors or facility information

## Tools

Microsoft Excel, Power Query, Power BI Desktop, DAX

## Repository Contents

- `dashboard/` Power BI file and dashboard PDF
- `report/` full written project report
- `data/` source dataset
- `images/` dashboard screenshots

## Author

**Zainab Danjuma**
[LinkedIn](https://www.linkedin.com/in/danjuma-zainab) | [GitHub](https://github.com/Xee-xainab)
