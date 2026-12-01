# Datascience Final - Group 10

## Members
1. Justin Andreoli - Group Leader (@JAndreoli04)
2. Daniel Everman (@EvermanD)
3. Paul Conner (@paullert)

## Dataset
Bureau of Transportation - Airline Delays

[https://www.transtats.bts.gov/ot_delay/OT_DelayCause1.asp?20=E](https://www.transtats.bts.gov/ot_delay/OT_DelayCause1.asp?20=E)

Specific Dataset: January 2025 - December 2025

[Airline_Delay_Cause_2025.csv](Airline_Delay_Cause_2025.csv)

### Default Dataset Columns
| CSV/DF Column         | Explanation                                                                                                                   | Examples                                         |
|:----------------------|:------------------------------------------------------------------------------------------------------------------------------|:-------------------------------------------------|
| `year`, `month`       | Calendar year and numeric month (`1`–`12`) of the record.                                                                     | `2025`, `11`                                     |
| `carrier`             | Two-letter IATA/DOT reporting airline code.                                                                                   | `AA`, `DL`, `UA`, `WN`                           |
| `carrier_name`        | Full legal or operating name of the airline.                                                                                  | `Delta Air Lines Inc.`                           |
| `airport`             | Three-letter IATA arrival airport code.                                                                                       | `SFO`, `JFK`, `ORD`                              |
| `airport_name`        | City, state, and official name of the arrival airport.                                                                        | `San Francisco, CA: San Francisco International` |
| `arr_flights`         | Total scheduled arriving flights for that carrier, airport, and month.                                                        | `1450`                                           |
| `arr_del15`           | Total flights arriving **15 or more minutes** late (officially delayed).                                                      | `312`                                            |
| `carrier_ct`          | Count of delayed flights attributed to airline control (e.g., maintenance, crew). *Prorated decimals possible.*               | `85.42`                                          |
| `weather_ct`          | Count of delayed flights attributed to extreme weather. *Prorated decimals possible.*                                         | `12.15`                                          |
| `nas_ct`              | Count of delayed flights attributed to the National Aviation System (ATC, volume, airport ops). *Prorated decimals possible.* | `110.80`                                         |
| `security_ct`         | Count of delayed flights attributed to security breaches or terminal evacuations. *Prorated decimals possible.*               | `0.50`                                           |
| `late_aircraft_ct`    | Count of delayed flights caused by the previous flight on the same plane arriving late. *Prorated decimals possible.*         | `103.13`                                         |
| `arr_cancelled`       | Total scheduled flights that were cancelled.                                                                                  | `18`                                             |
| `arr_diverted`        | Total flights diverted to a different airport.                                                                                | `3`                                              |
| `arr_delay`           | Total arrival delay in **minutes** summed across all delayed (`15+` min) flights.                                             | `18450`                                          |
| `carrier_delay`       | Total delay **minutes** attributed to air carrier causes.                                                                     | `5120`                                           |
| `weather_delay`       | Total delay **minutes** attributed to extreme weather.                                                                        | `980`                                            |
| `nas_delay`           | Total delay **minutes** attributed to National Aviation System causes.                                                        | `4890`                                           |
| `security_delay`      | Total delay **minutes** attributed to security causes.                                                                        | `25`                                             |
| `late_aircraft_delay` | Total delay **minutes** attributed to late-arriving aircraft.                                                                 | `7435`                                           |
