# Why does a 14-unit stock count show 17?

A shop has three aprons on the sales floor and eleven in the warehouse.
Its export includes the shop row twice. Adding the quantities gives 17.
Keeping just the first row for each SKU gives 3. The actual count is 14.

## Try the stock count

1. [Download the three-row CSV](https://raw.githubusercontent.com/dutifulpoo/csv-reconciliation-exercises/main/stock-by-location/count.csv).
   If it opens as text, save the file as `count.csv`.
2. Open the [free CSV checker](https://brayster302.gumroad.com/csv-import-check?utm_source=github&utm_medium=exercise&utm_campaign=stock_by_location).
   Choose the file, select `sku` as the ID column, and click **Check CSV**.
   The checker flags two repeats. The warehouse row has the same SKU as
   the shop row and holds eleven real units.
3. Select `stock_key` and run the check again. This column combines the
   SKU and location. Now the checker flags one repeat, the second shop
   row. Keep one shop row and the warehouse row to get 3 + 11 = **14**.

This fictional export is a stock snapshot with one count per item and
location. In a sales ledger, two identical quantities might be separate
sales. Check how your source defines a row before removing one.

CTP Studios Scripts makes the checker. Files stay in your browser. The
check is free, and you can remove the repeated row in your spreadsheet.
The checker also links to our optional $4 remover when all repeated IDs
have identical records.
