# Compare order and shipment exports in Excel

Use this example to answer two questions from separate order and dispatch exports: which orders shipped a different quantity, and which IDs appear in only one export?

## One order, several parcels

Get the **free split shipment checker**. [Download the sample collection (ZIP)](https://github.com/Kyle-bb/Kyle-bb/archive/refs/heads/main.zip), extract it and open `samples/order-shipment-reconciliation/check-parcels.html` in your browser. For just the checker, open [the HTML file](check-parcels.html) and select **Download raw file**. The page works offline. It does not upload your rows.

1. Copy three columns without headings in this order — order ID, unique parcel reference, units. Use one row per parcel. The checker accepts up to 5,000 rows.
2. Choose **Check rows**. Two different parcel references with four and three units give seven shipped units. If the same reference appears twice, both rows and every other row for the affected order stay out of the totals. Correct the export before comparing.
3. Copy the ready totals into a sheet with the first column formatted as **Text**. Keep the IDs and quantities together. Compare the totals using the formula below or the [optional Excel workbook](#optional-workbook-for-repeated-checks).

If a parcel contains several line items, first verify its total quantity. For returns, separate the return rows before using this check.

## Start with two small exports

The fictional examples below use order-level totals. Load order IDs as text before importing so `00067` stays distinct from `67`. Use the same time window or include older open orders when reconciling a backlog.

| Order ID | Units ordered |
| --- | ---: |
| A-410 | 10 |
| A-411 | 6 |
| A-412 | 5 |
| A-413 | 0 |

| Order ID | Units shipped |
| --- | ---: |
| A-410 | 4 |
| A-410 | 3 |
| A-411 | 8 |
| A-413 | 0 |
| A-419 | 2 |

## Check the rows before comparing

Two confirmed parcels for A-410 total seven dispatched units. If the two rows refer to a single parcel recorded twice, correct the source before totaling. Keep a missing quantity flagged until you know the count. Zero is a valid quantity. For line-level accuracy, use a shared order-and-line key and compare each line.

After reviewing the source rows, put the orders in columns A:B and the confirmed shipment rows in D:E, starting in row 2. Use real numbers in the quantity columns. In C2, enter the formula below and fill down through C5. Adjust the shipment range for your data.

```excel
=IF(SUMPRODUCT(--($D$2:$D$6=A2))=0,"No shipment record",SUMPRODUCT(--($D$2:$D$6=A2),$E$2:$E$6)-B2)
```

This calculation includes both confirmed shipment rows for A-410. A negative variance is a shortage and a positive variance is an overage. A missing match stays separate from a shipment row whose confirmed count is zero. For the reverse check, put `=IF(SUMPRODUCT(--($A$2:$A$5=D2))=0,"No matching order","")` in F2 and fill down through F6.

| Order ID | Expected result |
| --- | --- |
| A-410 | −3, short by three units |
| A-411 | +2, over by two units |
| A-412 | No shipment record |
| A-413 | 0, both counts agree |
| A-419 | No matching order |

## Optional workbook for repeated checks

Practical Spreadsheet Tools sells a ready-to-use [Order vs Shipment Reconciliation Excel kit](https://payhip.com/b/aEYNL) for **A$12**. It includes a blank workbook and a worked example. Use one totals row per order on each input tab, with up to 250 rows per export. The workbook flags duplicate or invalid rows for review before relying on the comparison.
