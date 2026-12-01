# Three checks before importing a revised supplier catalog

A changed quantity, a part number that disappears, and a duplicate vendor
record need different decisions. Work on copies of both exports and keep
the originals so purchasing staff can trace any adjustment.

1. **Confirm what one row represents.** A part number may be unique for one
   supplier and repeat across vendors, pack sizes, or warehouses. Choose a
   key that identifies one record in each file, import part numbers as
   text, and investigate blank or repeated keys. In the
   [free duplicate-SKU exercise](https://gist.github.com/dutifulpoo/abae57abc71468a38a97f063e2162bfa#duplicate-sku-practice-workbook),
   two rows for the same tote carry different quantities. Verify which
   value is authoritative before keeping either.
2. **Separate a listed zero from an absent row.** In the
   [two tiny stock files](../stock-status/), the revised export lists
   `001` with zero units and omits `002`. Before taking either item off
   sale, confirm whether the supplier sent a full catalog or only changes.
3. **Verify the changed values against the buying unit.** In the
   [free practice workbook and CSVs](https://gist.github.com/dutifulpoo/6559d7173eee1b59d86dad8438bbf47f),
   notebook `001` changes from 12 units to 9 even after the rows and
   columns move. Match by SKU, check the quantity heading and units, then
   record the old and new values before approving the import.

Both practice workbooks and the CSVs are free. For repeat runs, CTP Studios
Scripts also publishes an optional [$7 offline CSV comparison tool](https://brayster302.gumroad.com/l/csv-compare?utm_source=supply_chain_connect&utm_medium=editorial&utm_campaign=csv_reconciliation).
