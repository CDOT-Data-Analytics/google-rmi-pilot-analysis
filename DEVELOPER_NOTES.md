# BigQuery Data Loading Strategy

## Current Approach
The notebook currently loads the full dataset into memory in cell-11. This works if:
- The dataset is reasonably sized (< 1-2 GB)
- You have sufficient RAM
- The BigQuery Storage API is available

## If Dataset is Too Large
Consider these alternatives:

### Option A: Load a sample first
```python
# Sample 10% of data
sample_query = """
    SELECT
        *,
        distance / (traveltime / 3600) AS speed_mph
    FROM `cdot-adap-wb-prod.rmi_analysis.historical_travel_time_20251007`
    TABLESAMPLE SYSTEM (10 PERCENT)
    WHERE traveltime > 0
"""
```

### Option B: Load only aggregated data
```python
# Get pre-aggregated statistics in BigQuery
agg_query = """
    SELECT
        source_system,
        time_window,
        route,
        date_window,
        COUNT(*) as record_count,
        AVG(traveltime) as avg_traveltime,
        STDDEV(traveltime) as std_traveltime,
        MIN(traveltime) as min_traveltime,
        MAX(traveltime) as max_traveltime,
        AVG(distance / (traveltime / 3600)) as avg_speed_mph,
        STDDEV(distance / (traveltime / 3600)) as std_speed_mph
    FROM `cdot-adap-wb-prod.rmi_analysis.historical_travel_time_20251007`
    WHERE traveltime > 0
    GROUP BY source_system, time_window, route, date_window
"""
df_agg = pandas_gbq.read_gbq(agg_query, project_id=project_id)
```

### Option C: Filter by specific dimensions
```python
# Load only specific routes or time periods
filtered_query = """
    SELECT
        *,
        distance / (traveltime / 3600) AS speed_mph
    FROM `cdot-adap-wb-prod.rmi_analysis.historical_travel_time_20251007`
    WHERE traveltime > 0
      AND time_window = '5 minute'  -- or '15 minute'
      AND route IN ('Route1', 'Route2')  -- specify specific routes
"""
```
