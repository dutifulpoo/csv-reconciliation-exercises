# Audit a supplier price change

Compare the [older](older.csv) and [revised](revised.csv) supplier lists.
The [actual audit report](supplier-price-audit.csv) uses a 25% margin
floor and a 5-percentage-point drop threshold.

[Watch the supplier audit walkthrough (18-second GIF)](supplier-audit-walkthrough.gif).
The demo follows both lists into the offline app and shows the exported
report. Five of eight SKUs need review. SKU `001` accounts for $460 of the
$480 projected increase.

SKU `001` costs 14.70 per unit, up from 12.40, while its retail price
stays at 20.00. Gross margin falls from 38% to 26.5%, which passes the
floor but triggers the drop rule. At 200 forecast units, the cost
increase adds 460.00 to projected purchasing spend for this SKU.
Across SKUs with forecasts, the net projected increase is 480.00.

## When a supplier changes the case size

[Download the free case-pack workbook](https://raw.githubusercontent.com/dutifulpoo/csv-reconciliation-exercises/main/supplier-price-audit/case-pack-check.xlsx).
Open it in Excel, or open a blank Google Sheet and choose **File → Import →
Upload**. On the **Case comparison** tab, edit columns A through G to
compare the old and new quotes for one SKU at a time.

In the bowl example, the supplier keeps the case price at $72 and packs
10 bowls instead of 12. At a $15 shelf price, gross margin falls from
60% to 52%. Ordering 120 bowls now costs $144 more.

For 11 bowls, you used to buy one case for $72 and now need two cases
for $144. To try your own quantities, open
[Business tools](https://brayster302.gumroad.com/business-tools) and choose
**Compare whole-case orders**.

You can use the same calculator to compare two suppliers. Enter $60 for
a case of 12 from supplier A and $44 for a case of 8 from supplier B.
Assume each supplier requires full cases and charges no freight.

- For 14 items, A ships 24 for $120. B ships 16 for $88. Buying from B
  takes $32 less cash, even though its unit price is $5.50 to A's $5.
- For 17 items, both ship 24. A still charges $120, while B now needs
  three cases at $132. Buying from A takes $12 less cash.

In Excel or Sheets, enter units needed in A2, units per case in B2 and
case price in C2. Use `=ROUNDUP(A2/B2,0)*C2` for the order cost.

## Check your next reorder

Subtract the previous unit cost from the revised cost, then multiply by
the units you expect to buy. In a spreadsheet, with the previous cost
in A2, revised cost in B2 and quantity in C2, enter `=(B2-A2)*C2`.
The sample gives `(14.70-12.40)*200 = 460.00`. A negative result means
that the reorder costs less.

In your files, use the same currency and unit of measure. Import the
SKU column as text in Excel to retain leading zeros.

The [$59 Supplier Price & Margin Audit](https://brayster302.gumroad.com/l/supplier-price-audit?utm_source=supplier_sample&utm_medium=worked_example&utm_campaign=business_tools)
lets you set both thresholds and run the report offline.
