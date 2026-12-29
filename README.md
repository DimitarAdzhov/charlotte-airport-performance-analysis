# Charlotte Douglas International Airport | Flight reliability in 2025

**Power BI · Power Query · DAX · 390,853 domestic flight records · 136 connected airports**

Charlotte Douglas International Airport is one of the busiest aviation hubs in the United States. Living in Charlotte, I was interested in understanding how reliably the airport operates and whether certain airlines, routes or times of day experience consistently greater disruption.


I started this project by analyzing a single month of flight data. As I explored the results, it became clear that one month would provide a limited picture of airport performance, particularly given the potential influence of seasonal travel patterns and weather.


I expanded the analysis to cover the entire 2025 calendar year, combining 12 monthly datasets from the U.S. Bureau of Transportation Statistics into an interactive five-page Power BI report.

The main objective was to understand where operational performance deteriorates, identify the factors associated with delays and explore where targeted improvements could have the greatest impact.

Where should an operations team start if it wants fewer flights to arrive late at Charlotte Douglas International Airport (CLT)?

**Start with evening arrivals from Dallas/Fort Worth and Nashville.** Across the network, flights scheduled to arrive between 6 p.m. and midnight accounted for **28.39% of eligible arrivals but 43.93% of late arrivals**. Dallas/Fort Worth and Nashville had the largest gaps in flight counts against an illustrative 85% on-time target. On both routes, roughly four in ten evening arrivals were late.

The answer changes if the goal is to reduce **total time lost**. New York LaGuardia accumulated more arrival delay hours than any other origin. That distinction matters when deciding where to spend limited time investigating delays.

## Annual results

The analysis covers 2025 domestic nonstop flights reported to the U.S. Bureau of Transportation Statistics (BTS) with CLT as either origin or destination. Each record represents one scheduled flight leg. A flight counts as late at **15 minutes or more** behind schedule.

|Measure|Departures from CLT|Arrivals at CLT|
|-|-:|-:|
|Scheduled flights|195,425|195,428|
|Cancellations|3,340|3,483|
|Cancellation rate|1.71%|1.78%|
|Flights eligible for on-time performance (OTP)|192,085|191,710|
|Late flights|46,038|37,499|
|**On-time performance**|**76.03%**|**80.44%**|

Arrival OTP exceeded departure OTP by **4.41 percentage points**. These figures describe different groups of flights. To measure how often a late start was recovered, the analysis follows the same inbound flight from its origin to CLT.

Across all eligible inbound flights, arrival lateness averaged **18.32 minutes**, with early flights contributing zero. The annual total was **58,549 flight-hours** of arrival delay. Passenger delay hours would require knowing how many people were on each flight.

## Five business questions

Each section follows one page of the Power BI report. The full-year figures use all carriers and airports. The evening comparisons by month and origin are additional calculations on the same flight records.

### 1\. Which carriers account for the most disruption, and which have the highest rates?

**Page 1 · Airport Performance Overview**

## Airport Performance Overview
![Airport Performance Overview](images/01_airport_overview.png)

The carrier charts pair delay totals with punctuality, average lateness and directional cancellation rates. They answer two different management questions.

* **Where is the largest volume of disruption?** American Airlines (AA) accounted for 60.33% of scheduled records and 59.18% of all arrival delay minutes. Its large total is broadly consistent with the size of its schedule.
* **Where are cancellations unusually frequent?** PSA Airlines (OH) accounted for 24.81% of scheduled records and 42.37% of cancellations. Its departure cancellation rate was 2.88%, compared with 0.65% for Delta (DL). The next step is to compare similar routes and departure times before attributing the gap to operating practices.

The delay-cause breakdown gives a second way to prioritize investigations.

|BTS category|Attributed arrival delay minutes|
|-|-:|
|Late-arriving aircraft|1,511,312|
|Air carrier|1,173,293|
|National Airspace System|432,393|
|Weather|222,895|
|Security|3,949|
|**Total**|**3,343,842**|

Late aircraft and carrier delays together accounted for **80.29% of attributed minutes**. A late aircraft can carry forward a disruption from an earlier leg. These categories alone cannot establish where the original problem began or how much was preventable.

### 2\. When did service break down?

**Page 2 · Monthly Performance \& Disruption Trends**

## Monthly Performance & Disruption Trends

![Monthly Performance](images/02_monthly_performance.png)

The monthly volume, OTP, cancellation and delay charts reveal two distinct problems. January had the highest risk of a flight being cancelled. In June, flights that reached Charlotte were especially likely to arrive late.

|Month|Finding|Operational question|
|-|-|-|
|January|1,535 cancellations, or 4.55% of scheduled flights|Were losses concentrated on a few disruption days?|
|June|Lowest arrival OTP at 72.39% and highest average arrival lateness at 27.00 minutes|Which inbound schedules were most exposed?|
|July|Lowest departure OTP at 65.40%|Did delays cluster around specific departure waves?|
|September|Highest arrival OTP at 87.73%|How did the same routes perform at comparable hours?|

January alone accounted for **22.50% of annual cancellations**, yet its arrival OTP was 83.66%, above the annual average. Cancelled flights never enter the arrival OTP denominator. A manager who looked only at punctuality could miss the most disruptive month for cancelled service.

### 3\. How does reliability change during the day?

**Page 3 · Operational Patterns \& Route Analysis**

## Operational Patterns & Route Analysis

![Operational Patterns](images/03_operational_patterns.png)

The hourly charts compare scheduled activity with punctuality and taxi times. The time-band comparison adjusts late-aircraft minutes for the number of eligible arrivals, so a busy period can be compared with a quieter one.

|Scheduled arrival at CLT|Eligible arrivals|Arrival OTP|Late-aircraft minutes per 100 eligible arrivals|
|-|-:|-:|-:|
|05:00–05:59|2,181|85.28%|397|
|06:00–09:59|40,882|89.58%|211|
|10:00–13:59|48,708|86.23%|512|
|14:00–17:59|44,986|78.79%|926|
|18:00–23:59|54,430|69.73%|1,365|

Morning to evening, arrival OTP fell by **19.85 percentage points**. Late-aircraft delay minutes per 100 eligible arrivals rose by a factor of **6.45**. These patterns are consistent with delays carrying forward through a day of flying.

**Does the evening pattern hold outside summer?** Yes. In all 12 months, flights scheduled for 18:00–23:59 were more likely to arrive late than those scheduled for 00:00–17:59. The full-day comparison includes the overnight records omitted from the hourly charts.

|Scheduled arrival|Late / eligible, full year|Late rate|Late / eligible, June|June late rate|
|-|-:|-:|-:|-:|
|Before 18:00|21,025 / 137,280|15.32%|2,116 / 11,407|18.55%|
|18:00–23:59|16,474 / 54,430|30.27%|2,271 / 4,484|50.65%|

In June, **more flights arrived late in the six evening hours than in the preceding 18 hours combined**. That makes June evenings a useful starting point for reviewing individual disruption days.

**How often did late flights recover?** Of 37,871 eligible inbound flights that left their origin at least 15 minutes late, 7,394 arrived less than 15 minutes late. The recovery rate was **19.52%**. A recovered flight could still arrive a few minutes behind schedule.

Average taxi-out was **21.10 minutes** and taxi-in was **13.17 minutes**. These measure different ground movements. Identifying avoidable taxi time would require comparable runway, gate and traffic conditions.

### 4\. Which routes offer the greatest opportunity to improve punctuality?

**Page 4 · Business Impact \& Improvement Opportunities**

## Business Impact & Improvement Opportunities

![Scenario Analysis](images/04_scenario_analysis.png)

The target slicer applies a common arrival OTP threshold to each origin. Routes already meeting the target retain their actual performance. For each remaining route, the model multiplies its shortfall by its eligible arrival count. A modest improvement on a busy route can therefore outweigh a larger percentage gap on a small route.

**At an illustrative 85% target**, 116 origins fell below the threshold. The five largest opportunities were as follows.

|Inbound origin|Eligible arrivals|Actual OTP|Modeled reduction in late arrivals|Actual delay hours|
|-|-:|-:|-:|-:|
|Dallas/Fort Worth (DFW)|3,885|72.54%|484|1,336|
|Nashville (BNA)|3,699|74.70%|381|1,308|
|Chicago O’Hare (ORD)|4,163|76.46%|356|1,398|
|Atlanta (ATL)|4,703|78.06%|327|1,383|
|New York LaGuardia (LGA)|4,738|78.30%|317|1,826|

DFW recorded 1,067 late arrivals. At 85% OTP, 15% of 3,885 arrivals could remain late, equivalent to 582.75 flights. The difference is **484.25 modeled flight equivalents**. The model keeps fractional values until the final display to avoid rounding each route separately.

|Scope of improvement|Modeled reduction in late arrivals|Network arrival OTP|
|-|-:|-:|
|Actual 2025 baseline|—|80.44%|
|Ten largest opportunities reach 85%|3,198|82.11%|
|All below-target origins reach 85%|8,991|85.13%|

The ten priority origins accounted for **20.79% of eligible arrivals and 35.57% of the modeled opportunity**. Reaching the target on those ten routes alone would still leave the network below 85%. Improving every below-target route would reduce the count of late arrivals by 23.98% and raise network OTP by 4.69 percentage points. The network ends slightly above 85% because stronger routes retain their performance.

The scenario holds schedules, cancellations, diversions and eligible flight counts constant. It quantifies the size of a performance gap. It cannot predict realized savings, the cost of an intervention or the number of minutes recovered.

### 5\. How dependent is the network on a small group of carriers?

**Page 5 · Network Structure \& Airline Dependency**

## Network Structure & Airline Dependency

![Network Analysis](images/05_network_analysis.png)

The carrier-share, connection and schedule charts show how activity is distributed across **10 reporting carriers and 136 connected airports**. Here a connection means the airport at the opposite end of a CLT flight, with both directions combined.

|Network measure|2025 result|
|-|-:|
|AA and OH combined|332,773 scheduled records · 85.14%|
|Airports with one reporting carrier|48 of 136 · 35.29%|
|Flights on those connections|64,687 · 16.55%|
|Ten busiest airport connections|83,875 · 21.46%|
|AA share of the DFW connection|93.42%|

The single-carrier connections account for over a third of network destinations but only a sixth of flight activity. A plan focused solely on the busiest routes could overlook smaller communities with few same-airport alternatives.

The schedule also shows distinct waves. The 19:00 hour had **18,531 scheduled arrivals** across the year, followed by **16,985 scheduled departures** in the 20:00 hour. This sequence is worth investigating for connection risk. Flight schedules alone cannot identify which passengers transferred between those flights.

## Recommended actions

|Priority|First step|How to evaluate it|
|-|-|-|
|1. Investigate evening arrivals|Review DFW and BNA with carrier operations teams. Match inbound aircraft to prior legs and examine actual turnaround time. Evening late rates were 39.18% from DFW and 40.35% from BNA.|Track late arrivals per 100 flights, late-aircraft minutes per 100 and cancellations against similar routes and hours.|
|2. Investigate severe delays separately|Review LGA’s longest delays and identify whether a few days dominate its 1,826 hours.|Compare total delay hours, the 90th percentile of lateness and the share of flights at least 60 minutes late.|
|3. Review cancellation exposure|Break January cancellations down by date, carrier and route. Examine OH alongside carriers serving comparable schedules.|Track cancellation rates and the time to the next available departure on affected routes.|
|4. Review service continuity|Identify single-carrier airports with infrequent service and limited alternatives.|Estimate days without service and the number of seats available for rebooking after a cancellation.|

A practical first pilot would focus on DFW and BNA evenings. Before changing schedules, determine whether inbound aircraft routinely reached the origin late or whether delays arose during the turnaround. The answer determines which team can act.

## Data and methods

**Source:** U.S. Department of Transportation, Bureau of Transportation Statistics, [Reporting Carrier On-Time Performance (1987–present)](https://www.transtats.bts.gov/TableInfo.asp?QO_fu146_anzr=b0-gvzr&gnoyr_VQ=FGJ), January–December 2025. See also the [BTS delay reporting overview](https://www.transtats.bts.gov/ot_delay/).

1. **Import and clean.** Power Query combines 12 monthly CSV files, retains 33 source fields and filters to records where `Origin = "CLT"` or `Dest = "CLT"`.
2. **Model.** Four derived fields identify flight direction, the connected airport, the scheduled hour at CLT and the time band. Departures use scheduled departure time and arrivals use scheduled arrival time. A calendar table supports monthly analysis. A disconnected target table supplies the scenario selection.
3. **Calculate.** DAX measures use flight counts as denominators. Airport-wide rates weight each eligible flight equally. Small and large routes therefore contribute in proportion to their traffic.



|Metric|Calculation|
|-|-|
|Departure OTP|Departures less than 15 minutes late divided by non-cancelled departures. The 456 flights diverted after departure retain a measurable departure time.|
|Arrival OTP|Arrivals less than 15 minutes late divided by non-cancelled, non-diverted arrivals.|
|Cancellation rate|Cancelled flights divided by scheduled flights in the same selection. Overall, 6,823 / 390,853 = 1.75%.|
|Arrival diversion rate|Diverted arrivals divided by non-cancelled inbound flights. 235 / 191,945 = 0.12%.|
|Average arrival delay|Sum of positive arrival minutes divided by all eligible arrivals. Early and exactly on-time arrivals contribute zero.|
|Taxi times|Mean recorded taxi-out for completed CLT departures and taxi-in for completed CLT arrivals. Cancelled and diverted legs are excluded.|
|Route opportunity|Eligible inbound flights × max(0, selected target − actual route OTP), with rates expressed as fractions.|
|Scenario OTP|Actual network OTP + sum of route opportunities / eligible network arrivals.|

**Eligibility check.** The 7,058 records outside the two OTP populations consist of 3,340 cancelled departures, 3,483 cancelled arrivals and 235 diverted arrivals. This leaves 383,795 eligible observations across both directions.

**Delay check.** The five cause fields reconcile to 3,343,842 minutes on arrivals at least 15 minutes late. Another 169,071 minutes came from delays of 1–14 minutes, bringing total positive lateness to 3,512,913 minutes. Blank cause fields on short delays are consistent with this reporting threshold.

**Time coverage.** Hourly and time-band visuals restricted to 05:00–23:59 cover 390,305 scheduled records, or 99.86% of the total. All 548 excluded records were inbound. Full-year totals include overnight flights. Monthly grouping follows the source flight date, which can differ from the local arrival date on overnight legs.



## Limitations and future research

* **Coverage and seasonality.** The results describe reported domestic flights in one year. Compare several years of matched routes and months before treating the summer pattern as recurring.
* **Cause and responsibility.** Route length, weather, aircraft rotations and schedule mix can all affect comparisons. Join flight legs by aircraft and time, then add airport weather and air traffic restrictions to distinguish inherited delays from local conditions.
* **Carrier concentration.** Reporting codes identify operators. Codeshares and related companies complicate conclusions about commercial competition. Compare operating and marketing carriers, service frequency and seat capacity.
* **Customer and financial impact.** Each flight carries equal weight. Passenger counts, itineraries, missed connections and cost data would support a passenger-weighted analysis and a business case for intervention.
* **Target feasibility.** The 85% benchmark is illustrative. Test route-specific targets against historical performance and track delay severity and cancellations alongside OTP. Moving a flight from 15 to 14 minutes late changes its classification, while reducing a 90-minute delay to 30 minutes leaves it classified as late.

## Using the report

1. Open `Flights2025.pbix` in Power BI Desktop. The imported data supports exploration without refreshing the source files.
2. Clear selections for the annual baseline. On Page 3, compare routes ranked by delay hours with the opportunity ranking on Page 4.
3. Set the Page 4 arrival OTP target to **85%** to reproduce the scenario above. Change the target to see how route priorities and network results respond.

## Project Resources

- [View the complete dashboard PDF](documentation/dashboard_report.pdf)
- [Download the Power BI project](dashboard/CLT_Flight_Performance_2025.pbix)
- [Explore the DAX measures](dax/measures.md)
- [View data sources](data/data_sources.md)

