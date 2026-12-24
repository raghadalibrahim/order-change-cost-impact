# Order Change Cost Impact

Estimate the extra cost or savings when a customer changes an order after materials have been purchased. This manual n8n workflow reads purchasing and production records from Google Sheets and checks both departments' evidence before calculating a total.

![Order Change Cost Impact Workflow](1.png)

> The screenshot shows the original Arabic workflow. The downloadable version uses English node names, headers, actions and messages.

## Example: a color change after cutting

Create three tabs in one Google spreadsheet. Paste each tab-separated example into A1 of the matching tab. Use whole minor units in one currency. For SAR, 40000 represents SAR 400.

### Change Requests

~~~tsv
Change ID	Order ID	Requested Change	Currency	Purchasing Status	Purchasing Count	Purchasing Reference	Production Status	Production Count	Production Reference
CH-1	ORD-1	Change color	SAR	Confirmed	1	PO-OK	Confirmed	1	MFG-OK
~~~

### Purchasing Impact

~~~tsv
Change ID	Impact ID	Item	Action	Original Cost	Refund or Savings	Replacement and Fees	Currency	Evidence Reference
CH-1	P-1	Panels	Return	40000	25000	42000	SAR	PO-7
~~~

### Production Impact

~~~tsv
Change ID	Impact ID	Item	Action	Original Cost	Refund or Savings	Replacement and Fees	Currency	Evidence Reference
CH-1	M-1	Cutting	Rework	10000	0	8000	SAR	MO-5
~~~

## Run in n8n

1. Import workflow.json. In **Change Settings**, set spreadsheetId to the ID between /d/ and /edit in the sheet URL. Set changeId to CH-1.
2. Connect Google Sheets OAuth in **Read Department Records**.
3. Execute manually and open **Change Impact Report**. Inspect the source rows and references before deciding.

## Check the result

The example returns **ready_for_decision**. Replacement panels cost SAR 420 and rework costs SAR 80. Returning the original panels recovers SAR 250. The change therefore adds **SAR 250** to the original SAR 500 plan.

The report shows incrementalMinor as 25000. The remaining original cost is already part of the baseline. Adding it again would double-count it.

## Input rules

- Use one request row per Change ID. Give each impact a unique ID across both departments for that change.
- Each department must provide Confirmed, a reference and a matching row count, including zero when unaffected.
- Purchasing actions are Cancel, Return, Replace and Keep. Production actions are Rework, Stop Work, Replace and Keep.
- Refunds or savings cannot exceed the original cost. For Keep, enter zero for both savings and replacement costs.

Try changing Production Count to 2 without adding another row. Expect **needs_review** with no total. Resolve any discrepancies before approving the change.
