# Keep SKU 001 intact in a supplier workbook

[Download the original inventory CSV](inventory.csv) and
[the cleaned sample workbook (.xlsx)](https://raw.githubusercontent.com/dutifulpoo/csv-reconciliation-exercises/main/excel-skus/cleaned-inventory.xlsx).
These are synthetic files. The workbook comes from running the released
Clean CSV for Excel app on the sample.

Open the workbook and check cell A2. It shows SKU `001`, with its
leading zeros. Cell C3 shows `=1+2` as literal text. The blank row has
been removed, and the extra spaces in the headers and values are gone.

All populated cells are stored as text. If you need to calculate totals
or group by date, convert only those columns after checking their types.
Keep SKUs and barcodes as text.

The [$7 Clean CSV for Excel app](https://brayster302.gumroad.com/l/csv-excel-clean?utm_source=excel_sample_guide&utm_medium=worked_example&utm_campaign=keep_excel_skus)
opens from a ZIP in desktop Chrome or Edge and saves a new workbook on
your computer.
