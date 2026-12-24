# Project summary

Sales needs a cost estimate before accepting a late order change. Purchasing can recover some material costs, while production may need to repeat work.

The workflow joins three Google Sheets tabs by change ID. It checks departmental confirmations, expected row counts, actions, currencies, amounts and evidence references. Duplicate impact IDs prevent a total from being reported.

Each valid row contributes replacement costs and fees minus refunds or avoided costs. A negative difference represents savings. The report preserves source rows and separates remaining original costs from the incremental amount.

The workflow does not approve requests, modify orders or issue refunds.
