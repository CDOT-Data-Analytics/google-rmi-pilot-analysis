# RMI Analysis Project

A comprehensive analysis project comparing traffic speed data from three different sources: **Google RMI (Route Monitoring Intelligence)**, **Inrix XD**, and **ATMS Detectors** for Colorado Department of Transportation (CDOT).

## Table of Contents

- [Overview](#overview)
- [Data Sources](#data-sources)
- [Analysis Types](#analysis-types)
- [Project Structure](#project-structure)
- [Setup](#setup)
- [Usage](#usage)
- [Notebooks Description](#notebooks-description)
- [Key Findings](#key-findings)
- [Data Tables](#data-tables)

## Overview

This project analyzes and compares traffic speed data from multiple sources to assess data quality, reliability, and correlation across different traffic monitoring systems. The analysis focuses on Colorado highways, particularly I-25 and I-70, examining both segment-level and route-level data.

### Primary Objectives

1. **Data Reliability Assessment**: Evaluate the completeness and consistency of data delivery from each source
2. **Cross-Source Comparison**: Compare speed measurements across different data sources
3. **Temporal Analysis**: Analyze data patterns across time (hourly, daily trends)
4. **Accuracy Evaluation**: Assess correlation and agreement between different data sources

## Data Sources

### 1. Google RMI (Route Monitoring Intelligence)
- **Type**: Segment-level travel time data
- **Native Interval**: ~2 minutes
- **Coverage**: Specific route segments identified by segment IDs
- **Data Table**: `cdot-adap-wb-prod.rmi_analysis.historical_travel_time_20251110`

### 2. Inrix XD
- **Type**: Segment-level speed and travel time data
- **Native Interval**: ~1 minute (data changes every 1 minute)
- **Coverage**: Highway segments identified by XD segment IDs
- **Data Table**: `cdot-adap-prod.rtdh_standard.inrix_xd_speed_standard_v1`

### 3. ATMS Detectors (Advanced Traffic Management System)
- **Type**: Point-based detector readings
- **Native Interval**: ~30 seconds (raw readings)
- **Coverage**: Specific detector locations on highways
- **Data Table**: `cdot-adap-prod.rtdh_standard.atms_detector_standard_v4`

## Analysis Types

### 1. Reliability Analysis
- **Data Delivery Rate**: Measures completeness of data (% of expected records received)
- **Time Gap Analysis**: Identifies missing data periods and consistency
- **Hourly Patterns**: Detects systematic gaps or variations by time of day
- **Daily Trends**: Tracks reliability changes over time

### 2. Cross-Source Comparison
- **Correlation Analysis**: Pearson correlation coefficients between data sources
- **MAE (Mean Absolute Error)**: Average magnitude of differences
- **Bias Analysis**: Systematic differences (over/under reporting)
- **Time Series Comparison**: Visual comparison of speed measurements over time

### 3. Route-Specific Analysis
Individual notebooks for routes: 14, 25, 41, 70, 89, 287, 491

## Project Structure

```
rmi-analysis-project/
├── README.md                                    # This file
├── requirements.txt                             # Python dependencies
│
├── aggregated_5min_reliability_analysis.ipynb  # Route-level reliability (5-min buckets)
├── focused_reliability_analysis.ipynb          # Segment-level reliability (native intervals)
├── segment_detector_comparison.ipynb           # Detailed 3-way comparison
├── three_source_comparison.ipynb               # High-level 3-source comparison
│
├── data_reliability_analysis.ipynb             # General reliability analysis
├── rmi_vs_inrix_comparison.ipynb              # RMI vs Inrix comparison
├── rmi_vs_inrix_comparison_daytime.ipynb      # Daytime-only comparison
│
├── route_14_investigation.ipynb                # Route-specific analyses
├── route_25_investigation.ipynb
├── route_41_investigation.ipynb
├── route_70_investigation.ipynb
├── route_89_investigation.ipynb
├── route_287_investigation.ipynb
├── route_491_investigation.ipynb
│
├── non_highway_routes_analysis.ipynb          # Non-highway route analysis
├── bigquery_analysis.ipynb                     # General BigQuery exploration
│
└── outputs/                                     # CSV exports and results
```

## Setup

### Prerequisites

- Python 3.8 or higher
- Google Cloud credentials with access to BigQuery
- Access to CDOT datasets in BigQuery

### Installation

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd rmi-analysis-project
   ```

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure Google Cloud authentication**:
   ```bash
   gcloud auth application-default login
   ```
   Or set the `GOOGLE_APPLICATION_CREDENTIALS` environment variable to point to your service account key file.

4. **Launch Jupyter**:
   ```bash
   jupyter notebook
   ```

## Usage

### Quick Start

1. **For route-level reliability comparison** (apples-to-apples, all sources on 5-min intervals):
   - Open `aggregated_5min_reliability_analysis.ipynb`
   - Run all cells
   - View reliability rates, time gaps, and visualizations

2. **For segment-level detailed comparison**:
   - Open `segment_detector_comparison.ipynb`
   - Run all cells
   - Review correlation matrices, scatter plots, and time series

3. **For focused reliability analysis** (native intervals):
   - Open `focused_reliability_analysis.ipynb`
   - Examine raw data delivery rates for specific segments

### Customizing Analysis

Most notebooks can be customized by modifying these parameters:

```python
# Date range
START_DATE = '2025-09-01'
END_DATE = '2025-10-01'

# Routes to analyze
routes = ['25', '70']

# Comparison sets (for segment_detector_comparison)
comparison_sets = [
    {
        'name': 'I-70 250.50 EB (El Rancho Evergreen)',
        'detector_name': 'I-70 250.50 EB : 0.4 mi W of El Rancho Evergreen',
        'google_rmi_segments': ['gis-routes-070a-02500-02505', ...],
        'inrix_xd_segments': ['450123115']
    },
    # ... more sets
]
```

## Notebooks Description

### Core Analysis Notebooks

#### `aggregated_5min_reliability_analysis.ipynb`
**Purpose**: Route-level reliability analysis using 5-minute aggregated data

**Key Features**:
- All sources normalized to 5-minute intervals
- Route-level view (I-25, I-70)
- Apples-to-apples comparison
- Delivery rate analysis
- Time gap analysis
- Hourly and daily patterns

**When to Use**: For high-level reliability comparison across all three sources on equal footing.

#### `focused_reliability_analysis.ipynb`
**Purpose**: Segment-level reliability analysis using raw data at native intervals

**Key Features**:
- Analyzes 3 specific comparison locations
- Uses native data intervals (RMI: 2 min, Inrix: 1 min, ATMS: 30 sec)
- Segment-level granularity
- Identifies data gaps and delivery issues

**When to Use**: For detailed investigation of specific segments and understanding raw data characteristics.

#### `segment_detector_comparison.ipynb`
**Purpose**: Comprehensive 3-way comparison of speed measurements

**Key Features**:
- Matches ATMS detectors with corresponding segments
- Calculates correlation, MAE, and bias
- Scatter plots and time series visualizations
- Outlier detection
- Statistical analysis

**When to Use**: For validating data accuracy and understanding agreement between sources.

**Sample Output**:
- ATMS vs Google RMI: r=0.740, MAE=4.79 mph
- ATMS vs Inrix XD: r=0.673, MAE=5.84 mph
- Google RMI vs Inrix XD: r=0.841, MAE=5.70 mph

#### `three_source_comparison.ipynb`
**Purpose**: High-level comparison of all three data sources

**Key Features**:
- Overall statistics across all sources
- Comparative visualizations
- Summary metrics

### Route-Specific Notebooks

Individual deep-dive analyses for specific routes:
- `route_14_investigation.ipynb` - US Route 14
- `route_25_investigation.ipynb` - Interstate 25
- `route_41_investigation.ipynb` - US Route 41
- `route_70_investigation.ipynb` - Interstate 70
- `route_89_investigation.ipynb` - US Route 89
- `route_287_investigation.ipynb` - US Route 287
- `route_491_investigation.ipynb` - US Route 491

### Specialized Notebooks

#### `rmi_vs_inrix_comparison.ipynb`
Two-way comparison focusing on Google RMI and Inrix XD

#### `rmi_vs_inrix_comparison_daytime.ipynb`
Same as above but filtered to daytime hours only

#### `non_highway_routes_analysis.ipynb`
Analysis of non-highway routes

#### `data_reliability_analysis.ipynb`
General data quality and reliability metrics

#### `bigquery_analysis.ipynb`
Exploratory BigQuery data analysis

## Key Findings

### Data Reliability (September 2025 - 30 days)

**Route-Level (5-minute aggregated data)**:
- **Google RMI**: 100.0% delivery rate (excellent)
- **Inrix XD**: 100.0% delivery rate (excellent)
- **ATMS Detector**: 99.98% delivery rate (excellent)

**Segment-Level (native intervals)**:
- **Google RMI**: 98.8% delivery rate (good)
- **Inrix XD**: 117.3% delivery rate (excellent - more frequent updates than expected)
- **ATMS Detector**: 85.3% delivery rate (fair - some missing 30-second readings)

### Cross-Source Agreement

**Best Agreement**: Google RMI vs Inrix XD (r=0.841)
- Strong correlation at segment level
- Both provide segment-level data
- Similar measurement approaches

**Moderate Agreement**: ATMS vs Google RMI (r=0.740)
- Different measurement types (point vs segment)
- Geographic matching challenges

**Weaker Agreement**: ATMS vs Inrix XD (r=0.673)
- Point-to-segment comparison
- Different sampling frequencies

### Speed Characteristics

**Mean Speeds** (across analyzed segments):
- ATMS Detector: 71.86 mph
- Google RMI: 71.72 mph
- Inrix XD: 67.72 mph

**Observation**: Inrix XD tends to report slightly lower speeds on average (bias of ~4 mph).

## Data Tables

### Source Tables

| Source | Dataset | Table | Description |
|--------|---------|-------|-------------|
| Google RMI | `cdot-adap-wb-prod.rmi_analysis` | `historical_travel_time_20251110` | Raw RMI travel time data |
| Inrix XD | `cdot-adap-prod.rtdh_standard` | `inrix_xd_speed_standard_v1` | Raw Inrix XD speed data |
| ATMS Detector | `cdot-adap-prod.rtdh_standard` | `atms_detector_standard_v4` | Raw detector readings |

### Analysis Tables

| Dataset | Table | Description |
|---------|-------|-------------|
| `cdot-adap-wb-prod.rmi_analysis` | `analysis_raw_data_results` | 5-minute aggregated data from all sources |
| `cdot-adap-wb-prod.rmi_analysis` | `source_route_segments_devices` | Mapping of segments/detectors to routes |

### Key Columns in `analysis_raw_data_results`

- `source`: Data source ('Google RMI', 'Inrix XD', 'ATMS Detector')
- `route_id`: Route identifier ('25', '70', etc.)
- `timestamp_bucket`: 5-minute time bucket
- `time_window`: Aggregation window ('5 minute')
- `route_avg_speed`: Average speed for the route (mph)
- `route_avg_traveltime`: Average travel time (seconds)
- `distance`: Route distance (miles)
- `record_count`: Number of raw records aggregated

## Analysis Period

Most notebooks analyze data from **September 1-30, 2025** (30 days), though this can be customized.

## Development Notes

For technical implementation details and BigQuery optimization tips, see:
- [`DEVELOPER_NOTES.md`](DEVELOPER_NOTES.md) - Data loading strategies and performance tips

## Contributing

To add a new analysis:

1. Create a new Jupyter notebook in the root directory
2. Follow the established pattern:
   - Import libraries (pandas, numpy, matplotlib, seaborn, bigquery)
   - Define analysis parameters (dates, routes, segments)
   - Load data from BigQuery (see `DEVELOPER_NOTES.md` for optimization tips)
   - Perform analysis
   - Create visualizations
   - Export results to CSV
3. Update this README with a description of the new notebook

## License

[Specify license here]

## Contact

[Specify contact information here]

## Acknowledgments

- Colorado Department of Transportation (CDOT)
- Google Route Monitoring Intelligence (RMI)
- Inrix
- ATMS Detector Teams
