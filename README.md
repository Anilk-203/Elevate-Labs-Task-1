# Elevate Labs Internship – Task 1

## Data Cleaning and Preprocessing

### Project Overview
This project focuses on cleaning and preprocessing a raw sales dataset using Python and Pandas in Google Colab.

### Tools Used
- Python
- Pandas
- NumPy
- Google Colab
- Microsoft Excel

### Dataset Information
- Original records: 36
- Final records: 34
- Final columns: 6

### Data Cleaning Steps
1. Identified and removed duplicate records.
2. Repaired 5 misaligned records and recovered their data.
3. Standardized salesperson names.
4. Standardized region names.
5. Converted sales amounts into numeric format.
6. Handled missing salesperson values using `Unknown`.
7. Filled missing sales amounts using median imputation.
8. Standardized date formats.
9. Validated the final dataset.

### Missing Value Treatment
- Missing salesperson names were replaced with `Unknown`.
- Missing sales amounts were filled using the median value of 840.

Note: Imputed values are estimates and do not represent the original sales amounts.

### Final Data Quality Results

| Metric | Result |
|---|---:|
| Total rows | 34 |
| Total columns | 6 |
| Duplicate rows | 0 |
| Missing values | 0 |
| Invalid dates | 0 |
| Median sales amount | 840 |

### Project Files
- `Cleaned_Sales_Data.xlsx` – Cleaned Excel dataset
- `Cleaned_Sales_Data.csv` – Cleaned CSV dataset
- `Sales_Data_Cleaning.ipynb` – Python notebook containing cleaning code

### Conclusion
The raw sales dataset was cleaned, standardized, validated, and exported into Excel and CSV formats using Python and Pandas.

### Internship Details
**Organization:** Elevate Labs  
**Task:** Task 1 – Data Cleaning and Preprocessing  
**Internship Role:** Data Analyst Intern
