# Assignment 4

## Dataset
The datasets we used are a combination of two publicly available datasets from the City of Chicago’s open data portal:

https://data.cityofchicago.org/Transportation/Traffic-Crashes-Vehicles/68nd-jvt3

https://data.cityofchicago.org/Transportation/Traffic-Crashes-Crashes/85ca-t3if/about_data

By joining these datasets using the common field CRASH_RECORD_ID, we obtained a comprehensive view of traffic crash incidents in Chicago, including both crash-level and vehicle-level information. This merged dataset enables detailed analysis of traffic crash patterns, vehicle involvement, and crash circumstances across the city.

The combined dataset includes the following fields:

*Crash Date:* The timestamp when the crash occurred.

*Unit Type:* Identifies the vehicle unit’s role (e.g., DRIVER or PARKED).

*Make & Model:* The manufacturer and model of the involved vehicle.

*License Plate State:* U.S. state where the license plate was issued.

*Vehicle Year:* Manufacturing year of the vehicle.

*Vehicle Defect:* Indicates any known vehicle defects at the time of the crash.

*Vehicle Type:* The category of the vehicle (e.g., Passenger, Pickup, SUV).

*Vehicle Use:* Specifies if the vehicle was for personal or commercial use.

*Travel Direction:* The compass direction the vehicle was traveling.

*Maneuver:* The driving maneuver being performed during the crash (e.g., STRAIGHT AHEAD, TURNING LEFT).

*Occupant Count:* The number of occupants in the vehicle.

*First Contact Point:* Area of the vehicle that made initial contact in the crash.

*Latitude & Longitude:* Geographic coordinates of the crash location.

This dataset enables multifaceted exploration into the spatial and temporal patterns of traffic crashes. Key analytical areas include crash hotspots, vehicle types most involved in crashes, common crash maneuvers, and trends in crash severity.

The insights generated from this data can aid in improving road safety, informing urban planning decisions, and developing predictive models for crash risk management. Policymakers, urban planners, transportation analysts, and public safety officials can greatly benefit from the results of this analysis.

## Key Questions

- Which vehicle types are most frequently involved in crashes?
- How does crash frequency change across months and seasons?
- What is the distribution of travel directions at the time of crashes?
- How does the number of crashes vary by driving maneuver and month, year over year?
- How have crash counts trended over the years, broken down by vehicle type?
- How do crash counts change over time within specific ZIP codes in Chicago?
- Where are traffic crashes geographically concentrated across the city?
- Which combinations of vehicle type and driving maneuver are most associated with crashes?

## Initial Findings

- Passenger vehicles are the primary contributors to crashes.
- Crash counts peaked around 2018–2019 and vary seasonally.
- Northbound and eastbound travel directions see more crashes.
- Straight and turning maneuvers are the riskiest.
- Some ZIP codes consistently experience higher crash counts.
- Crashes are geographically clustered.

## Data transformations and encodings

### Data Transformation and Encoding Analysis for Chicago Traffic Crash Visualizations

Initial Dataset Integration
- Join Operation: Two datasets from Chicago's open data portal were merged using "CRASH_RECORD_ID" as the common field
- Data Cleaning: Removed incomplete records, corrected geographic coordinates, and standardized categorical values

Temporal Transformations
- Date Extraction: Parsing crash timestamps into temporal components (year, month, season)
- Aggregation by Time Period: Counting crashes by month, year, and season
- Time Series Creation: Structuring data for trend analysis over years

Spatial Transformations
- Coordinate Filtering: Removing outliers or incorrect latitude/longitude values
- Geographic Binning: Possibly aggregating crashes within small geographic areas
- ZIP Code Assignment: Mapping crash coordinates to corresponding ZIP codes for analysis

Categorical Transformations
- Type Grouping: Possibly consolidating detailed vehicle types into broader categories
- Directional Mapping: Converting directional data into standard cardinal directions
- Hierarchical Organization: Creating parent categories for analysis (e.g., grouping months into seasons)


### Visual Encodings
Common Encoding Patterns
- Position: Geographic location (maps), temporal ordering (timelines), categorical arrangement (bar/heatmap)
- Color: Vehicle type, crash count intensity, seasons, cardinal directions
- Size: Crash frequency in various contexts
- Shape: Consistent use of points for spatial data

Specific Encodings: 
Heatmap
- Position X: Month (1-12)
- Position Y: Maneuver type (categorical)
- Color: Crash count (sequential color scale from dark to bright)

Stacked Area Chart
- Position X: Year (2015-2025)
- Position Y: Cumulative crash count
- Color: Vehicle type (categorical)
- Area: Proportional to crash count for each vehicle type

Spatial Visualization
- Position X: Longitude
- Position Y: Latitude
- Color: Uniform red in first version, vehicle type in second version
- Point Opacity: Possibly adjusted to handle overplotting in dense areas

Linked Views (Bar & Donut)
- Bar Chart: Month (x), crash count (y), season (color)
- Donut Chart: Direction (angular position), crash proportion (arc length), direction (color)

Interactive Transformations
- Filtering: Year selection slider implementation
- Brushing: Likely connection between the map and other views
- Hover Details: Dynamic data retrieval based on mouse position
- Coordinated Views: Linked selections affecting multiple visualizations

  
## Challenges faced using Curio
- We are unable to work with the full dataset (1 million+ records) due to frequent crashes in Curio.

- Each time a runtime error occurs, closing the error causes the entire workflow to be deleted automatically. As a result, we are forced to restart the process from scratch every time an error is encountered, leading to loss of progress and inefficiency.

- When exporting the data flow JSON from Curio, an unexpected extra node is sometimes added automatically. This additional node is not part of the original workflow design and can lead to errors when trying to re-import or load the specification.
## Single View
### Single View 1
![image](https://github.com/user-attachments/assets/7da8b14d-c4d4-48ac-9f0f-540d2a03ea50)
![image](https://github.com/user-attachments/assets/996e9ef0-63a4-4187-8a41-50fd6c85b057)

**Description:** This heatmap displays the number of traffic crashes categorized by driving maneuver and month, with a filter by year (2020 and 2024 shown). Each cell in the matrix represents the crash count for a specific driving maneuver during a specific month, with color intensity indicating frequency.

**Attributes Visualised:** 
- **X-axis:** Month (1 to 12)
- **Y-axis:** Maneuver 
- **Color:** Crash Count 

**Interaction Methods:**
- **Hover interaction:** likely shows the exact crash count, maneuver, month 
- **Slider interaction:** allows selecting a different year dynamically

### Single View 2
![image](https://github.com/user-attachments/assets/a36368b7-1f4b-4d48-8b99-9b933abcb3d7)

**Description:** This visualization shows the trend of traffic crashes over the years by vehicle type using a stacked area chart. Each colored area represents a different vehicle type, displaying how crash counts have changed annually from 2015 to 2025 and how much each vehicle type contributes to the total number of crashes.

**Attributes Visualised:**
- X-axis: Year (2015 to 2025)
- Y-axis: Crash count (count of records)
- Color (Legend): Vehicle type (e.g., Passenger, SUV, Pickup, Van, Truck, etc.)
- Area size: Represents the number of crashes per vehicle type each year

**Interaction Methods:**
**Hover interaction**: Tooltip hover to display exact crash counts by year and vehicle type.
### Single View 3
![image](https://github.com/user-attachments/assets/a1b6d8cf-182a-4663-90e7-e7c9d38ccc79)

**Description:** This visualization shows crash trends over time for a selected ZIP code in Chicago using a line chart. The chart displays how the number of crashes has fluctuated monthly across several years for ZIP code. It enables temporal analysis of crash patterns specific to localized geographic areas.

**Attributes Visualised:** 
- X-axis: Month
- Y-axis: Crash Count (number of crashes per month)
- Filter (dropdown)

**Interaction Methods:**
- Dropdown selection: User can change ZIP code to view crash trends for different geographic areas.
- Hover tooltip: Shows exact crash count and date when hovering over a point.

## Linked View
### Linked View 1
![image](https://github.com/user-attachments/assets/4bcf6b67-d481-40ef-bbb3-fa09945b0a2e)

**Description:** This visualization presents linked views of crash data through a bar chart and a donut chart, enabling an integrated analysis of crash frequency by month and travel direction. The bar chart shows the number of crashes per month, color-coded by season, revealing seasonal trends in crash frequency, while the donut chart displays the distribution of crashes across different travel directions (e.g., North, East, West). Interactivity between the charts allows users to filter or highlight corresponding data by selecting specific months or seasons, providing a cohesive view of when crashes occur and in which directions they are most common.

**Attributes Visualised:**
**Bar Chart:**
- X-axis: Month
- Y-axis: Crash Frequency (number of crashes per month)
- Color(bars): Season (Fall, Spring, Summer, Winter)
**Donut Chart:**
- Category (slices): Travel Direction (N, NE, E, NW, SE, SW, UNKNOWN, W)
- Slice size: Proportion of crashes for each travel direction
  
**Interaction Methods:**
**Hover Interaction**: Tooltip hover shows exact crash count or percentage when hovering over bars or slices.

**Inference:**
- Crash frequency is highest between August and October (early fall), with a peak in October and crash counts are lower in winter months (January–March).
- The most common travel directions involved in crashes are N (North) and E (East), together accounting for a large portion of crashes.
- Fewer crashes occur in diagonal directions (NE, NW, SE, SW), and a small portion remains unknown direction.

### Linked View 2
![image](https://github.com/user-attachments/assets/dc3cd52d-de16-4df8-9afc-dadd49c61613)

**Description:** This dashboard visualisation provides a comprehensive, multi-faceted view of traffic crashes in Chicago through five interconnected visualizations. It includes a scatterplot map showing crash locations geographically, a stacked area chart displaying crash trends over years by vehicle type, a donut chart illustrating crash distribution by travel direction, a bar chart depicting crash frequency by month and season, and a heatmap highlighting crash counts across combinations of vehicle type and maneuver. Together, these visualizations allow users to explore spatial, temporal, categorical, and behavioral dimensions of crash data interactively.

**Attributes Visualised:**
Scatterplot Map:
- X-axis: Longitude
- Y-axis: Latitude
- Color: Vehicle type/travel direction (legend shown)

Stacked Area Chart (Crash Trend):
- X-axis: Year
- Y-axis: Count of crashes
- Color: Vehicle type

Donut Chart (Travel Direction):
- Categories: Travel directions (N, E, S, W, NE, etc.)
- Slice size: Proportion of crashes per direction

Bar Chart (Monthly Frequency):
- X-axis: Month
- Y-axis: Crash frequency
- Color: Season

Heatmap (Maneuver vs. Vehicle Type):
- X-axis: Vehicle type
- Y-axis: Maneuver
- Color intensity: Crash count (log scale)

**Interaction Methods:**
**Brush selection:** brushing on the map to filter or zoom into specific geographic areas.
**Hover tooltips:** present for detailed crash counts or categories in all charts.


## Spatial View
### Spatial View 1
![image](https://github.com/user-attachments/assets/4038104e-8d3a-4fdd-9735-800aba9a50fe)

**Description:** This is a scatter plot map created using Vega-Lite, displaying crash locations using longitude and latitude coordinates. Each red dot represents an individual crash incident, allowing spatial analysis of crash density across a geographic area.

**Attributes Visualised:**
- **X-axis:** Longitude

- **Y-axis:** Latitude

- **Color:** Red

- **Hover tooltip fields:** LATITUDE, LONGITUDE

**Interaction Methods:** Hover interaction - When hovering over a point, the tooltip shows the exact LATITUDE and LONGITUDE of the crash.


### Spatial View 2
![image](https://github.com/user-attachments/assets/8bfe834d-eb96-48df-8069-675c6665dc0f)

**Description:** This visualization is a scatter plot created using Vega-Lite, displaying crash locations by vehicle type in a geographic coordinate space. Each dot represents a crash incident, color-coded by the VEHICLE_TYPE. The plot shows the spatial distribution of different types of vehicles involved in crashes within a mapped region.

**Attributes Visualised:**
- **X-axis:** Longitude (geographic coordinate)

- **Y-axis:** Latitude (geographic coordinate)

- **Color:** VEHICLE_TYPE (categorical color scale indicating type of vehicle involved in crash)

- **Hover tooltip fields:** CRASH_DATE, MAKE, MODEL, MANEUVER

**Interaction Methods:** Hover interaction - When hovering over a data point (crash location), the tooltip appears showing: Crash date, Vehicle make, Vehicle model, Maneuver during crash.

**Inference**: This visualization allows us to identify clusters or hotspots of crashes geographically. It also helps see which vehicle types dominate crash incidents in specific regions (e.g., higher density of PASSENGER vehicles vs. MOTORCYCLE in urban centers).
