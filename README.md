# Healthcare Data Analysis with SQL and Tableau

A healthcare analytics portfolio project built with synthetic patient data. It combines SQL Server queries with prepared CSV and Excel extracts for analyzing encounter volume, patient demographics, emergency-department throughput, cost of care, procedures, blood-pressure management, and flu-shot coverage.

> All records in this repository are synthetic and intended only for education and portfolio demonstration. They do not represent real patients, providers, or health systems and must not be used for clinical decisions.

## Project scope

The SQL analysis addresses five operational areas:

- **Patient and encounter volume:** encounter counts, unique patients, care settings, age, race, ethnicity, and geography.
- **Emergency care:** emergency encounter volume, treated conditions, and throughput in minutes.
- **Cost and coverage:** claim cost, payer coverage, encounter-class cost, and payer coverage percentages.
- **Procedures:** procedure mix, care setting, organization, year-over-year activity, and demographic comparisons.
- **Population health:** uncontrolled hypertension, associated medications and providers, and flu immunization coverage.

The repository also contains denormalized extracts suitable for building flu-shot, encounter, and emergency-room dashboards in Tableau or another BI tool.

## Data inventory

| File | Rows | Purpose |
| --- | ---: | --- |
| `Healthcare Demo Data.csv` | 21,669 | Encounter, patient, payer, and organization dashboard extract |
| `Hospital ER.csv` | 9,216 | Emergency-room waiting time, referrals, demographics, and satisfaction |
| `Flu Demo Data.csv` | 4,927 | Patient-level flu-shot dashboard extract |
| `Flu shot 2019.xlsx` | 903 | Prepared flu-shot workbook data |
| `synthea_sample_data_csv_apr2020/encounters.csv` | 53,346 | Normalized Synthea encounter records |
| `synthea_sample_data_csv_apr2020/medications.csv` | 42,989 | Medication records |
| `synthea_sample_data_csv_apr2020/immunizations.csv` | 15,478 | Immunization records |
| `synthea_sample_data_csv_apr2020/conditions.csv` | 8,376 | Diagnosed-condition records |

The Synthea directory also includes allergies, care plans, devices, and imaging studies.

## Verified dataset snapshot

- 53,346 encounter rows covering 1,171 distinct synthetic patients.
- Six documented encounter classes.
- Ambulatory and wellness encounters are the two largest classes in the bundled encounter file.
- The emergency-room extract contains 9,216 visits with an average recorded waiting time of approximately 35.3 minutes.
- Satisfaction is missing for 6,699 emergency-room rows, so satisfaction analysis should always report the available-response denominator.

## Repository structure

```text
.
├── synthea_sample_data_csv_apr2020/
│   ├── allergies.csv
│   ├── careplans.csv
│   ├── conditions.csv
│   ├── devices.csv
│   ├── encounters.csv
│   ├── imaging_studies.csv
│   ├── immunizations.csv
│   └── medications.csv
├── Flu Demo Data.csv
├── Flu shot 2019.xlsx
├── Healthcare Demo Data.csv
├── Healthcare_Data_Analysis.sql
├── Hospital ER.csv
└── README.md
```

## Running the SQL analysis

`Healthcare_Data_Analysis.sql` uses Microsoft SQL Server T-SQL and expects a database named `Healthcare` with tables in the `dbo` schema.

1. Install or connect to Microsoft SQL Server and create the `Healthcare` database.
2. Import a complete Synthea CSV export into tables whose names match the SQL file.
3. Open `Healthcare_Data_Analysis.sql` in SQL Server Management Studio or Azure Data Studio.
4. Run the queries by analysis section and inspect the returned result sets.

### Important prerequisite

The full SQL file references `patients`, `payers`, `procedures`, `organizations`, `observations`, and `providers`. Those normalized source tables are **not bundled in this repository**, so the complete query collection cannot be reproduced from the included Synthea folder alone. Supply the missing tables from the same Synthea export before running those sections. Queries based only on bundled tables—such as several encounter, condition, medication, and immunization queries—can be used once those CSVs are imported.

## Using the dashboard extracts

Connect Tableau, Power BI, or another BI tool directly to any of the prepared CSV files. Validate data types after import, particularly dates, ZIP codes, identifiers, binary indicator fields, and nullable satisfaction scores.

## Limitations

- This is synthetic data and has no clinical validity.
- Some SQL age calculations use `GETDATE()`, so results can change depending on execution date.
- Several analyses require normalized Synthea tables that are not included here.
- Dashboard workbook files are not stored in the repository; the prepared source extracts are included.
- Counts from denormalized dashboard extracts should not automatically be expected to match the normalized Synthea tables.

## Technologies

Microsoft SQL Server, T-SQL, Tableau-compatible CSV/Excel extracts, and Synthea synthetic healthcare data.
