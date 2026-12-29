# How the CLT flight metrics were calculated

## From scheduled flights to on-time performance

Power Query combined 12 files and kept flights where CLT was the origin or destination. Each row represents one scheduled domestic flight leg. For departures the connected airport is the destination. For arrivals it is the origin.

|2025 reconciliation|From CLT|To CLT|
|-|-:|-:|
|Scheduled|195,425|195,428|
|Cancelled|3,340|3,483|
|Diversions excluded from punctuality|0|235|
|Eligible for on-time performance|192,085|191,710|
|At least 15 minutes late|46,038|37,499|
|On time|76.03%|80.44%|

All 7,058 exclusions reconcile. The 456 flights that departed CLT and later diverted still had a measurable departure time. Inbound diversions were excluded from arrival punctuality.

* **On-time performance (OTP)** divides flights less than 15 minutes late by eligible flights in the same selection. Each flight carries equal weight.
* **Cancellation rate** uses all scheduled flights in the selection. The arrival diversion rate uses non-cancelled inbound flights.
* **Average arrival delay** divides 3,512,913 positive delay minutes by 191,710 eligible arrivals. Early flights contribute zero. The result is 18.32 minutes.
* **Delay causes** account for 3,343,842 minutes on flights at least 15 minutes late. The other 169,071 minutes came from delays of 1–14 minutes.
* **Recovery** counts inbound flights that departed at least 15 minutes late and arrived less than 15 minutes late. Of 37,871 eligible late starts, 7,394 recovered (19.52%).

## Time and network comparisons

Months follow the BTS flight date. Hourly analysis uses scheduled local time at CLT. Charts restricted to 05:00–23:59 cover 390,305 records (99.86%). Annual totals include all 548 overnight records.

Network shares combine both directions. A single-carrier connection had one reporting carrier in the annual schedule. Reporting codes alone cannot establish ownership or the availability of alternative bookings.

## What the 85% scenario means

For each inbound origin, multiply eligible arrivals by the positive gap between the selected target and actual OTP. Routes above target keep their existing results. Add up the fractional estimates before rounding.

For Dallas/Fort Worth, 1,067 of 3,885 arrivals were late. At 85% OTP, the modeled reduction is 1,067 − (3,885 × 0.15) = 484.25 flight equivalents.

Across all origins the estimate is about 8,991 fewer late arrivals, raising OTP to 85.13%. This scenario holds traffic, cancellations and diversions constant. It does not estimate implementation costs or guarantee an operational improvement.

## Validation

The audited import matched the 12 monthly BTS extracts across 33 retained fields after data types were aligned. All 365 dates were present. No duplicates were found using flight date, reporting carrier, flight number, origin, destination and scheduled departure time together.

