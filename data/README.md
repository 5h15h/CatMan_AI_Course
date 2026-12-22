# Sample data for the course

This is the data used in the [category manager AI course](../README.md).

A fictional 340-store grocery chain with three categories (Snacks, Beverages, Breakfast), 162 SKUs and 26 weeks of history (week ending 2026-06-14 to 2026-12-06). All names, prices and figures are invented. The latest full week is the week ending 2026-12-06, reviewed on Monday 2026-12-07.

## Tables

| File | Rows | What it holds |
|---|---|---|
| sku_master | 162 | One row per SKU: brand, private label, pack, shelf life, lead time, list price and cost, overlap with the stronger line, contract flag |
| weekly_sales | 4,008 | One row per SKU per week: stores, units, net and shelf price, cost, margin, promo, stockout days, stock on hand, weeks of cover |
| weekly_performance_export | 162 | The latest week as a flat report export, one row per SKU, with 4 week and 13 week averages, streak, price index and cover |
| suppliers | 14 | Relationship tier, payment terms, on-time-in-full %, lead time, rebate, last joint business review |
| contract_register | 10 | Supplier volume contracts: dates, SKUs covered, weekly volume commitment against actual, penalty clause |
| promo_calendar | 132 | Completed promotions with baseline, actual and uplift, plus planned promotions for the next five weeks |
| competitor_prices | 738 | Shelf prices at three competitors on 2026-11-08 and 2026-12-06 for about 70% of SKUs |
| segment_sales | 1,170 | Weekly category sales by region (5) and store format (3), 15 segments |
| range_submissions | 30 | Thirty new product submissions from suppliers waiting for a range decision |
| past_decisions | 20 | Twenty range decisions made at the review on 2026-09-13, for testing a skill against past judgment |

Each table is a CSV file in this folder. The workbook `merchandising_dataset_v2.xlsx` holds all ten tables, one per sheet. The one-day course uses `class_data.xlsx`, a smaller workbook with six of the tables. `AI_class_data.zip` packs that workbook with `past_decisions.csv` and separate CSV copies of the six tables. License for the data: CC0 1.0, see [LICENSE](LICENSE).

Tables join on `sku`, `supplier_id` or `supplier`, `contract_id` and `week_ending`. In the Excel workbook each table is a sheet.

## What you can build with it

| Task | Tables to use |
|---|---|
| Weekly performance report | weekly_performance_export, weekly_sales |
| Delist or range shortlist | weekly_performance_export, sku_master, contract_register |
| Test a skill against past decisions | past_decisions, weekly_sales cut at week_ending 2026-09-13 |
| Supplier note | suppliers, sku_master, weekly_performance_export |
| Check supplier submissions against range criteria | range_submissions, sku_master |
| Promotion readout and planning | promo_calendar, weekly_sales |
| Price comparison against competitors | competitor_prices, weekly_sales |
| Availability and out-of-stock review | weekly_sales (stockout_days, weeks_of_cover), suppliers (otif_pct) |
| Cost increase and margin erosion | weekly_sales (unit_cost, margin_pct over time) |
| Contract compliance against commitment | contract_register, weekly_sales |
| Region and format performance | segment_sales |
| Seasonality and holiday planning | weekly_sales over 26 weeks |
| Range reset planning (lead times, case packs, minimum orders) | sku_master, suppliers |

## Sample criteria used in the course

These are the rules the past decisions and submission outcomes were built on. Replace them with your client's own.

**Delist shortlist.** A SKU is shortlisted if it meets any one of: under 0.8 units per store per week for nine consecutive weeks; margin under 18%; more than 70% overlap with a stronger line. It is never shortlisted if it launched under six months before the review date, or if it is covered by a supplier volume contract that is still in force.

**Range entry for new submissions.** Implied margin of at least 25%; estimated overlap with the nearest existing SKU of no more than 50%; nutrition and allergen documents provided. All three met is Accept, one missed is Refer, two or more missed is Reject.

## Notes on the data

- Past decisions are dated 2026-09-13. To reproduce them, use only weekly_sales rows up to that week, and treat a contract as in force only if it had not ended by that date.
- Weekly figures include seasonality. Beverages fall and Breakfast rises into winter, and Thanksgiving week lifts Snacks and Beverages.
- Margin is calculated on the net price paid, so promotional weeks include any supplier funding.
- New lines have fewer than 26 weeks of history because they only have rows from their launch week.
- The data contains planted quality problems such as missing weeks, a blank margin, a duplicated row and a conflicting launch date. They are there so skills can be tested on stopping and flagging. The [facilitator guides](../facilitator_guides) contain the expected answers for each exercise.
