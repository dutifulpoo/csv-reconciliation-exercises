# Does each payout reach the bank?

A processor reports a $100 payout. The bank shows deposits of $60.50 and
$39.50. The amounts add up, but do both deposits belong to that payout?

[Try one payout in your browser](https://brayster302.gumroad.com/payout-check).
The example starts with the second deposit 25 cents short. Change it to
$39.50 and run the check again, or use amounts from a payout you know.
You can try up to five entries per side without sharing any files.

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

## Find two differences that cancel in Fava

Open the [two-payout Beancount ledger](payouts.bean) in Fava. The
processor issued $100 across two payouts. The bank received $100, and
the balance assertion on `Assets:In-Transit` passes. To find out whether
each payout arrived in full, run this in Fava's **Query** report.

```sql
SELECT joinstr(links) AS payout, sum(position) AS remaining
WHERE account = 'Assets:In-Transit'
GROUP BY payout
ORDER BY payout
```

Payout A shows `-0.40 USD` because the bank received $49.00 against a
$48.60 payout. Payout B shows `0.40 USD` because the bank received
$51.00 against a $51.40 payout. In this ledger, a positive balance is
money still expected. The query relies on each transfer and deposit
having exactly one link identifying its payout.

## Run the check at month-end

If your exports share a payout reference, the
[$69 Payout Reconciliation app from CTP Studios Scripts](https://brayster302.gumroad.com/l/payout-reconcile?utm_campaign=business_tools&utm_medium=worked_example&utm_source=payout_sample)
lets you choose your columns in desktop Chrome or Edge and save a CSV
with the exceptions first. Your files stay on your computer.

Both exports need signed USD amounts and a unique ID per entry. If your
bank file only gives dates and amounts, add verified payout references
from your processor’s records first.
