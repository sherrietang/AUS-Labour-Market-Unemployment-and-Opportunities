## SQL Data Cleaning & Preparation

This folder contains the four cleaned datasets and SQL scripts developed using MySQL Workbench to prepare for exploratory analysis and Tableau visualisation.
The preparation process focused on standardising data formats, converting data types, aligning reporting periods and transforming source measures into consistent units for analysis.

### Folder Contents

| `cleaned_datasets` | Processed CSV datasets exported from MySQL for subsequent analysis and visualisation. |
| `MySQL_Workbench` file | SQL queries documenting the data cleaning, transformation, aggregation and preparation process. |

### Data Sources & Preparation

The source datasets included quarterly job vacancy data, monthly Internet Vacancy data and unemployment data.

Key preparation steps included:

#### 1. Data type conversion and standardisation
- Converted text-based numerical fields into numeric data types using `CAST()`.
- Standardised key field names, including reporting periods and analytical measures, in the prepared tables.
- Retained relevant state, industry, occupation and skill-level identifiers to support subsequent analysis.

#### 2. Reporting period alignment
- Converted source date strings from `DD/MM/YYYY` format into MySQL `DATE` values using `STR_TO_DATE()`.
- Mapped monthly observations to calendar quarters, using the first day of each quarter as the reporting date (e.g. October 1 for Q4).
- Applied a consistent quarterly reporting convention to facilitate trend analysis.

#### 3. Measures and aggregation
- Converted ABS job vacancy figures from thousands into actual vacancy counts by multiplying the reported values by 1,000.
- Aggregated monthly Internet Vacancy Index records into quarterly observations, grouped by skill level, occupation, occupation code, state and reporting period.
- Prepared unemployment data at the state-industry-quarter level, retaining the relevant geographical and industry dimensions.

#### 4. Dataset structure
The cleaned datasets were maintained separately according to their respective analytical dimensions and levels of detail. The preparation queries did not combine vacancy and unemployment datasets into a single table.

This approach preserves the underlying data granularity and allows the datasets to be analysed independently or compared through common dimensions in Tableau.

### Validation & Considerations

- Checked the execution results and row counts of the prepared tables.
- The quarterly unemployment preparation query retained 13,395 rows, matching the source row count.
- The vacancy preparation query returned 1,224 rows.

Aggregation methods and reporting units were considered during preparation to maintain consistency across the datasets.

## Tools

- MySQL Community Server
- MySQL Workbench
- SQL
