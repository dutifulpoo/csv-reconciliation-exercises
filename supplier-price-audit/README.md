# Audit a supplier price change

Compare the [older](older.csv) and [revised](revised.csv) supplier lists.
The [actual audit report](supplier-price-audit.csv) uses a 25% margin
floor and a 5-percentage-point drop threshold.

SKU `001` costs 14.70 per unit, up from 12.40, while its retail price
stays at 20.00. Gross margin falls from 38% to 26.5%, which passes the
floor but triggers the drop rule. At 200 forecast units, the cost
increase adds 460.00 to projected purchasing spend for this SKU.
Across SKUs with forecasts, the net projected increase is 480.00.

## Check your next reorder

Subtract the previous unit cost from the revised cost, then multiply by
the units you expect to buy. In a spreadsheet, with the previous cost
in A2, revised cost in B2 and quantity in C2, enter `=(B2-A2)*C2`.
The sample gives `(14.70-12.40)*200 = 460.00`. A negative result means
that the reorder costs less.

[Try the free reorder calculator](https://brayster302.gumroad.com/business-tools?utm_source=supplier_sample&utm_medium=worked_example&utm_campaign=reorder_calculator)
with your own two prices and quantity. The calculation runs in the browser.

In your files, use the same currency and unit of measure. Import the
SKU column as text in Excel to retain leading zeros.

The [$59 Supplier Price & Margin Audit](https://brayster302.gumroad.com/l/supplier-price-audit?utm_source=supplier_sample&utm_medium=worked_example&utm_campaign=business_tools)
lets you set both thresholds and run the report offline.
