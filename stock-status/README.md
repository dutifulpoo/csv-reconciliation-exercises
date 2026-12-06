# Did the supplier report zero stock or drop the SKU?

In the [older file](older.csv), SKU `001` had four units and `002` had six.
The [revised file](revised.csv) lists `001` with zero units, introduces
`003` with two, and omits `002` entirely.

The query below reads the public sample files into DuckDB. It expects
one nonblank SKU per file and integer quantities. Keeping the key as text
preserves `001`. Match both lists before checking quantities so an absent
row cannot silently turn into a reported zero.

```sql
WITH older AS (
  SELECT * FROM read_csv(
    'https://raw.githubusercontent.com/dutifulpoo/csv-reconciliation-exercises/main/stock-status/older.csv',
    types = {'sku': 'VARCHAR', 'qty': 'INTEGER'}
  )
), revised AS (
  SELECT * FROM read_csv(
    'https://raw.githubusercontent.com/dutifulpoo/csv-reconciliation-exercises/main/stock-status/revised.csv',
    types = {'sku': 'VARCHAR', 'qty': 'INTEGER'}
  )
)
SELECT coalesce(older.sku, revised.sku) AS sku,
       older.qty AS older_qty,
       revised.qty AS revised_qty,
       CASE
         WHEN revised.sku IS NULL THEN 'Absent from file'
         WHEN older.sku IS NULL THEN 'New in file'
         WHEN revised.qty = 0 THEN 'Listed with zero'
         ELSE 'Listed'
       END AS status
FROM older FULL OUTER JOIN revised USING (sku)
ORDER BY sku;
```

An omitted SKU tells you only what appeared in this export. Check with the
supplier before changing availability. In an incremental feed, a supplier
can omit every unchanged item.

## Compare two inventory backups

Choose an ID that stays the same across both backups and is unique in
each. If you stock the same product in multiple sizes or conditions,
use a variant or lot ID so those lines stay separate. Keep the IDs as
text when exporting through a spreadsheet.

The studio’s optional
[$7 Compare CSV Exports app](https://brayster302.gumroad.com/l/csv-compare?utm_source=duckdb_show_and_tell&utm_medium=community_tutorial&utm_campaign=csv_reconciliation)
runs offline. Open `Open.html` in desktop Chrome or Edge, choose the
older and revised files above, and select `sku`. **Compare CSVs** shows
`003` added, `002` removed from the file, and `001` still present with
its quantity changed from four to zero. The app can save a JSON report.
