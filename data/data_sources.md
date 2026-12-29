# Data sources and monthly checks

The U.S. Bureau of Transportation Statistics publishes [Reporting Carrier On-Time Performance](https://www.transtats.bts.gov/TableInfo.asp?QO_fu146_anzr=b0-gvzr&gnoyr_VQ=FGJ). This project uses the January–December 2025 domestic nonstop records for reporting carriers.

Each link downloads a national ZIP archive. The counts below are the expected rows after filtering to `Origin = "CLT" OR Dest = "CLT"`.

|Month|Source archive|CLT records|
|-|-|-:|
|January|[BTS ZIP](https://transtats.bts.gov/PREZIP/On_Time_Reporting_Carrier_On_Time_Performance_1987_present_2025_1.zip)|33,760|
|February|[BTS ZIP](https://transtats.bts.gov/PREZIP/On_Time_Reporting_Carrier_On_Time_Performance_1987_present_2025_2.zip)|31,213|
|March|[BTS ZIP](https://transtats.bts.gov/PREZIP/On_Time_Reporting_Carrier_On_Time_Performance_1987_present_2025_3.zip)|35,849|
|April|[BTS ZIP](https://transtats.bts.gov/PREZIP/On_Time_Reporting_Carrier_On_Time_Performance_1987_present_2025_4.zip)|34,448|
|May|[BTS ZIP](https://transtats.bts.gov/PREZIP/On_Time_Reporting_Carrier_On_Time_Performance_1987_present_2025_5.zip)|35,867|
|June|[BTS ZIP](https://transtats.bts.gov/PREZIP/On_Time_Reporting_Carrier_On_Time_Performance_1987_present_2025_6.zip)|32,802|
|July|[BTS ZIP](https://transtats.bts.gov/PREZIP/On_Time_Reporting_Carrier_On_Time_Performance_1987_present_2025_7.zip)|32,894|
|August|[BTS ZIP](https://transtats.bts.gov/PREZIP/On_Time_Reporting_Carrier_On_Time_Performance_1987_present_2025_8.zip)|31,259|
|September|[BTS ZIP](https://transtats.bts.gov/PREZIP/On_Time_Reporting_Carrier_On_Time_Performance_1987_present_2025_9.zip)|30,396|
|October|[BTS ZIP](https://transtats.bts.gov/PREZIP/On_Time_Reporting_Carrier_On_Time_Performance_1987_present_2025_10.zip)|32,539|
|November|[BTS ZIP](https://transtats.bts.gov/PREZIP/On_Time_Reporting_Carrier_On_Time_Performance_1987_present_2025_11.zip)|29,882|
|December|[BTS ZIP](https://transtats.bts.gov/PREZIP/On_Time_Reporting_Carrier_On_Time_Performance_1987_present_2025_12.zip)|29,944|
|**2025**|**12 files**|**390,853**|

## Reproducing the import

1. Extract one CSV per month into a dedicated local folder. Keep ZIPs, backups and unrelated files outside it.
2. To refresh a copy of the Power BI model, open **Transform data** and check the folder source in both **Flights** and **Sample File**. Point both to that same folder.
3. Apply the changes and check the monthly counts above. If a month appears twice, check for duplicate CSVs in the folder and its subfolders.

The repository links to the original public files to avoid duplicating the national dataset.

