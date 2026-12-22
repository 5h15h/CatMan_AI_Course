# Synthetic merchandising dataset, version 2

A fictional 340-store grocery chain with three categories (Snacks, Beverages, Breakfast), 162 SKUs and 26 weeks of history (week ending 2026-06-14 to 2026-12-06). All names, prices and figures are invented. The latest full week is the week ending 2026-12-06, reviewed on Monday 2026-12-07.

This version has three times as many SKUs as the first sample (54 to 162) and ten linked tables instead of one flat export. SKU ids and values do not match the first sample file, so treat this as a replacement.

## Course materials

Ten exercises follow one working day for a category manager. Attendees use the handouts in `exercises`. The guides in `facilitator_guides` hold the spoken narrative, timings and expected answers, so attendees should leave them until after the session.

| Exercise | Handout | Facilitator guide |
|---|---|---|
| 1. Get the data into your AI assistant | [PDF](exercises/Exercise_01_Get_the_data_into_your_AI_assistant.pdf) | [PDF](facilitator_guides/Exercise_01_Facilitator_Guide_Get_the_data_into_your_AI_assistant.pdf) |
| 2. Read the week before your first meeting | [PDF](exercises/Exercise_02_Read_the_week_before_your_first_meeting.pdf) | [PDF](facilitator_guides/Exercise_02_Facilitator_Guide_Read_the_week_before_your_first_meeting.pdf) |
| 3. Build the range review shortlist | [PDF](exercises/Exercise_03_Build_the_range_review_shortlist.pdf) | [PDF](facilitator_guides/Exercise_03_Facilitator_Guide_Build_the_range_review_shortlist.pdf) |
| 4. Size the supply problem | [PDF](exercises/Exercise_04_Size_the_supply_problem.pdf) | [PDF](facilitator_guides/Exercise_04_Facilitator_Guide_Size_the_supply_problem.pdf) |
| 5. Decide which promotions still run | [PDF](exercises/Exercise_05_Decide_which_promotions_still_run.pdf) | [PDF](facilitator_guides/Exercise_05_Facilitator_Guide_Decide_which_promotions_still_run.pdf) |
| 6. Fill the shelf and check the price | [PDF](exercises/Exercise_06_Fill_the_shelf_and_check_the_price.pdf) | [PDF](facilitator_guides/Exercise_06_Facilitator_Guide_Fill_the_shelf_and_check_the_price.pdf) |
| 7. Write to the supplier, the stores and supply planning | [PDF](exercises/Exercise_07_Write_to_the_supplier_stores_and_supply_planning.pdf) | [PDF](facilitator_guides/Exercise_07_Facilitator_Guide_Write_to_the_supplier_stores_and_supply_planning.pdf) |
| 8. Screen the new product submissions | [PDF](exercises/Exercise_08_Screen_the_new_product_submissions.pdf) | [PDF](facilitator_guides/Exercise_08_Facilitator_Guide_Screen_the_new_product_submissions.pdf) |
| 9. Brief the director on one page | [PDF](exercises/Exercise_09_Brief_the_director_on_one_page.pdf) | [PDF](facilitator_guides/Exercise_09_Facilitator_Guide_Brief_the_director_on_one_page.pdf) |
| 10. Turn the day into a repeatable skill | [PDF](exercises/Exercise_10_Turn_the_day_into_a_repeatable_skill.pdf) | [PDF](facilitator_guides/Exercise_10_Facilitator_Guide_Turn_the_day_into_a_repeatable_skill.pdf) |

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

Files are in the `data` folder (CSV) and in `merchandising_dataset_v2.xlsx` (one sheet per table). Licence: CC0 1.0, see `LICENSE`.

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
- The data contains planted quality problems such as missing weeks, a blank margin, a duplicated row and a conflicting launch date. They are there so skills can be tested on stopping and flagging. The facilitator guides contain the expected answers for each exercise.
