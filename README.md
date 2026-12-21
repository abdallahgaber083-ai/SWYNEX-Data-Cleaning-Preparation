# SWYNEX Task 1 - Data Cleaning & Preparation: King County House Sales

Cleaning of a public dataset for the SWYNEX Technologies data training (Task 1: find and fix missing values, duplicates, incorrect data types and inconsistent values).

## The dataset

King County (Washington, USA) house sales: **21,613 sales between 2 May 2014 and 27 May 2015**, 21 columns (price, bedrooms, bathrooms, living area, lot size, grade, condition, location, and so on).

It is public on Kaggle: [House Sales in King County, USA](https://www.kaggle.com/datasets/harlfoxem/housesalesprediction) (`kc_house_data.csv`).

## Files

| File | What it is |
| --- | --- |
| `kc_house_clean.csv` | The cleaned data: 21,613 rows x 25 columns (the 21 original columns + 4 helper columns) |
| `SWYNEX_Data_Cleaning_King_County.xlsx` | The Excel workbook I worked in: `kc_house_data` (source), `Clean_Data` (cleaned), `Cleaning_Report` (per-column check), `Pivot_Tables`, `Overview`, `Insight`, `view` |

The workbook is included as the evidence of the Excel work. The pivot tables, overview, insight and view sheets were extra practice, not part of this task.

## What was cleaned

**Data types**
- **Date was text.** Every value arrived as `20141013T000000`. All 21,613 cells were converted to real Excel dates and given one format, `yyyy-mm-dd`. Range after conversion: 2014-05-02 to 2015-05-27.
- **ZIP code was a number.** It is now stored as text, so a ZIP stays a 5-digit label (e.g. `98178`) and not a quantity to add up.
- **Numbers:** no numbers were stored as text (0 cells with commas, `%`, brackets or currency symbols), so nothing needed converting. All 19 numeric columns were given one number format each (same decimals, thousands separator) so the columns read consistently.

**Missing values**
- Only one column has blanks: `sqft_above`, **2 blank cells out of 21,613**. They were left blank, because the source has no value for those two rows and guessing one would invent data. The column header is marked orange and the two cells yellow in `Clean_Data`.
- No missing-value markers (`N/A`, `null`, `nan`, `-`, `--`) were found: 0 cells.

**Duplicates**
- **0 exact duplicate rows.** Nothing was deleted as a duplicate.
- **176 property IDs appear more than once** (177 extra rows, one ID sells 3 times). These are **not** duplicate records: the same house was sold several times, and each row is a separate sale with its own date, price and condition. They were kept on purpose - deleting them would have removed real sales and left only the last one.
- 0 completely blank rows, 0 completely empty columns, and no total/summary row at the bottom of the data to remove.

**Inconsistent values**
- 0 cells needed trimming of extra spaces or line breaks, 0 needed Arabic-Indic digits converted, 0 needed case unification (e.g. `cairo` / `CAIRO`).
- 0 Excel error cells (`#N/A`, `#DIV/0!`).
- No column had a missing or duplicated header, so no header had to be renamed.

**Outliers**
- Outliers were flagged per column with the IQR rule (price, bedrooms, bathrooms, living area, lot size, grade, and the location columns) and **kept**. This task is cleaning only, and a 7.7M sale or a 33-bedroom property is a real record, not a typo.
- The negative values in `long` are correct: King County is west of the prime meridian.

**Helper columns added**
- `Year`, `Year_Month`, `Quarter` and `Month_No` were derived from the cleaned date (green headers) and feed the pivot tables.

## The report

`Cleaning_Report` inside the workbook records every step with the number of cells it touched, plus a check of every column: type, filled / blank count, converted, invalid, min, max, negatives and outliers. Every count above comes from that sheet.

## How to reproduce

1. Open `kc_house_data.csv` from the Kaggle link in Excel.
2. Convert the `date` column from text (`20141013T000000`) to a real date and format it `yyyy-mm-dd`.
3. Format `zipcode` as text so it stays a label rather than a quantity.
4. Apply one number format per numeric column (same decimals, thousands separator).
5. Replace any missing-value marker with a blank cell and drop exact duplicate rows - both were already clean here, 0 changes.
6. Flag blank cells and IQR outliers; do not delete them.
7. Add the four date helper columns.

In Python the cleaned file reads straight back:

```python
import pandas as pd
df = pd.read_csv("kc_house_clean.csv", dtype={"zipcode": str}, parse_dates=["date"])
# 21613 rows x 25 columns, 2 blanks in sqft_above, dates 2014-05-02 to 2015-05-27
```
