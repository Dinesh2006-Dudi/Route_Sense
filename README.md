# Asha Delivery Estimate Project

## What is this project?
Asha gives a delivery time to the customer at pickup time.
This project checks one simple question:

**Is Asha's estimate correct, or does she give too little / too much time?**

## Data
- **120 deliveries** (invented / synthetic data, labelled in the file)
- **Dates:** 15-19 Dec 2026
- **Areas:** Ramachandrapuram Town and Hostel Zone
- **Methods:** Bicycle and Scooter
- **Status:** 91 Completed, 16 Unfinished, 13 Cancelled

Example: Pickup 2:00 pm + estimate 20 minutes = expected 2:20 pm.

## Tasks

### Task 1 - Create data
Made records for about 100+ deliveries with area, method, pickup time,
first estimate, status, actual time and reason.

File: `asha_deliveries_task1.csv` (original, never changed)

### Task 2 - Two estimates, one delivery
One customer got a second estimate on the way.
I made two tables: one row per delivery, one row per estimate message.
Every delivery, estimate and original row has an ID.

Example D063: EST-018 at 11:03 for 15 min, EST-019 at 11:13 for 25 min.
Both link to same delivery D063, so it is not two deliveries.

Files: `deliveries_task2_copy.csv`, `estimates_task2.csv`

### Task 3 - Spot problems
Checked midnight date problem (11:50 pm to 12:10 am next day),
near-duplicates, very late trips, unfinished and cancelled trips.
No exact duplicates were found.

File: `investigation_log_task3.csv`

### Task 4 - Clean copy
Original kept intact. Clean copy accounts for all 120 entries:
67 verified completed + 24 very late + 13 cancelled +
3 still on road + 13 unresolved = 120.

Difficult case D063 was 20 min late due to rain.
It was kept and flagged, not deleted, because rider update is evidence.

Files: `clean_deliveries_task4.csv`, `accounting_summary_task4.csv`

### Task 5 - Estimate accuracy
Used only **91 completed** trips.
Left out 16 unfinished and 13 cancelled (no actual delivery time).

- Average signed error: **+5.09 minutes** (Asha gives too little time)
- Average absolute error: **6.08 minutes** (size of error)
- Median error: **+2 minutes**
- Within 5 minutes: **67/91 = 73.6%**

Average is not the full story. 24 very late trips (average +16.67 min)
pulled the average up.

Area comparison: Hostel Zone 79.1% within 5 min,
Ramachandrapuram Town 68.8% within 5 min.
Bicycle and scooter were almost the same.

File: `estimate_accuracy_task5.csv`

### Task 6 - Test the conclusion
Predictions were written before each test, on separate copies.

- Change one estimate: average 5.09 -> 4.87 min (small change)
- Minutes to seconds: 305.3 seconds = 5.09 min (no difference)
- Duplicate message: no change (message is not a new delivery)
- Remove 24 very late trips: average becomes +0.94 min (big change)

Conclusion is strong for small changes, but very late trips
must be reported separately.

File: `sensitivity_tests_task6.csv`

### Task 7 - Advice for Asha
- **Keep:** Estimate at pickup, send second estimate on rider update.
- **Change:** Add buffer time for Town, rain and traffic.
- **Investigate:** 13 unresolved trips, vehicle puncture cancellations,
  wrong hostel block.

File: `asha_guide_task7.txt`

## How to reproduce results
1. Open `proof_notebook_asha_project.ipynb` in Google Colab.
2. Upload `clean_deliveries_task4.csv` and `estimates_task2.csv`.
3. Run all cells.
4. You should get: 120 total, 91 completed,
   signed average +5.09, absolute average 6.08, median +2.
5. Check D063: 11:03 + 15 min = 11:18 expected, actual 11:38, error +20.

## Limits
- Data is invented, not real company data.
- Only daytime data (9:00 am to 5:55 pm), no night deliveries.
- 13 unresolved trips final status is unknown.
- Conclusion is for these 2 areas and 5 days only.

## Files
| File | Use |
|---|---|
| asha_deliveries_task1.csv | Original data |
| deliveries_task2_copy.csv | Delivery copy with IDs |
| estimates_task2.csv | All estimate messages |
| investigation_log_task3.csv | Problems found |
| clean_deliveries_task4.csv | Clean copy |
| accounting_summary_task4.csv | 120 entries summary |
| estimate_accuracy_task5.csv | Accuracy results |
| sensitivity_tests_task6.csv | Test results |
| asha_guide_task7.txt | Final guide for Asha |
| proof_notebook_asha_project.ipynb | Proof code |
