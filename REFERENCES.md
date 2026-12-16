# Data Sources and Airport References

## Primary data source

The flight statistics analyzed in this project come from the **U.S. Department of Transportation, Bureau of Transportation Statistics (BTS), Airline On-Time Statistics and Delay Causes** dataset. Reporting airlines submit operational information to BTS, which publishes the data.

**Dataset citation**

Bureau of Transportation Statistics. (n.d.). *Airline On-Time Statistics and Delay Causes* [Data set; January 2023–December 2025 extract]. U.S. Department of Transportation. Retrieved December 10, 2026, from [BTS TranStats](https://www.transtats.bts.gov/OT_Delay/ot_delaycause1.asp).

**Definitions and reporting guidance**

Bureau of Transportation Statistics. (n.d.). *Understanding the Reporting of Causes of Flight Delays and Cancellations*. U.S. Department of Transportation. [Official reporting guidance](https://www.bts.gov/topics/airlines-and-airports/understanding-reporting-causes-flight-delays-and-cancellations).

## Original snapshot used in the project

| Item | Documented value |
|---|---|
| Project CSV filename | `BTS_delay_causes_2023_2025.csv` |
| Time coverage | January 2023 through December 2025 |
| Download date | December 10, 2026 |
| Original dimensions | 67,917 records and 21 columns |
| Observational unit | One operating-carrier code at one airport during one month |
| Source preservation | Complete original records retained before airport selection and cleaning |

Original CSV SHA-256 checksum:

```text
18a896286a3e141dc7d09a0bea160517c1b27a196cff5233fe20edc5453ff6fe
```

This documents the original snapshot used for the report. Project filtering, missing-value handling, percentages, and visualizations are analysis steps performed in the notebook.

## Airports represented

The following airports are the locations studied in the project. Their official websites provide airport names and institutional context; the flight statistics are credited to BTS and its reporting airlines.

| Code | Airport | Official reference |
|---|---|---|
| **IND** | Indianapolis International Airport | [Indianapolis Airport Authority](https://www.ind.com/) |
| **CMH** | John Glenn Columbus International Airport | [Fly Columbus](https://flycolumbus.com/) |
| **CVG** | Cincinnati/Northern Kentucky International Airport | [CVG Airport](https://www.cvgairport.com/directions-and-traffic/) |
| **SDF** | Louisville Muhammad Ali International Airport | [Fly Louisville](https://www.flylouisville.com/corporate/louisville-muhammad-ali-international-airport-sdf/) |
| **PIT** | Pittsburgh International Airport | [Fly Pittsburgh](https://flypittsburgh.com/) |
| **MCI** | Kansas City International Airport | [FlyKC](https://flykc.com/) |

## Scope of the comparison

The report compares late-arrival percentages, cancellation percentages, monthly patterns, and reported delay minutes per late arrival. The airports have different carriers, routes, and operating conditions. The analysis describes reported outcomes rather than controlled differences in airport management or individual passenger experiences.

Reference page prepared December 16, 2026.
