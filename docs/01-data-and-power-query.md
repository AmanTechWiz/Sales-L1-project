# Data and Power Query

## Dataset

- Source: Sample Superstore workbook, `Sample - Superstore.xls`.
- Loaded sheets: `Orders` and `People`. `Returns` is not selected by either table query.
- Rows: TODO: confirm; the table queries do not state a row count.
- Date range: 2021–2024 is stated in the Orders table comment and project README; exact date endpoints: TODO: confirm.

## Connection

- Excel workbook, loaded in Import mode using `Excel.Workbook` and `File.Contents`.
- Limitation: the source path is hard-coded as `C:\Users\amande\OneDrive - Capgemini\Desktop\Sales\Sample - Superstore.xls`, so refresh requires that path or an updated query.

## Cleaning steps

1. Promote the first row to headers in both queries.
2. Remove blank records: Orders filters null/empty `Row ID`; People filters null/empty `Region`.
3. Assign data types; Orders treats `Postal Code` as text, while People types `Regional Manager` and `Region` as text.

## Data-quality findings and decisions

| Finding | Evidence in the queries | Decision |
|---|---|---|
| Negative profit | `Profit` is typed as a number; no profit filter is applied. | Keep negative-profit rows. |
| Canadian provinces | `State/Province` is typed as text; no country-specific filtering or normalization is applied. | Preserve source values; TODO: confirm which Canadian provinces occur. |
| Postal codes | `Postal Code` is typed as text. | Keep as text. |
