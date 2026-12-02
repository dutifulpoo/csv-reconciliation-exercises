# Reconcile payout activity against bank movements

Use the [processor ledger](ledger.csv) and [bank movements](bank.csv)
to try a reconciliation. Both sample files have a payout reference
column. The [actual report](payout-reconciliation.csv) puts
references that need attention before the matched ones.

The sample has six payout references. Two match and four need review.
Reference `po_102` is 0.25 short, and `po_103` is 0.40 over. One
reference appears only in the ledger and one only in the bank file.
The report gives source line numbers for further investigation.

Use signed USD amounts and an exact common reference on both sides.
If a bank export only has dates and amounts, add payout references
before running the tool.

The [$69 Payout Reconciliation app](https://brayster302.gumroad.com/l/payout-reconcile?utm_source=payout_sample&utm_medium=worked_example&utm_campaign=business_tools)
lets you map the columns, run this check offline and save the CSV.
