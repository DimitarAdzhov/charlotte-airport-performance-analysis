# DAX measure reference

These 63 measure definitions come from the audited 2025 Power BI model. Select a measure name to inspect its formula. For a quick walkthrough, start with **Eligible Arrivals**, **Arrival On-Time %** and **Potentially Avoided Late Arrivals**.

## Flight counts and eligibility

These measures determine which flights enter each calculation. Missing flag checks help distinguish missing data from legitimate exclusions.

<details>
<summary>Total Records</summary>

```dax
Total Records =
COUNTROWS(Flights)
```

</details>

<details>
<summary>Arrival Records</summary>

```dax
Arrival Records =
CALCULATE(
    \[Total Records],
    Flights\[Flight\_Direction] = "Arrival"
)
```

</details>

<details>
<summary>Departure Records</summary>

```dax
Departure Records =
CALCULATE(
    \[Total Records],
    Flights\[Flight\_Direction] = "Departure"
)
```

</details>

<details>
<summary>Eligible Arrivals</summary>

```dax
Eligible Arrivals =
CALCULATE(
    COUNTROWS(Flights),
    Flights\[Flight\_Direction] = "Arrival",
    Flights\[Cancelled] = 0,
    Flights\[Diverted] = 0,
    NOT(ISBLANK(Flights\[ArrDel15]))
)
```

</details>

<details>
<summary>Eligible Departures</summary>

```dax
Eligible Departures =
CALCULATE(
    COUNTROWS(Flights),
    Flights\[Flight\_Direction] = "Departure",
    Flights\[Cancelled] = 0,
    NOT(ISBLANK(Flights\[DepDel15]))
)
```

</details>

<details>
<summary>Arrivals Missing OTP Flag</summary>

```dax
Arrivals Missing OTP Flag =
CALCULATE(
    \[Total Records],
    FILTER(
        Flights,
        Flights\[Flight\_Direction] = "Arrival"
            \&\& Flights\[Cancelled] = 0
            \&\& Flights\[Diverted] = 0
            \&\& ISBLANK(Flights\[ArrDel15])
    )
)
```

</details>

<details>
<summary>Departures Missing OTP Flag</summary>

```dax
Departures Missing OTP Flag =
CALCULATE(
    \[Total Records],
    FILTER(
        Flights,
        Flights\[Flight\_Direction] = "Departure"
            \&\& Flights\[Cancelled] = 0
            \&\& ISBLANK(Flights\[DepDel15])
    )
)
```

</details>

<details>
<summary>Flight Count</summary>

```dax
Flight Count =
COUNTROWS(Flights)
```

</details>

<details>
<summary>Total Arrivals</summary>

```dax
Total Arrivals =
CALCULATE(
    \[Total Records],
    Flights\[Flight\_Direction] = "Arrival"
)
```

</details>

<details>
<summary>Total Departures</summary>

```dax
Total Departures =
CALCULATE(
    \[Total Records],
    Flights\[Flight\_Direction] = "Departure"
)
```

</details>

## Punctuality and disruptions

Compare each numerator with its denominator. The cancellation rates use scheduled flights, while OTP uses eligible flights.

<details>
<summary>Arrival On-Time %</summary>

```dax
Arrival On-Time % =
VAR EligibleFlights =
    FILTER(
        Flights,
        Flights\[Flight\_Direction] = "Arrival"
            \&\& Flights\[Cancelled] = 0
            \&\& Flights\[Diverted] = 0
            \&\& NOT(ISBLANK(Flights\[ArrDel15]))
    )
VAR OnTimeFlights =
    FILTER(
        EligibleFlights,
        Flights\[ArrDel15] = 0
    )
RETURN
    DIVIDE(
        COUNTROWS(OnTimeFlights),
        COUNTROWS(EligibleFlights)
    )
```

</details>

<details>
<summary>Departure On-Time %</summary>

```dax
Departure On-Time % =
VAR EligibleFlights =
    FILTER(
        Flights,
        Flights\[Flight\_Direction] = "Departure"
            \&\& Flights\[Cancelled] = 0
            \&\& NOT(ISBLANK(Flights\[DepDel15]))
    )
VAR OnTimeFlights =
    FILTER(
        EligibleFlights,
        Flights\[DepDel15] = 0
    )
RETURN
    DIVIDE(
        COUNTROWS(OnTimeFlights),
        COUNTROWS(EligibleFlights)
    )
```

</details>

<details>
<summary>Average Arrival Delay</summary>

```dax
Average Arrival Delay =
CALCULATE(
    AVERAGE(Flights\[ArrDelayMinutes]),
    Flights\[Flight\_Direction] = "Arrival",
    Flights\[Cancelled] = 0,
    Flights\[Diverted] = 0
)
```

</details>

<details>
<summary>Late Arrival Flights</summary>

```dax
Late Arrival Flights =
CALCULATE(
    COUNTROWS(Flights),
    Flights\[Flight\_Direction] = "Arrival",
    Flights\[Cancelled] == 0,
    Flights\[Diverted] == 0,
    Flights\[ArrDel15] == 1
)
```

</details>

<details>
<summary>Late Arrival Share</summary>

```dax
Late Arrival Share =
DIVIDE(
    \[Late Arrival Flights],
    CALCULATE(
        \[Late Arrival Flights],
        REMOVEFILTERS(Flights\[Connected Airport])
    )
)
```

</details>

<details>
<summary>Cancelled Arrivals</summary>

```dax
Cancelled Arrivals =
CALCULATE(
    \[Total Records],
    Flights\[Flight\_Direction] = "Arrival",
    Flights\[Cancelled] = 1
)
```

</details>

<details>
<summary>Cancelled Departures</summary>

```dax
Cancelled Departures =
CALCULATE(
    \[Total Records],
    Flights\[Flight\_Direction] = "Departure",
    Flights\[Cancelled] = 1
)
```

</details>

<details>
<summary>Diverted Arrivals</summary>

```dax
Diverted Arrivals =
CALCULATE(
    \[Total Records],
    Flights\[Flight\_Direction] = "Arrival",
    Flights\[Cancelled] = 0,
    Flights\[Diverted] = 1
)
```

</details>

<details>
<summary>Arrival Cancellation Rate</summary>

```dax
Arrival Cancellation Rate =
DIVIDE(
    CALCULATE(
        COUNTROWS(Flights),
        Flights\[Flight\_Direction] = "Arrival",
        Flights\[Cancelled] = 1
    ),
    CALCULATE(
        COUNTROWS(Flights),
        Flights\[Flight\_Direction] = "Arrival"
    )
)
```

</details>

<details>
<summary>Departure Cancellation Rate</summary>

```dax
Departure Cancellation Rate =
DIVIDE(
    CALCULATE(
        COUNTROWS(Flights),
        Flights\[Flight\_Direction] = "Departure",
        Flights\[Cancelled] = 1
    ),
    CALCULATE(
        COUNTROWS(Flights),
        Flights\[Flight\_Direction] = "Departure"
    )
)
```

</details>

<details>
<summary>Overall Cancellation Rate</summary>

```dax
Overall Cancellation Rate =
DIVIDE(
    CALCULATE(
        COUNTROWS(Flights),
        Flights\[Cancelled] = 1
    ),
    COUNTROWS(Flights)
)
```

</details>

<details>
<summary>Arrival Diversion Rate</summary>

```dax
Arrival Diversion Rate =
DIVIDE(
    CALCULATE(
        COUNTROWS(Flights),
        Flights\[Flight\_Direction] = "Arrival",
        Flights\[Cancelled] = 0,
        Flights\[Diverted] = 1
    ),
    CALCULATE(
        COUNTROWS(Flights),
        Flights\[Flight\_Direction] = "Arrival",
        Flights\[Cancelled] = 0
    )
)
```

</details>

## Monthly comparisons

These measures identify the months at the extremes of each metric.

<details>
<summary>Best Arrival OTP Month</summary>

```dax
Best Arrival OTP Month =
VAR MonthlyResults =
    ADDCOLUMNS(
        ALL(Calendar\[Month Year]),
        "MonthlyOTP",
        CALCULATE(\[Arrival On-Time %])
    )
VAR BestMonth =
    TOPN(
        1,
        MonthlyResults,
        \[MonthlyOTP], DESC,
        Calendar\[Month Year], ASC
    )
RETURN
    CONCATENATEX(
        BestMonth,
        Calendar\[Month Year],
        ", "
    )
```

</details>

<details>
<summary>Worst Arrival OTP Month</summary>

```dax
Worst Arrival OTP Month =
VAR MonthlyResults =
    ADDCOLUMNS(
        ALL(Calendar\[Month Year]),
        "MonthlyOTP",
        CALCULATE(\[Arrival On-Time %])
    )
VAR WorstMonth =
    TOPN(
        1,
        MonthlyResults,
        \[MonthlyOTP], ASC,
        Calendar\[Month Year], ASC
    )
RETURN
    CONCATENATEX(
        WorstMonth,
        Calendar\[Month Year],
        ", "
    )
```

</details>

<details>
<summary>Highest Average Arrival Delay Month</summary>

```dax
Highest Average Arrival Delay Month =
VAR MonthlyResults =
    ADDCOLUMNS(
        ALL(Calendar\[Month Year]),
        "MonthlyDelay",
        CALCULATE(\[Average Arrival Delay])
    )
VAR WorstMonth =
    TOPN(
        1,
        MonthlyResults,
        \[MonthlyDelay], DESC,
        Calendar\[Month Year], ASC
    )
RETURN
    CONCATENATEX(
        WorstMonth,
        Calendar\[Month Year],
        ", "
    )
```

</details>

<details>
<summary>Highest Cancellation Rate Month</summary>

```dax
Highest Cancellation Rate Month =
VAR MonthlyResults =
    ADDCOLUMNS(
        ALL(Calendar\[Month Year]),
        "MonthlyCancellation",
        CALCULATE(\[Overall Cancellation Rate])
    )
VAR WorstMonth =
    TOPN(
        1,
        MonthlyResults,
        \[MonthlyCancellation], DESC,
        Calendar\[Month Year], ASC
    )
RETURN
    CONCATENATEX(
        WorstMonth,
        Calendar\[Month Year],
        ", "
    )
```

</details>

## Delay and recovery

Start with the late departures from inbound origins and count how many recovered before arriving at CLT.

<details>
<summary>Late Departing Inbound Flights</summary>

```dax
Late Departing Inbound Flights =
CALCULATE(
    COUNTROWS(Flights),
    Flights\[Flight\_Direction] = "Arrival",
    Flights\[Cancelled] == 0,
    Flights\[Diverted] == 0,
    Flights\[DepDel15] == 1,
    NOT(ISBLANK(Flights\[ArrDel15]))
)
```

</details>

<details>
<summary>Recovered Inbound Flights</summary>

```dax
Recovered Inbound Flights =
CALCULATE(
    COUNTROWS(Flights),
    Flights\[Flight\_Direction] = "Arrival",
    Flights\[Cancelled] == 0,
    Flights\[Diverted] == 0,
    Flights\[DepDel15] == 1,
    Flights\[ArrDel15] == 0
)
```

</details>

<details>
<summary>Late Arrival Recovery Rate</summary>

```dax
Late Arrival Recovery Rate =
DIVIDE(
    \[Recovered Inbound Flights],
    \[Late Departing Inbound Flights]
)
```

</details>

<details>
<summary>Average Taxi In</summary>

```dax
Average Taxi In =
CALCULATE(
    AVERAGE(Flights\[TaxiIn]),
    Flights\[Flight\_Direction] = "Arrival",
    Flights\[Cancelled] == 0,
    Flights\[Diverted] == 0
)
```

</details>

<details>
<summary>Average Taxi Out</summary>

```dax
Average Taxi Out =
CALCULATE(
    AVERAGE(Flights\[TaxiOut]),
    Flights\[Flight\_Direction] = "Departure",
    Flights\[Cancelled] == 0,
    Flights\[Diverted] == 0
)
```

</details>

<details>
<summary>Total Arrival Delay Minutes</summary>

```dax
Total Arrival Delay Minutes =
CALCULATE(
    SUM(Flights\[ArrDelayMinutes]),
    Flights\[Flight\_Direction] = "Arrival",
    Flights\[Cancelled] = 0,
    Flights\[Diverted] = 0
)
```

</details>

<details>
<summary>Total Arrival Delay Hours</summary>

```dax
Total Arrival Delay Hours =
DIVIDE(
    \[Total Arrival Delay Minutes],
    60
)
```

</details>

<details>
<summary>Delay Minutes per 100 Arrivals</summary>

```dax
Delay Minutes per 100 Arrivals =
DIVIDE(
    \[Total Arrival Delay Minutes],
    \[Eligible Arrivals]
) \* 100
```

</details>

<details>
<summary>Carrier Delay Minutes</summary>

```dax
Carrier Delay Minutes =
CALCULATE(
    SUM(Flights\[CarrierDelay]),
    Flights\[Flight\_Direction] = "Arrival",
    Flights\[Cancelled] = 0,
    Flights\[Diverted] = 0
)
```

</details>

<details>
<summary>Late Aircraft Delay Minutes</summary>

```dax
Late Aircraft Delay Minutes =
CALCULATE(
    SUM(Flights\[LateAircraftDelay]),
    Flights\[Flight\_Direction] = "Arrival",
    Flights\[Cancelled] = 0,
    Flights\[Diverted] = 0
)
```

</details>

<details>
<summary>Late Aircraft Delay per 100 Arrivals</summary>

```dax
Late Aircraft Delay per 100 Arrivals =
DIVIDE(
    \[Late Aircraft Delay Minutes],
    \[Eligible Arrivals]
) \* 100
```

</details>

<details>
<summary>NAS Delay Minutes</summary>

```dax
NAS Delay Minutes =
CALCULATE(
    SUM(Flights\[NASDelay]),
    Flights\[Flight\_Direction] = "Arrival",
    Flights\[Cancelled] = 0,
    Flights\[Diverted] = 0
)
```

</details>

<details>
<summary>Security Delay Minutes</summary>

```dax
Security Delay Minutes =
CALCULATE(
    SUM(Flights\[SecurityDelay]),
    Flights\[Flight\_Direction] = "Arrival",
    Flights\[Cancelled] = 0,
    Flights\[Diverted] = 0
)
```

</details>

<details>
<summary>Weather Delay Minutes</summary>

```dax
Weather Delay Minutes =
CALCULATE(
    SUM(Flights\[WeatherDelay]),
    Flights\[Flight\_Direction] = "Arrival",
    Flights\[Cancelled] = 0,
    Flights\[Diverted] = 0
)
```

</details>

## Route scenarios

The target comes from a disconnected slicer. Compare the full scenario with improvements limited to the ten largest opportunities.

<details>
<summary>Arrival OTP Target Value</summary>

```dax
Arrival OTP Target Value =
SELECTEDVALUE('Arrival OTP Target'\[Arrival OTP Target], 0.85)
```

</details>

<details>
<summary>Route OTP Gap pp</summary>

```dax
Route OTP Gap pp =
IF(
    \[Eligible Arrivals] > 0,
    MAX(
        0,
        \[Arrival OTP Target Value]
            - \[Arrival On-Time %]
    ) \* 100
)
```

</details>

<details>
<summary>Routes Below Target</summary>

```dax
Routes Below Target =
COUNTROWS(
    FILTER(
        VALUES(Flights\[Connected Airport]),
        \[Eligible Arrivals] > 0
            \&\& \[Arrival On-Time %]
                < \[Arrival OTP Target Value]
    )
)
```

</details>

<details>
<summary>Potentially Avoided Late Arrivals</summary>

```dax
Potentially Avoided Late Arrivals =
SUMX(
    VALUES(Flights\[Connected Airport]),
    VAR FlightVolume = \[Eligible Arrivals]
    VAR CurrentLate = \[Late Arrival Flights]
    VAR TargetOTP = \[Arrival OTP Target Value]
    VAR TargetLate =
        FlightVolume \* (1 - TargetOTP)
    RETURN
        MAX(0, CurrentLate - TargetLate)
)
```

</details>

<details>
<summary>Potential Late Arrival Reduction %</summary>

```dax
Potential Late Arrival Reduction % =
DIVIDE(
    \[Potentially Avoided Late Arrivals],
    \[Late Arrival Flights]
)
```

</details>

<details>
<summary>Potential OTP Improvement pp</summary>

```dax
Potential OTP Improvement pp =
(
    \[Scenario Arrival OTP]
        - \[Arrival On-Time %]
) \* 100
```

</details>

<details>
<summary>Scenario Late Arrivals</summary>

```dax
Scenario Late Arrivals =
\[Late Arrival Flights]
    - \[Potentially Avoided Late Arrivals]
```

</details>

<details>
<summary>Scenario Arrival OTP</summary>

```dax
Scenario Arrival OTP =
VAR RemainingLateFlights =
    \[Late Arrival Flights]
        - \[Potentially Avoided Late Arrivals]
RETURN
    DIVIDE(
        \[Eligible Arrivals] - RemainingLateFlights,
        \[Eligible Arrivals]
    )
```

</details>

<details>
<summary>Top 10 Route Improvement Potential</summary>

```dax
Top 10 Route Improvement Potential =
VAR TopRoutes =
    TOPN(
        10,
        FILTER(
            VALUES(Flights\[Connected Airport]),
            \[Eligible Arrivals] > 0
        ),
        \[Potentially Avoided Late Arrivals], DESC,
        Flights\[Connected Airport], ASC
    )
RETURN
    SUMX(
        TopRoutes,
        \[Potentially Avoided Late Arrivals]
    )
```

</details>

<details>
<summary>Top 10 Scenario OTP</summary>

```dax
Top 10 Scenario OTP =
DIVIDE(
    \[Eligible Arrivals]
        - \[Late Arrival Flights]
        + \[Top 10 Route Improvement Potential],
    \[Eligible Arrivals]
)
```

</details>

## Network concentration

Read carrier shares alongside the number of connections served by a single reporting carrier.

<details>
<summary>Connected Airports</summary>

```dax
Connected Airports =
CALCULATE(
    DISTINCTCOUNTNOBLANK(Flights\[Connected Airport]),
    Flights\[Cancelled] == 0,
    Flights\[Diverted] == 0
)
```

</details>

<details>
<summary>Reporting Carrier Count</summary>

```dax
Reporting Carrier Count =
DISTINCTCOUNTNOBLANK(
    Flights\[Reporting\_Airline]
)
```

</details>

<details>
<summary>Carrier Flight Share</summary>

```dax
Carrier Flight Share =
DIVIDE(
    \[Total Records],
    CALCULATE(
        \[Total Records],
        REMOVEFILTERS(
            Flights\[Reporting\_Airline]
        )
    )
)
```

</details>

<details>
<summary>Connection Flight Share</summary>

```dax
Connection Flight Share =
DIVIDE(
    \[Total Records],
    CALCULATE(
        \[Total Records],
        REMOVEFILTERS(
            Flights\[Connected Airport]
        )
    )
)
```

</details>

<details>
<summary>Dominant Reporting Carrier</summary>

```dax
Dominant Reporting Carrier =
VAR CarrierSummary =
    ADDCOLUMNS(
        FILTER(
            ALL(Flights\[Reporting\_Airline]),
            NOT ISBLANK(
                Flights\[Reporting\_Airline]
            )
        ),
        "@FlightCount",
        CALCULATE(\[Total Records])
    )

VAR TopCarrier =
    TOPN(
        1,
        FILTER(
            CarrierSummary,
            \[@FlightCount] > 0
        ),
        \[@FlightCount], DESC,
        Flights\[Reporting\_Airline], ASC
    )

RETURN
    CONCATENATEX(
        TopCarrier,
        Flights\[Reporting\_Airline],
        ", "
    )
```

</details>

<details>
<summary>Dominant Carrier Share</summary>

```dax
Dominant Carrier Share =
\[Largest Carrier Share]
```

</details>

<details>
<summary>Largest Carrier Share</summary>

```dax
Largest Carrier Share =
VAR CarrierSummary =
    ADDCOLUMNS(
        FILTER(
            ALL(Flights\[Reporting\_Airline]),
            NOT ISBLANK(
                Flights\[Reporting\_Airline]
            )
        ),
        "@FlightCount",
        CALCULATE(\[Total Records])
    )

VAR LargestCarrierFlights =
    MAXX(
        CarrierSummary,
        \[@FlightCount]
    )

VAR AllCarrierFlights =
    CALCULATE(
        \[Total Records],
        REMOVEFILTERS(
            Flights\[Reporting\_Airline]
        )
    )

RETURN
    DIVIDE(
        LargestCarrierFlights,
        AllCarrierFlights
    )
```

</details>

<details>
<summary>Top 2 Carrier Share</summary>

```dax
Top 2 Carrier Share =
VAR CarrierSummary =
    ADDCOLUMNS(
        FILTER(
            ALL(Flights\[Reporting\_Airline]),
            NOT ISBLANK(
                Flights\[Reporting\_Airline]
            )
        ),
        "@FlightCount",
        CALCULATE(\[Total Records])
    )

VAR TopTwoCarriers =
    TOPN(
        2,
        CarrierSummary,
        \[@FlightCount], DESC,
        Flights\[Reporting\_Airline], ASC
    )

VAR TopTwoFlights =
    SUMX(
        TopTwoCarriers,
        \[@FlightCount]
    )

VAR AllCarrierFlights =
    CALCULATE(
        \[Total Records],
        REMOVEFILTERS(
            Flights\[Reporting\_Airline]
        )
    )

RETURN
    DIVIDE(
        TopTwoFlights,
        AllCarrierFlights
    )
```

</details>

<details>
<summary>Single-Carrier Connections</summary>

```dax
Single-Carrier Connections =
VAR ConnectionSummary =
    ADDCOLUMNS(
        FILTER(
            VALUES(Flights\[Connected Airport]),
            NOT ISBLANK(
                Flights\[Connected Airport]
            )
        ),
        "@CarrierCount",
        CALCULATE(\[Reporting Carrier Count])
    )

RETURN
    COUNTROWS(
        FILTER(
            ConnectionSummary,
            \[@CarrierCount] = 1
        )
    ) + 0
```

</details>

<details>
<summary>Single-Carrier Connection %</summary>

```dax
Single-Carrier Connection % =
DIVIDE(
    \[Single-Carrier Connections],
    DISTINCTCOUNTNOBLANK(
        Flights\[Connected Airport]
    )
)
```

</details>

<details>
<summary>Single-Carrier Connection Flights</summary>

```dax
Single-Carrier Connection Flights =
VAR SingleCarrierAirports =
    FILTER(
        VALUES(Flights\[Connected Airport]),
        NOT ISBLANK(Flights\[Connected Airport])
            \&\& CALCULATE(\[Reporting Carrier Count]) = 1
    )

RETURN
    SUMX(
        SingleCarrierAirports,
        CALCULATE(\[Total Records])
    )
```

</details>

<details>
<summary>Single-Carrier Flight Share</summary>

```dax
Single-Carrier Flight Share =
DIVIDE(
    \[Single-Carrier Connection Flights],
    \[Total Records]
)
```

</details>

<details>
<summary>Top 10 Connection Share</summary>

```dax
Top 10 Connection Share =
VAR ConnectionSummary =
    ADDCOLUMNS(
        FILTER(
            ALL(Flights\[Connected Airport]),
            NOT ISBLANK(
                Flights\[Connected Airport]
            )
        ),
        "@FlightCount",
        CALCULATE(\[Total Records])
    )

VAR TopConnections =
    TOPN(
        10,
        ConnectionSummary,
        \[@FlightCount], DESC,
        Flights\[Connected Airport], ASC
    )

VAR TopConnectionFlights =
    SUMX(
        TopConnections,
        \[@FlightCount]
    )

RETURN
    DIVIDE(
        TopConnectionFlights,
        CALCULATE(
            \[Total Records],
            REMOVEFILTERS(
                Flights\[Connected Airport]
            )
        )
    )
```

</details>

