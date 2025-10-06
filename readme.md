# NYC Taxi Trip Data Analysis

> The dataset used is `trip_data_12.csv`(`https://clarksonmsda.org/datafiles/taxi_trips/trip_data_12.csv.zip`)



This project analyzes a large dataset of NYC taxi trip records. The analysis includes data cleaning, filtering, distance computation, and geographic visualization.
Each section below answers a specific analytical question using Python, `csv`, and `matplotlib`.

---

## 1. Datetime Range and Total Rows

The dataset includes taxi trips recorded between:

- **Minimum Datetime:** `2013-12-01 00:00:00`  
- **Maximum Datetime:** `2014-01-03 16:31:27`  
- **Total rows:** 13,971,118  

Datetime fields (`pickup_datetime`, `dropoff_datetime`) were parsed into Python `datetime` objects for accurate range calculations. Length of the dataset was used to determine the number of rows.

---

## 2. Field Names and Descriptions

Each row in the dataset represents one taxi trip, with the following fields:

| Field | Description |
|-------|-------------|
| **medallion** | Unique identifier for each taxi. Some medallions appear with multiple hack_license. |
| **hack_license** | Unique driver ID associated with a medallion. |
| **vendor_id** | Taxi company identifier (`VTS` or `CMT`). |
| **rate_code** | Integer representing fare type or trip category. |
| **store_and_fwd_flag** | ‘Y’ if the trip was stored and forwarded later; ‘N’ otherwise. There were empty values.|
| **pickup_datetime** | Date and time of passenger pickup. |
| **dropoff_datetime** | Date and time of passenger dropoff. |
| **passenger_count** | Number of passengers during the trip. |
| **trip_time_in_secs** | Duration of the trip in seconds. |
| **trip_distance** | Distance of the trip in miles. |
| **pickup_longitude** | Longitude coordinate of the pickup point. |
| **pickup_latitude** | Latitude coordinate of the pickup point. |
| **dropoff_longitude** | Longitude coordinate of the dropoff point. |
| **dropoff_latitude** | Latitude coordinate of the dropoff point. |

---

## 3. Sample Data (One Trip Example)

After loading the CSV file, a specific row was selected to illustrate the values for each field. The indexed row used was trip_data[1]. This provides a concrete example of what each field contains:

| Field | Sample Value |
|-------|--------------|
| medallion | `5455D5FF2BD94D10B304A15D4B7F2735` |
| hack_license | `177B80B867CEC990DA166BA1D0FCAF82` |
| vendor_id | `VTS` |
| rate_code | `1` |
| store_and_fwd_flag | `N` |
| pickup_datetime | `2013-12-01 00:40:00` |
| dropoff_datetime | `2013-12-01 00:48:00` |
| passenger_count | `6` |
| trip_time_in_secs | `480` |
| trip_distance | `3.20` |
| pickup_longitude | `-73.939674` |
| pickup_latitude | `40.726154` |
| dropoff_longitude | `-73.98558` |
| dropoff_latitude | `40.718075` |

---

## 4. MySQL Data Types and Lengths

In order to get the rough estimates of the length of the characters and datatypes, I used a sample data and length of each column value.

| Field | Suggested MySQL Type |
|-------|---------------------|
| medallion | `VARCHAR(40)` |
| hack_license | `VARCHAR(40)` |
| vendor_id | `VARCHAR(3)` |
| rate_code | `TINYINT` |
| store_and_fwd_flag | `CHAR(1)` |
| pickup_datetime | `DATETIME` |
| dropoff_datetime | `DATETIME` |
| passenger_count | `TINYINT` |
| trip_time_in_secs | `INT` |
| trip_distance | `DECIMAL(5,2)` |
| pickup_longitude | `DECIMAL(9,6)` |
| pickup_latitude | `DECIMAL(9,6)` |
| dropoff_longitude | `DECIMAL(9,6)` |
| dropoff_latitude | `DECIMAL(9,6)` |

---

## 5. Geographic Range

**Before filtering:**

- Longitude: `min ≈ -119.17456`, `max ≈ 160.84689`  
- Latitude: `min ≈ -72.985649`, `max ≈ 82.512802`  

> The coordinates are unrealistic taxi trip ranges. To better understand the distribution, I plotted all pickup and dropoff points using a scatter plot. Most points were concentrated within NYC, so I chose the bounding coordinates based on this cluster to filter out outliers and focus on trips within the city.

*Figure 1 : Scatter plot of all trip locations before filtering.*
![NYC Trip Locations Before Filtering](Images/scatterplot.png)

**Filtered NYC area:**

- Longitude: `-74.05` to `-73.70`  
- Latitude: `40.55` to `40.92`  

*Figure 2 : Map of NYC ride bound of coordinates after filtering.*
![NYC Trip Locations After Filtering](Images/MapAfterFiltering.png)

---

## Methods & Data Cleaning

Preprocessing steps the dataset underwent to ensure accuracy and consistency:

1. **Handling Missing or Invalid Values**
   - Rows with any empty or `None` values were removed.
2. **Filtering Geographic Outliers**
   - Pickup and dropoff coordinates were filtered to approximate **NYC boundaries**:
     - Longitude: `-74.05` to `-73.70`
     - Latitude: `40.55` to `40.92`
   - Trips outside these boundaries were discarded to focus only on realistic city trips.
3. **Trip Distance Validation**
   - Trips with `trip_distance <= 0` or `trip_distance > 50` miles were removed.  
     > NYC trips rarely exceed 50 miles; this prevents skew from erroneous entries.
4. **Passenger Count Cleaning**
   - There were trips with Zero counts of passenger in `passenger_count`, those were removed.
5. **Sampling for Efficiency**
   - For the last task a reduced dataset was created by selecting **every 1,000th row**, preserving trends while allowing faster computation.

---

## 6. Average Trip Distance (Using Haversine Formula)

The **Haversine formula** was used to compute spherical distances between pickup and dropoff points.  
- **Number of trips (after filtering):** 6,732,057  
- **Average trip distance:** 2.07 miles  

*Figure 3 : Distribution of Trip Distances.*

![Trip Distribution](Images/TripDistribution.png)

> The histogram of trip distances shows that the majority of NYC taxi trips are short, typically under 3 miles. The distribution is highly right-skewed, indicating many short urban trips. This graph indicates that taxis are often used for short commutes rather than long journeys.
---

## 7. Distinct Values
To find the number of unique values for each field, a loop was used over all rows in the filtered dataset, and a Set() was used to store distinct values.

| Field | Distinct Count |
|-------|----------------|
| medallion | 6,423 |
| hack_license | 17,417 |
| vendor_id | 1 (`VTS`) |
| rate_code | 12 |
| store_and_fwd_flag | 2 (`Y`, `N`) |
| pickup_datetime | 2,267,169 |
| dropoff_datetime | 2,269,278 |
| passenger_count | 9 |
| trip_time_in_secs | 7,115 |
| trip_distance | 449 |
| pickup_longitude | 29,635 |
| pickup_latitude | 55,734 |
| dropoff_longitude | 39,572 |
| dropoff_latitude | 77,708 |

---

## 8. Numeric Field Ranges
To find the minimum and maximum values of numeric fields (like trip_distance, trip_time_in_secs, passenger_count, rate_code), we used a loop over the filtered dataset and converted string values to floats.

| Field | Min | Max |
|-------|-----|-----|
| rate_code | 0 | 210 |
| passenger_count | 0 | 9 |
| trip_time_in_secs | 0 | 9,996 |
| trip_distance | 0 | 50 |

---

## 9. Average Number of Passengers by Hour

To compute the average number of passengers per hour, a function was created that takes the dataset as an argument. The function extracts the hour from each trip’s pickup_datetime and aggregates the total number of passengers and the total number of trips for each hour. The average number of passengers is then calculated by dividing the total passengers by the number of trips for each hour.  
> Outliers capped between 1–6 passengers.  

---

## 10. Sampling the Dataset

A reduced CSV, `sampled_trip_data_1000.csv`, was created containing every **1000th row**. This allows faster analysis without losing overall trends.

---

## 11. Full vs Sampled Dataset Comparison

Same function was called here but only the sampled data was passed in the argument. 

*Figure 4 : Full Dataset average passenger count vs Sampled Dataset.*
<p align="center">
  <img src="Images/avgPassenger.png" alt="Full Dataset" width="45%"/>
  <img src="Images/AvgPassengerSampled.png" alt="Sampled Dataset" width="45%"/>
</p>

**Analysis:**  
- The sampled dataset preserves the overall hourly trend, including the peak at 16:00 seen in both graphs.
- Some deviations are noticeable between 3:00 and 14:00 due to reduced sample size.
- The average number of passengers increased slightly.

---

