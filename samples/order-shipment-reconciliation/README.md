# Compare order and shipment exports in Excel

Use this example to answer two questions from separate order and dispatch exports: which orders shipped a different quantity, and which IDs appear in only one export?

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
