# Does each payout reach the bank?

A processor reports a $100 payout. The bank shows deposits of $60.50 and
$39.50. The amounts add up, but do both deposits belong to that payout?

[Download the free two-page exercise and answer key (PDF)](https://raw.githubusercontent.com/dutifulpoo/csv-reconciliation-exercises/main/payout-reconcile/payout-reconciliation-exercise.pdf)

You can print the first page for a bookkeeping lesson. It contains both
sets of fictional records. The second page shows the six payouts, the
differences and the entries to look at next.

## Work through the CSVs

1. Open the [processor ledger](ledger.csv) and [bank movements](bank.csv).
   In this example, `payout_id` identifies the payout in both files.
   Each transaction and bank movement also has its own ID.
2. For `po_101`, subtract the $20 refund and $4.35 fee from the $124.35
   sale. Both deposits carry that payout ID, so the full $100 matches.
3. Check the other five payout IDs, then compare your results with the
   [full report](payout-reconciliation.csv). One payout is $0.25 short,
   one is $0.40 over, and two appear in only one file. The line numbers
   show where to start investigating each difference.

## Run the check at month-end

If your exports share a payout reference, the
[$69 Payout Reconciliation app from CTP Studios Scripts](https://brayster302.gumroad.com/l/payout-reconcile?utm_campaign=business_tools&utm_medium=worked_example&utm_source=payout_sample)
lets you choose your columns in desktop Chrome or Edge and save a CSV
with the exceptions first. Your files stay on your computer.

Both exports need signed USD amounts and a unique ID per entry. If your
bank file only gives dates and amounts, add verified payout references
from your processor’s records first.
