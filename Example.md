
# Example: Visual Analytics of Traffic Crash Data in Chicago

In this example, we explore how **Curio** can be used to analyze and visualize traffic crash data in Chicago. This system integrates crash, vehicle, and geographic data, enabling analysts and urban planners to uncover patterns in crash frequency, vehicle types, seasonal trends, and more. Below is an overview of the full dataflow pipeline:

<img src="./images/Dataflow Overview.png" title="Overview" alt="Dataflow Overview" data-align="center">

Before you begin, we recommend reviewing Curio’s [usage guide](https://github.com/urban-toolkit/curio/blob/main/docs/USAGE.md).

---

## Step 1: Load Crash and Vehicle Datasets

We start by loading two CSV datasets using "Data Loading" nodes.

```python
# Load vehicles data
import pandas as pd
data1 = pd.read_csv('Traffic_Crashes_Vehicles_Subset.csv', low_memory=False)
return data1.head(100000)
```

```python
# Load crashes data
import pandas as pd
data2 = pd.read_csv('Traffic_Crashes_Crashes_Subset.csv', low_memory=False)
return data2
```

<img src="./images/1.png" title="Load Data" alt="Step 1" data-align="center">

---

## Step 2: Merge and Clean Data

We merge the two datasets on `CRASH_RECORD_ID`, remove irrelevant or null-heavy columns, and prepare it for further analysis.

```python
data1 = arg[0]
data2 = arg[1]

data = data1.merge(data2, on='CRASH_RECORD_ID', how='left')

na_percent = data.isna().mean() * 100

# Identify columns with 90% or more missing values
columns_to_drop = na_percent[na_percent >= 90].index

# Additional irrelevent columns to drop 
additional_columns = [
    'AREA_01_I', 'AREA_02_I', 'AREA_05_I', 'AREA_06_I', 'AREA_07_I',
    'AREA_08_I', 'AREA_10_I', 'AREA_11_I', 'AREA_12_I', 'AREA_99_I', 
    'TOWED_I', 'VEHICLE_ID', 'CRASH_UNIT_ID', 'CRASH_RECORD_ID', 'UNIT_NO'
]

# Combine both lists
columns_to_drop = set(columns_to_drop).union(set(additional_columns))

# Drop these columns
data_cleaned = data.drop(columns=columns_to_drop)

# Drop rows where NaN
data_cleaned = data_cleaned.dropna(subset=['VEHICLE_TYPE', 'MODEL', 'MAKE', 'UNIT_TYPE', 'FIRST_CONTACT_POINT', 'LATITUDE', 'LONGITUDE'])

# Drop NUM_PASSENGERS column
data_cleaned = data_cleaned.drop(columns=['NUM_PASSENGERS'])

# Fill missing values in LIC_PLATE_STATE with the mode
mode_value = data_cleaned['LIC_PLATE_STATE'].mode()[0]
data_cleaned.loc[:, 'LIC_PLATE_STATE'] = data_cleaned['LIC_PLATE_STATE'].fillna(mode_value)

data_cleaned = data_cleaned[data_cleaned['OCCUPANT_CNT'] <= 40]

valid_range = ((data_cleaned['VEHICLE_YEAR'].isna()) | 
               ((data_cleaned['VEHICLE_YEAR'] >= 1960) & (data_cleaned['VEHICLE_YEAR'] <= 2025)))

data_cleaned = data_cleaned[valid_range]

# remove rows with latitudes and longitudes of 0
data_cleaned = data_cleaned[(data_cleaned["LATITUDE"] != 0) & (data_cleaned["LONGITUDE"] != 0)]

data_cleaned = data_cleaned.astype(object).where(pd.notnull(data_cleaned), None)

# reset index
data_cleaned = data_cleaned.reset_index(drop=True)

return data_cleaned
```

<img src="./images/2.png" title="Clean Data" alt="Step 2" data-align="center">

---

## Step 3: Visualize Crash Locations on a Map

To explore the spatial distribution of crashes in Chicago, we create a `GeoDataFrame` that converts valid latitude and longitude entries into geometry points. This step enables us to plot the crash locations on a map and visually identify geographic clusters of incidents, such as major intersections or high-risk neighborhoods.

We start by creating a “Data Cleaning” node where we drop records with missing coordinates and then use GeoPandas to create a geometry column:

```python
import geopandas as gpd
import pandas as pd

data = arg

sampled_data = data.sample(n=10000, random_state=42)

gdf = gpd.GeoDataFrame(
    sampled_data,
    geometry=gpd.points_from_xy(sampled_data["LONGITUDE"], sampled_data["LATITUDE"]),
    crs="EPSG:4326"
)

gdf.metadata = {
    "name": "crash_locations"
}

return gdf
```
<img src="./images/3.png" title="GeoDataFrame for Crash Locations" alt="Step 3" data-align="center">

## Step 4: Visualize Crash Locations on a Map

In this step, we visualize the crash locations using a **Vega-Lite 2D Plot** node. Instead of mapping latitude and longitude using traditional `x` and `y` encodings, this node leverages **geospatial encoding** with `"latitude"` and `"longitude"` fields, enabling a more accurate and intuitive representation of crash points on a geographic coordinate system.

The Vega-Lite specification below uses a `"projection": "identity"` configuration to directly plot geographic coordinates without any transformation. Each crash is represented as a red circular point with 50% opacity to allow dense areas to visually accumulate, indicating clusters or hotspots.

```json
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "data": {
    "name": "crash_locations"
  },
  "mark": {
    "type": "point",
    "filled": true,
    "size": 10,
    "color": "red",
    "opacity": 0.5
  },
  "encoding": {
    "longitude": {
      "field": "LONGITUDE",
      "type": "quantitative"
    },
    "latitude": {
      "field": "LATITUDE",
      "type": "quantitative"
    },
    "tooltip": [
      {"field": "LONGITUDE", "type": "quantitative"},
      {"field": "LATITUDE", "type": "quantitative"}
    ]
  },
  "projection": {
    "type": "identity"
  },
  "width": 600,
  "height": 600
}
```
<img src="./images/4.png" title="Crash Map Visualization" alt="Step 4" data-align="center">

## Step 5: Temporal Feature Extraction from Crash Data

In this step, we prepare temporal features that will be used throughout the dashboard to analyze trends across **months, seasons, and years**. We begin by sampling 5,000 rows to ensure smoother visual performance and then extract multiple date-based attributes from the `CRASH_DATE` field.

The node performs the following transformations:
- Safely parses `CRASH_DATE` into datetime format
- Extracts `Year` and `Month`
- Maps each month to a full name (e.g., "January", "February") for use in tooltips and axis labels
- Defines a custom seasonal categorization
- Converts datetime back to string for safe serialization and export

```python
import pandas as pd

# Input from Node 1
data = arg

# Sample 5000 rows
df = data.sample(n=5000, random_state=1)

# Convert CRASH_DATE to datetime safely
df["CRASH_DATE"] = pd.to_datetime(df["CRASH_DATE"], errors="coerce")

# Extract Year, Month, Month_Name, and Season
df["Year"] = df["CRASH_DATE"].dt.year
df["Month"] = df["CRASH_DATE"].dt.month
df["Month_Name"] = df["Month"].apply(lambda x: pd.to_datetime(f"2021-{x:02d}-01").strftime('%B'))
df["Season"] = df["Month"].apply(lambda x: 
    "Winter" if x in [11, 12, 1] else
    "Spring" if x in [2, 3, 4] else
    "Summer" if x in [5, 6, 7] else
    "Fall"
)

# Convert CRASH_DATE into string format
df["CRASH_DATE"] = df["CRASH_DATE"].dt.strftime('%Y-%m-%d %H:%M:%S')

df = df.astype(object).where(pd.notnull(df), None)

return df
```
<img src="./images/5.png" title="Temporal Feature Extraction" alt="Step 5" data-align="center">

## Step 6: Vehicle Type-Based Crash Map

In this step, we enhance the spatial crash map by encoding each point not just by its location, but also by **vehicle type** involved in the crash. This allows us to explore whether certain vehicle types (e.g., trucks, sedans, SUVs) tend to cluster geographically—such as commercial corridors or residential zones.


```json
{
  "mark": "circle",
  "encoding": {
    "longitude": {
      "field": "LONGITUDE",
      "type": "quantitative"
    },
    "latitude": {
      "field": "LATITUDE",
      "type": "quantitative"
    },
    "color": {
      "field": "VEHICLE_TYPE",
      "type": "nominal"
    },
    "size": {
      "value": 20
    },
    "tooltip": [
      {"field": "CRASH_DATE", "type": "temporal"},
      {"field": "MAKE", "type": "nominal"},
      {"field": "MODEL", "type": "nominal"},
      {"field": "MANEUVER", "type": "nominal"}
    ]
  }
}
```
<img src="./images/6.png" title="Crash Map Colored by Vehicle Type" alt="Step 6" data-align="center">

## Step 7: Compute Seasonal Crash Frequencies

To understand temporal patterns in crash occurrences, this node prepares a summarized view of crash frequency by **month** and **season**. This is critical for exploring how environmental or behavioral factors—like winter weather or summer travel—affect crash rates.

This node performs the following operations:
- Converts `CRASH_DATE` to a valid datetime
- Filters out rows with missing or malformed dates
- Extracts `Month` from the datetime
- Maps each month to its corresponding `Season` (Winter, Spring, Summer, Fall)
- Groups the data by `Season` and `Month` to count crashes
- Formats the month index into full month names for readability in charts

```python
import pandas as pd

data = arg

data["CRASH_DATE"] = pd.to_datetime(data["CRASH_DATE"], errors="coerce")

data = data.dropna(subset=["CRASH_DATE"])

data["Month"] = data["CRASH_DATE"].dt.month
data["Season"] = data["Month"].apply(lambda x: 
    "Winter" if x in [11, 12, 1] else
    "Spring" if x in [2, 3, 4] else
    "Summer" if x in [5, 6, 7] else
    "Fall"
)

season_month_counts = data.groupby(["Season", "Month"]).size().reset_index(name="Frequency")

season_month_counts["Month"] = season_month_counts["Month"].apply(lambda x: pd.to_datetime(f"2021-{x:02d}-01").strftime('%B'))

return season_month_counts
```
<img src="./images/7.png" title="Crash Frequency Grouped by Season and Month" alt="Step 7" data-align="center">

## Step 8: Visualize Crash Frequency by Season and Month

We use the following Vega-Lite specification to create a grouped bar chart. It clearly shows how crash frequency varies by month and season:

```json
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "description": "Crash Frequency by Season and Month",
  "width": 600,
  "height": 400,
  "mark": "bar",
  "encoding": {
    "x": {
      "field": "Month",
      "type": "nominal",
      "sort": [
        "January", "February", "March", "April", "May", "June",
        "July", "August", "September", "October", "November", "December"
      ],
      "axis": {
        "title": "Month",
        "labelAngle": -45
      }
    },
    "y": {
      "field": "Frequency",
      "type": "quantitative",
      "axis": {
        "title": "Crash Frequency"
      }
    },
    "color": {
      "field": "Season",
      "type": "nominal",
      "title": "Season"
    },
    "tooltip": [
      {"field": "Season", "type": "nominal"},
      {"field": "Month", "type": "nominal"},
      {"field": "Frequency", "type": "quantitative"}
    ]
  },
  "title": "Crash Frequency by Season and Month"
}
```
<img src="./images/8.png" title="Grouped Bar Chart of Crash Frequency" alt="Step 8" data-align="center">

## Step 9: Analyze and Visualize Travel Direction in Crashes

This step focuses on exploring the **distribution of crashes by vehicle travel direction** (e.g., Northbound, Eastbound). It consists of two nodes:

---

### Data Aggregation Node: Count Crashes by Travel Direction

We first group the dataset by the `TRAVEL_DIRECTION` column and count the number of crashes in each direction. This helps us understand which directions (e.g., northbound vs. westbound) see more incidents—useful for traffic flow analysis and road design.

```python
import pandas as pd

data = arg

travel_counts = data.groupby("TRAVEL_DIRECTION").size().reset_index(name="NO_OF_CRASHES")

return travel_counts
```

---

### Vega-Lite Node: Donut Chart of Crash Distribution

The output of the above node is then visualized using a **donut chart**, which clearly shows the proportional distribution of crashes by direction. This format is helpful for quickly identifying dominant patterns in a compact visual space.

```json
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "description": "Crash Distribution by Travel Direction",
  "width": 400,
  "height": 400,
  "mark": {
    "type": "arc",
    "innerRadius": 50
  },
  "encoding": {
    "theta": {
      "field": "NO_OF_CRASHES",
      "type": "quantitative"
    },
    "color": {
      "field": "TRAVEL_DIRECTION",
      "type": "nominal"
    },
    "tooltip": [
      {"field": "TRAVEL_DIRECTION", "type": "nominal"},
      {"field": "NO_OF_CRASHES", "type": "quantitative"}
    ]
  },
  "title": "Crash Distribution by Travel Direction"
}
```
<img src="./images/9.png" title="Crash Counts by Travel Direction" alt="Step 9" data-align="center">


## Step 10: Merge Seasonality and Travel Direction Data

To enable a combined visualization of crash patterns across both **seasonal timelines** and **travel directions**, we merge the outputs from the two previous nodes: one containing crash frequencies grouped by **Season and Month**, and the other grouped by **Travel Direction**.

Since each dataset contains a different subset of columns (e.g., one has `Frequency`, the other has `NO_OF_CRASHES`), this node aligns their schemas and concatenates them into a single unified dataset for multi-view charting.

### Merging Node: Combine Season and Direction Data

```python
import pandas as pd

season_month_counts = arg[0]
travel_counts = arg[1]

if "TRAVEL_DIRECTION" not in season_month_counts.columns:
    season_month_counts["TRAVEL_DIRECTION"] = None
if "NO_OF_CRASHES" not in season_month_counts.columns:
    season_month_counts["NO_OF_CRASHES"] = None

if "Season" not in travel_counts.columns:
    travel_counts["Season"] = None
if "Month" not in travel_counts.columns:
    travel_counts["Month"] = None
if "Frequency" not in travel_counts.columns:
    travel_counts["Frequency"] = None

common_cols = ["Season", "Month", "TRAVEL_DIRECTION", "Frequency", "NO_OF_CRASHES"]

season_month_counts = season_month_counts[common_cols]
travel_counts = travel_counts[common_cols]

combined_data = pd.concat([season_month_counts, travel_counts], ignore_index=True)

return combined_data
```
<img src="./images/10.png" title="Combined Data: Seasonality + Direction" alt="Step 10" data-align="center">

## Step 11: Linked Views — Crash Frequency and Travel Direction Distribution

To synthesize temporal and directional crash data into a single exploratory view, we create a **horizontally concatenated Vega-Lite dashboard** with two charts:
- A **bar chart** showing crash frequency across months and seasons
- A **donut chart** showing crash proportions by travel direction


Here’s the full Vega-Lite specification for this dual visualization:

```json
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": "Linked Views: Crash Frequency and Travel Direction Distribution",
  "resolve": {
    "legend": { "color": "independent" },
    "scale": { "color": "independent" }
  },
  "hconcat": [
    {
      "width": 600,
      "height": 400,
      "mark": "bar",
      "encoding": {
        "x": {
          "field": "Month",
          "type": "nominal",
          "sort": [
            "January", "February", "March", "April", "May", "June",
            "July", "August", "September", "October", "November", "December"
          ],
          "axis": {
            "title": "Month",
            "labelAngle": -45
          }
        },
        "y": {
          "field": "Frequency",
          "type": "quantitative",
          "axis": {
            "title": "Crash Frequency"
          }
        },
        "color": {
          "field": "Season",
          "type": "nominal",
          "title": "Season",
          "legend": {
            "title": "Season (Bar Chart)",
            "offset": 0
          }
        },
        "tooltip": [
          {"field": "Season", "type": "nominal"},
          {"field": "Month", "type": "nominal"},
          {"field": "Frequency", "type": "quantitative"}
        ]
      }
    },
    {
      "width": 400,
      "height": 400,
      "mark": {
        "type": "arc",
        "innerRadius": 50
      },
      "encoding": {
        "theta": {
          "field": "NO_OF_CRASHES",
          "type": "quantitative"
        },
        "color": {
          "field": "TRAVEL_DIRECTION",
          "type": "nominal",
          "legend": {
            "title": "Travel Direction (Donut Chart)",
            "offset": 120
          }
        },
        "tooltip": [
          {"field": "TRAVEL_DIRECTION", "type": "nominal"},
          {"field": "NO_OF_CRASHES", "type": "quantitative"}
        ]
      }
    }
  ],
  "config": {
    "axis": {
      "labelFontSize": 10,
      "labelLimit": 200
    }
  }
}
```
<img src="./images/11.png" title="Linked Bar and Donut Charts" alt="Step 11" data-align="center">

## Step 12: Extract Temporal Features for Seasonal and Monthly Analysis

This data transformation node prepares temporal attributes from the crash data. It enables downstream visualizations such as seasonal trends, monthly frequency charts, and time-series analysis by enriching the dataset with clean, structured time features.

We start by sampling a manageable number of rows (5,000) for performance and visualization clarity. Then we:
- Safely parse `CRASH_DATE` into datetime format
- Extract `Year` and `Month`
- Convert numeric month into full month names (e.g., `1 → January`)
- Assign each month to a meteorological season (Winter, Spring, Summer, Fall)
- Convert `CRASH_DATE` back to string for tooltip compatibility
- Ensure nulls are handled safely for further processing in Vega-Lite or geopandas

```python
import pandas as pd

# Input from Node 1
data = arg

# Sample 5000 rows
df = data.sample(n=5000, random_state=1)

# Convert CRASH_DATE to datetime safely
df["CRASH_DATE"] = pd.to_datetime(df["CRASH_DATE"], errors="coerce")

# Extract Year, Month, Month_Name, and Season
df["Year"] = df["CRASH_DATE"].dt.year
df["Month"] = df["CRASH_DATE"].dt.month
df["Month_Name"] = df["Month"].apply(lambda x: pd.to_datetime(f"2021-{x:02d}-01").strftime('%B'))
df["Season"] = df["Month"].apply(lambda x: 
    "Winter" if x in [11, 12, 1] else
    "Spring" if x in [2, 3, 4] else
    "Summer" if x in [5, 6, 7] else
    "Fall"
)

# Convert CRASH_DATE back into string for tooltip display
df["CRASH_DATE"] = df["CRASH_DATE"].dt.strftime('%Y-%m-%d %H:%M:%S')

df = df.astype(object).where(pd.notnull(df), None)

# Return the processed sampled dataframe
return df
```
<img src="./images/12.png" title="Time-Enriched Crash Dataset" alt="Step 12" data-align="center">

## Step 13: Visualize Crash Trends Over Years by Vehicle Type

To understand how crash occurrences have changed over time for different types of vehicles, we use an **area chart** that aggregates crash counts by `Year` and `VEHICLE_TYPE`.

Each area in the chart represents the count of crashes for a specific vehicle type in a given year. 

```json
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": "Crash Trend Over Years by Vehicle Type",
  "width": 600,
  "height": 300,
  "mark": "area",
  "encoding": {
    "x": {"field": "Year", "type": "ordinal"},
    "y": {"aggregate": "count", "type": "quantitative"},
    "color": {"field": "VEHICLE_TYPE", "type": "nominal"},
    "tooltip": [
      {"field": "Year", "type": "ordinal"},
      {"field": "VEHICLE_TYPE", "type": "nominal"},
      {"aggregate": "count", "type": "quantitative", "title": "Crash Count"}
    ]
  }
}
```
<img src="./images/13.png" title="Crash Trends by Vehicle Type" alt="Step 13" data-align="center">

## Step 14: Heatmap of Crash Count by Vehicle Type and Maneuver

To investigate how different **vehicle types** behave in crash scenarios, we use a **heatmap** that visualizes the relationship between `VEHICLE_TYPE` and `MANEUVER`. 

```json
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": "Crash Count by Vehicle Type and Maneuver",
  "width": 500,
  "height": 400,
  "mark": "rect",
  "encoding": {
    "x": {
      "field": "VEHICLE_TYPE",
      "type": "nominal",
      "axis": {"title": "Vehicle Type"}
    },
    "y": {
      "field": "MANEUVER",
      "type": "nominal",
      "axis": {"title": "Maneuver"}
    },
    "color": {
  "aggregate": "count",
  "type": "quantitative",
  "scale": {
    "type": "log",
    "scheme": "magma"
  },
  "legend": {"title": "Crash Count"}
},
    "tooltip": [
      {"field": "VEHICLE_TYPE", "type": "nominal"},
      {"field": "MANEUVER", "type": "nominal"},
      {"aggregate": "count", "type": "quantitative", "title": "Crashes"}
    ]
  }
}
```
<img src="./images/14.png" title="Vehicle Type vs Maneuver Heatmap" alt="Step 14" data-align="center">

## Step 15: Final Merge of All Analytical Data Streams

This node merges three key processed dataframes into a single unified dataset to support comprehensive, dashboard-driven visualizations:
- `season_month_counts`: captures crash frequency by season and month
- `travel_counts`: aggregates crashes by travel direction
- `sampled_data`: enriched raw crash sample with vehicle and spatial details

To ensure compatibility, the node first **adds missing columns** to all inputs to match a shared schema. Then, it **reindexes** each dataframe to this common structure and finally **concatenates** all rows into one master dataframe.

```python
import pandas as pd

# Inputs
season_month_counts = arg[0]
travel_counts = arg[1]
sampled_data = arg[2]

# Add missing columns to each DataFrame to make them combinable
if "TRAVEL_DIRECTION" not in season_month_counts.columns:
    season_month_counts["TRAVEL_DIRECTION"] = None
if "NO_OF_CRASHES" not in season_month_counts.columns:
    season_month_counts["NO_OF_CRASHES"] = None
if "MAKE" not in season_month_counts.columns:
    season_month_counts["MAKE"] = None
if "MODEL" not in season_month_counts.columns:
    season_month_counts["MODEL"] = None
if "VEHICLE_TYPE" not in season_month_counts.columns:
    season_month_counts["VEHICLE_TYPE"] = None
if "MANEUVER" not in season_month_counts.columns:
    season_month_counts["MANEUVER"] = None
if "VEHICLE_YEAR" not in season_month_counts.columns:
    season_month_counts["VEHICLE_YEAR"] = None
if "LATITUDE" not in season_month_counts.columns:
    season_month_counts["LATITUDE"] = None
if "LONGITUDE" not in season_month_counts.columns:
    season_month_counts["LONGITUDE"] = None
if "CRASH_DATE" not in season_month_counts.columns:
    season_month_counts["CRASH_DATE"] = None

if "Season" not in travel_counts.columns:
    travel_counts["Season"] = None
if "Month" not in travel_counts.columns:
    travel_counts["Month"] = None
if "Frequency" not in travel_counts.columns:
    travel_counts["Frequency"] = None
if "MAKE" not in travel_counts.columns:
    travel_counts["MAKE"] = None
if "MODEL" not in travel_counts.columns:
    travel_counts["MODEL"] = None
if "VEHICLE_TYPE" not in travel_counts.columns:
    travel_counts["VEHICLE_TYPE"] = None
if "MANEUVER" not in travel_counts.columns:
    travel_counts["MANEUVER"] = None
if "VEHICLE_YEAR" not in travel_counts.columns:
    travel_counts["VEHICLE_YEAR"] = None
if "LATITUDE" not in travel_counts.columns:
    travel_counts["LATITUDE"] = None
if "LONGITUDE" not in travel_counts.columns:
    travel_counts["LONGITUDE"] = None
if "CRASH_DATE" not in travel_counts.columns:
    travel_counts["CRASH_DATE"] = None

# Keep sampled_data as is

# Now reindex to have same columns
common_cols = [
    "Season", "Month", "Month_Name", "TRAVEL_DIRECTION", "NO_OF_CRASHES",
    "Frequency", "MAKE", "MODEL", "VEHICLE_TYPE", "MANEUVER",
    "VEHICLE_YEAR", "LATITUDE", "LONGITUDE", "Year", "CRASH_DATE"
]

# Some columns may not exist everywhere, so use reindex safely
season_month_counts = season_month_counts.reindex(columns=common_cols)
travel_counts = travel_counts.reindex(columns=common_cols)
sampled_data = sampled_data.reindex(columns=common_cols)

# Stack all three
final_combined = pd.concat([season_month_counts, travel_counts, sampled_data], ignore_index=True)

final_combined = final_combined.astype(object).where(pd.notnull(final_combined), None)

# Return final combined dataset
return final_combined
```
<img src="./images/15.png" title="Unified Dataset Merge" alt="Step 15" data-align="center">

## Step 16: Interactive Crash Analytics Dashboard (Brushing and Linking)

This step brings together all components of the crash data analysis pipeline into a **coordinated multi-view dashboard**. Using Vega-Lite's **brush-based selection**, the user can:
- Select a region on the crash location map
- Instantly filter all linked visualizations below based on that selection

### Vega-Lite Specification for the Dashboard

```json
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "params": [
    {
      "name": "brush",
      "select": {
        "type": "interval"
      }
    }
  ],
  "vconcat": [
    {
      "title": "Crash Locations in Chicago (Brush to Select)",
      "width": 700,
      "height": 400,
      "mark": {
        "type": "circle",
        "opacity": 0.5,
        "size": 10
      },
      "encoding": {
        "x": {
          "field": "LONGITUDE",
          "type": "quantitative",
          "scale": {"domain": [-88.0, -87.5]},
          "title": "Longitude"
        },
        "y": {
          "field": "LATITUDE",
          "type": "quantitative",
          "scale": {"domain": [41.6, 42.1]},
          "title": "Latitude"
        },
        "color": {
          "condition": {
            "param": "brush",
            "value": "steelblue"
          },
          "value": "lightgray"
        },
        "tooltip": [
          {"field": "CRASH_DATE", "type": "temporal"},
          {"field": "MAKE", "type": "nominal"},
          {"field": "MODEL", "type": "nominal"},
          {"field": "VEHICLE_YEAR", "type": "quantitative"}
        ]
      }
    },
    {
      "hconcat": [
        {
          "title": "Crash Trend Over Years by Vehicle Type",
          "width": 450,
          "height": 300,
          "transform": [{"filter": {"param": "brush"}}],
          "mark": "area",
          "encoding": {
            "x": {"field": "Year", "type": "ordinal"},
            "y": {"aggregate": "count", "type": "quantitative"},
            "color": {"field": "VEHICLE_TYPE", "type": "nominal"}
          }
        },
        {
          "title": "Crash Distribution by Travel Direction",
          "width": 450,
          "height": 300,
          "transform": [{"filter": {"param": "brush"}}],
          "mark": {
            "type": "arc",
            "innerRadius": 50
          },
          "encoding": {
            "theta": {"aggregate": "count", "type": "quantitative"},
            "color": {"field": "TRAVEL_DIRECTION", "type": "nominal"}
          }
        }
      ]
    },
    {
      "hconcat": [
        {
          "title": "Crash Frequency by Month",
          "width": 300,
          "height": 300,
          "transform": [{"filter": {"param": "brush"}}],
          "mark": "bar",
          "encoding": {
            "x": {
              "field": "Month_Name",
              "type": "nominal",
              "sort": [
                "January", "February", "March", "April", "May", "June",
                "July", "August", "September", "October", "November", "December"
              ],
              "title": "Month"
            },
            "y": {"aggregate": "count", "type": "quantitative"},
            "color": {"field": "Season", "type": "nominal"}
          }
        },
        {
          "title": "Crash Count by Vehicle Type and Maneuver",
          "width": 300,
          "height": 300,
          "transform": [{"filter": {"param": "brush"}}],
          "mark": "rect",
          "encoding": {
            "x": {"field": "VEHICLE_TYPE", "type": "nominal"},
            "y": {"field": "MANEUVER", "type": "nominal"},
            "color": {
              "aggregate": "count",
              "type": "quantitative",
              "scale": {
                "type": "log",
                "scheme": "magma"
              },
              "legend": {"title": "Crash Count (log scale)"}
            },
            "tooltip": [
              {"field": "VEHICLE_TYPE", "type": "nominal"},
              {"field": "MANEUVER", "type": "nominal"},
              {"aggregate": "count", "type": "quantitative", "title": "Crashes"}
            ]
          }
        }
      ]
    }
  ]
}
```
<img src="./images/16.png" title="Interactive Dashboard with Brushing" alt="Step 16" data-align="center">

## Step 17: Interactive Heatmap of Crashes by Month and Maneuver (Filtered by Year)

This step enables users to explore how different **driving maneuvers** contribute to crash patterns **across months**, with the added ability to **filter by year** using an interactive slider. It consists of two nodes:

---

### Data Aggregation Node: Group by Year, Month, and Maneuver

This node prepares the dataset for a heatmap visualization by:
- Parsing crash dates
- Extracting `Year` and `Month`
- Grouping crashes by both time and `MANEUVER`
- Returning a cleaned and structured DataFrame

```python
import pandas as pd

df = arg

# Parse crash date
df["CRASH_DATE"] = pd.to_datetime(df["CRASH_DATE"], errors="coerce")
df = df.dropna(subset=["CRASH_DATE"])

# Extract year and month
df["Year"] = df["CRASH_DATE"].dt.year
df["Month"] = df["CRASH_DATE"].dt.month

# Group by Year, Month, and Maneuver
heatmap_data = df.groupby(["Year", "Month", "MANEUVER"]).size().reset_index(name="Crash_Count")

# Convert for JSON safety
heatmap_data = heatmap_data.astype(object).where(pd.notnull(heatmap_data), None)

return heatmap_data
```

---

### Vega-Lite Node: Year-Filtered Monthly Crash Heatmap

The following heatmap visualization uses a **year filter slider** to explore changes in monthly crash counts for each maneuver.

```json
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": "Crash Count by Month and Maneuver (Filtered by Year)",
  "params": [
    {
      "name": "selectedYear",
      "value": 2020,
      "bind": {
        "input": "range",
        "min": 2016,
        "max": 2024,
        "step": 1,
        "name": "Select Year: "
      }
    }
  ],
  "transform": [
    {
      "filter": "datum.Year == selectedYear"
    }
  ],
  "width": 600,
  "height": 400,
  "mark": "rect",
  "encoding": {
    "x": {
      "field": "Month",
      "type": "ordinal",
      "title": "Month"
    },
    "y": {
      "field": "MANEUVER",
      "type": "nominal",
      "title": "Maneuver"
    },
    "color": {
      "field": "Crash_Count",
      "type": "quantitative",
      "scale": {"type": "log", "scheme": "magma"},
      "legend": {"title": "Crash Count"}
    },
    "tooltip": [
      {"field": "Year", "type": "ordinal"},
      {"field": "Month", "type": "ordinal"},
      {"field": "MANEUVER", "type": "nominal"},
      {"field": "Crash_Count", "type": "quantitative"}
    ]
  }
}
```
<img src="./images/17.png" title="Crash Heatmap with Year Filter" alt="Step 17" data-align="center">

## Step 18: Crash Trends by ZIP Code in Chicago (Interactive Line Chart)

This step analyzes temporal crash patterns by **ZIP code** in Chicago. It produces an **interactive line chart** that allows users to explore monthly crash counts for the top 50 ZIP codes over time using a dropdown selector.

---

### Data Processing Node: Join Crashes with Chicago ZIP Boundaries

```python
import pandas as pd

data2 = arg
data = pd.read_csv("Traffic_Crashes_Cleaned.csv")
data = data[(data["LATITUDE"] != 0) & (data["LONGITUDE"] != 0)]
data["CRASH_DATE"] = pd.to_datetime(data["CRASH_DATE"])
data["Year"] = data["CRASH_DATE"].dt.year
data["Month"] = data["CRASH_DATE"].dt.month

gdf = gpd.GeoDataFrame(data, geometry=gpd.points_from_xy(data.LONGITUDE, data.LATITUDE), crs="EPSG:4326")
chicago = gpd.read_file("chicago.geojson")

crash_with_zip = gdf.sjoin(chicago, predicate="within")

# Extract Year-Month
crash_with_zip["CRASH_DATE"] = pd.to_datetime(crash_with_zip["CRASH_DATE"], errors="coerce")
crash_with_zip["Year-Month"] = crash_with_zip["CRASH_DATE"].dt.to_period("M").astype(str)

# Group by ZIP and Month
zip_time_trends = crash_with_zip.groupby(["zip", "Year-Month"]).size().reset_index(name="Crash Count")

zip_time_trends["zip"] = zip_time_trends["zip"].astype(str)

# Compute top ZIPs (also as string)
top_zip_codes = (
    zip_time_trends.groupby("zip")["Crash Count"]
    .sum()
    .nlargest(50)
    .index.astype(str)
)

# Now filter properly
zip_time_trends = zip_time_trends[zip_time_trends["zip"].isin(top_zip_codes)]

# Clean for Vega output
zip_time_trends = zip_time_trends.astype(object).where(pd.notnull(zip_time_trends), None)

crash_with_zip["zip"] = crash_with_zip["zip"].astype(str)

# Return final DataFrame
return zip_time_trends
```

---

### Vega-Lite Node: Interactive Line Chart (ZIP Filtered)

This visualization displays crash trends over time by ZIP code. The dropdown allows users to **filter the line chart by ZIP**, updating the trend dynamically.

```json
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": "📊 Interactive Crash Trends by ZIP Code in Chicago",
  "width": 800,
  "height": 500,
  "params": [
    {
      "name": "selected_zip",
      "value": "60601",
      "bind": {
        "input": "select",
        "options": [
        "60601", "60605", "60607", "60608", "60609", "60610", "60611", "60612", "60613",
        "60614", "60615", "60616", "60617", "60618", "60619", "60620", "60621", "60622", "60623",
        "60624", "60625", "60626", "60628", "60629", "60630", "60631", "60632", "60634", "60636",
        "60637", "60638", "60639", "60640", "60641", "60642", "60643", "60644", "60645", "60646", "60647", "60649", "60651", "60652", "60653", "60654", "60655", "60657", "60659", "60660", "60707"
      ],
        "name": "Select ZIP Code: "
      }
    }
  ],
  "encoding": {
    "x": {
      "field": "Year-Month",
      "type": "temporal",
      "title": "Time (Monthly)"
    },
    "y": {
      "field": "Crash Count",
      "type": "quantitative",
      "title": "Number of Crashes"
    },
    "color": {
      "field": "zip",
      "type": "nominal",
      "legend": {"title": "ZIP Code"}
    },
    "tooltip": [
      {"field": "Year-Month", "type": "temporal"},
      {"field": "zip", "type": "nominal"},
      {"field": "Crash Count", "type": "quantitative"}
    ]
  },
  "mark": {"type": "line", "point": true},
  "transform": [
    {"filter": "datum.zip == selected_zip"}
  ]
}
```
<img src="./images/18.png" title="ZIP-Based Crash Trends Over Time" alt="Step 18" data-align="center">
