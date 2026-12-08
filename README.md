# Data Cleaning in Pandas

A Jupyter notebook that cleans a messy customer call list with pandas and produces a list of customers who can be called.

## Files

- `customer_call_list_data_cleaning_in_pandas.ipynb` - the notebook, with short notes explaining the less obvious code
- `Customer Call List.xlsx` - the raw dataset (21 rows, includes a duplicate row and inconsistent formatting)

## What the notebook does

1. Loads the Excel file (phone numbers are read as text so none are lost)
2. Removes duplicate rows and the unused `Not_Useful_Column`
3. Cleans stray characters from `Last_Name`
4. Standardises phone numbers to `XXX-XXX-XXXX` using a regex
5. Splits `Address` into `Street_Address`, `State` and `Zip_Code`
6. Standardises the `Paying Customer` and `Do_Not_Contact` columns to `Y` / `N`
7. Removes customers marked Do Not Contact and rows without a valid phone number
8. Flags customers who share the same phone number

## Pandas concepts used

`read_excel`, `drop_duplicates`, `drop`, `str.strip`, `str.replace` (with regex), `str.split`, `map`, `fillna`, boolean filtering, `reset_index`, `duplicated`, `sort_values`

## Running it

```bash
pip install pandas openpyxl jupyter
jupyter notebook
```

Open the notebook and run all cells. Keep the Excel file in the same folder, or change `PATH` in the second cell.

## Result

The raw 21 rows are reduced to 13 customers with valid phone numbers who are not marked Do Not Contact.
