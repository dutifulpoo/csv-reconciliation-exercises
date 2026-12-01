# Why did a $40.25 order report become $52.75?

[Run the example in Datasette](https://latest.datasette.io/fixtures/-/query?sql=WITH%20orders%28customer_id%2Ccents%29%20AS%20%28VALUES%20%28%27001%27%2C1250%29%2C%28%27002%27%2C1875%29%2C%28%27004%27%2C900%29%29%2C%20customers%28customer_id%29%20AS%20%28VALUES%20%28%27001%27%29%2C%28%27001%27%29%2C%28%27002%27%29%29%20SELECT%20%27Orders%27%20AS%20stage%2Ccount%28*%29%20AS%20rows%2Csum%28cents%29%2F100.0%20AS%20dollars%20FROM%20orders%20UNION%20ALL%20SELECT%20%27After%20lookup%27%2Ccount%28*%29%2Csum%28cents%29%2F100.0%20FROM%20orders%20LEFT%20JOIN%20customers%20USING%28customer_id%29). The first row reports three orders
totaling $40.25. After a left join, four rows total $52.75. The orders
file itself hasn't changed.

Order A100 is $12.50. Its customer ID, `001`, appears twice in the
[customer lookup](customers.csv). Both records match A100, so the joined
report includes its $12.50 twice. Order A102 has no matching customer and
still appears once because this is a left join. See the [three orders](orders.csv).

## Find the extra match

If you load the customer CSV as a table named `customers`, this query
identifies the repeated key:

```sql
SELECT customer_id, COUNT(*) AS copies
FROM customers
GROUP BY customer_id
HAVING COUNT(*) > 1;
```

It returns `001` with two copies. Ask which customer record is correct
before merging. With one lookup row per customer, the three orders still
sum to $40.25. Check the row count and the sales total after every merge.

For recurring exports, the studio’s optional [$6 Join CSV Files app](https://brayster302.gumroad.com/l/csv-join?utm_source=datasette_show_and_tell&utm_medium=community_tutorial&utm_campaign=csv_reconciliation)
checks that lookup keys are unique and keeps unmatched orders in the
output. The exercise above is free.
