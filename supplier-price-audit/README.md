# Audit a supplier price change

Compare the [older](older.csv) and [revised](revised.csv) supplier lists.
The [actual audit report](supplier-price-audit.csv) uses a 25% margin
floor and a 5-percentage-point drop threshold.

SKU `001` costs 14.70 per unit, up from 12.40, while its retail price
stays at 20.00. Gross margin falls from 38% to 26.5%, which passes the
floor but triggers the drop rule. At 200 forecast units, the cost
increase adds 460.00 to projected purchasing spend for this SKU.
Across SKUs with forecasts, the net projected increase is 480.00.

In your files, use the same currency and unit of measure. Import the
SKU column as text in Excel to retain leading zeros.

The [$59 Supplier Price & Margin Audit](https://brayster302.gumroad.com/l/supplier-price-audit?utm_source=supplier_sample&utm_medium=worked_example&utm_campaign=business_tools)
lets you set both thresholds and run the report offline.
