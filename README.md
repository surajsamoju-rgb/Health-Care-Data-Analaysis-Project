# Healthcare Data Analysis Dashboard

An interactive Power BI report that analyzes patient admissions, billing and doctor performance.

## Objective
To give a clear view of patient demographics, medical conditions, hospital revenue and doctor activity.

## Report Pages

| Page | What it shows |
|---|---|
| **Executive Overview** | Total patients, billing, age and length of stay; admission trend; top 5 hospitals by revenue; patients by gender and medical condition |
| **Patient Analysis** | Patients by medical condition, age group and blood group; conditions across blood groups; billing by condition |
| **Doctors Analysis** | Top doctors by revenue and cases solved; doctors by specialization and test results; experienced doctors (20+ years) |
| **Drill through** (hidden) | A selected doctor's profile, patient details and yearly billing by medical condition |
| **ToolTip** (hidden) | Hover details, including patients by insurance provider |

## Features
- Slicers for gender, insurance provider, medical condition, admission type and test results
- Drill-through to doctor details
- Custom tooltip page
- Page navigation and back buttons
- DAX measures and an age group column
- Date table for time-based analysis

## Data Model
- **Healthcare data:** patient, admission and billing details
- **Doctors Data:** specialization, experience, hospital and cases solved
- **Date table:** dates used for trends

## Tools Used
- Power BI Desktop
- DAX

## How to Use
1. Download `Healthcare_data_analysis_updated.pbix`.
2. Open it in Power BI Desktop.
3. Use the slicers to filter, and right-click a doctor to drill through.

## Screenshots
![Executive Overview](executive-overview.png)
![Patient Analysis](patient-analysis.png)
![Doctors Analysis](doctors-analysis.png)
