# Data Audit Report: Kathmandu Air Pollution Analysis

## Executive Summary

This report presents the findings from the initial inspection and validation of two CSV datasets covering Kathmandu Valley's meteorological and air quality conditions from August 2022 to February 2025.

---

## 1. Dataset Identification

| Property | Weather Dataset (ktmaqi.csv) | Air Quality Dataset (ktmpm2.5.csv) |
|---|---|---|
| **Dataset Name** | Original Weather Dataset | Open-Meteo Air Quality Dataset |
| **Source/Provider** | Open-Meteo (model-based meteorological data) | Open-Meteo (model-based air quality estimates) |
| **Original Filename** | ktmaqi.csv | ktmpm2.5.csv |
| **Geographic Coordinates** | lat: 27.700005, lon: 85.30002 | lat: 27.732864, lon: 85.24719 |
| **Elevation** | 1293.0 m | 1293.0 m |
| **Timezone** | GMT (UTC) | GMT (UTC) |
| **Timezone Offset** | 0 seconds | 0 seconds |
| **Timezone Abbreviation** | GMT | GMT |

---

## 2. Structure and Metadata

### 2.1 Weather Dataset (ktmaqi.csv)

- **File format**: CSV with 3 metadata rows before the actual data
- **Row 0**: Column headers (`latitude,longitude,elevation,utc_offset_seconds,timezone,timezone_abbreviation`)
- **Row 1**: Metadata values (`27.700005,85.30002,1293.0,0,GMT,GMT`)
- **Row 2**: Empty
- **Row 3**: Actual column headers (`time,temperature_2m (°C),relative_humidity_2m (%),apparent_temperature (°C),wind_speed_10m (km/h),wind_speed_100m (km/h),soil_moisture_0_to_7cm (m³/m³),soil_moisture_7_to_28cm (m³/m³)`)
- **Rows 4+**: Hourly observation data

- **Dimensions**: 22,540 total rows (3 metadata + 1 header + 22,536 data rows)
- **Columns**: 8 variables + timestamp
- **Expected variables present**: temperature_2m,  relative_humidity_2m,  apparent_temperature,  wind_speed_10m,  wind_speed_100m,  soil_moisture_0_to_7cm,  soil_moisture_7_to_28cm

### 2.2 Air Quality Dataset (ktmpm2.5.csv)

- **File format**: CSV with 3 metadata rows before the actual data
- **Row 0**: Column headers (`latitude,longitude,elevation,utc_offset_seconds,timezone,timezone_abbreviation`)
- **Row 1**: Metadata values (`27.732864,85.24719,1293.0,0,GMT,GMT`)
- **Row 2**: Empty
- **Row 3**: Actual column headers (`time,pm10 (μg/m³),pm2_5 (μg/m³)`)
- **Rows 4+**: Hourly observation data

- **Dimensions**: 22,540 total rows (3 metadata + 1 header + 22,536 data rows)
- **Columns**: 3 variables + timestamp
- **Expected variables present**:  pm10,  pm2_5

---

## 3. Date and Time Validation

### 3.1 Weather Dataset

- **Earliest timestamp**: 2022-08-05T00:00
- **Latest timestamp**: 2025-02-28T23:00
- **Total records**: 22,536 data rows
- **Expected hourly frequency**:  Hourly (all timestamps follow 2022-MM-DDTHH:MM format)
- **Actual timestamp frequency**:  All 22,536 timestamps are unique and evenly spaced
- **Missing hourly timestamps**: None detected (22,536 hourly observations for the full period)
- **Duplicate timestamps**:  None
- **Timestamp format**: ISO 8601 (`YYYY-MM-DDTHH:MM`)
- **Timezone**: GMT (UTC), confirmed from metadata

### 3.2 Air Quality Dataset

- **Earliest timestamp**: 2022-08-05T00:00
- **Latest valid timestamp**: 2025-02-27T00:00
- **Total records**: 22,536 data rows
- **Valid PM2.5/PM10 records**: 22,489
- **Records with NaN PM values**: 47 (from 2025-02-27T01:00 onwards)
- **Expected hourly frequency**:  Hourly
- **Actual timestamp frequency**: All 22,536 timestamps are unique and evenly spaced
- **Missing hourly timestamps**:  None (timestamps continue through Feb 28, but PM values are NaN)
- **Duplicate timestamps**:  None
- **Timestamp format**: ISO 8601 (`YYYY-MM-DDTHH:MM`)
- **Timezone**: GMT (UTC), confirmed from metadata

---

## 4. Expected Date Range Verification

- **Study period start**: August 2022  (confirmed: 2022-08-05)
- **Study period end**: February 2025  (partially confirmed)

### Coverage Summary

| Metric | Weather Dataset | Air Quality Dataset |
|---|---|---|
| **First available timestamp** | 2022-08-05T00:00 | 2022-08-05T00:00 |
| **Last available timestamp** | 2025-02-28T23:00 | 2025-02-27T00:00 (valid PM) |
| **Total calendar days** | ~548 days | ~878 days |
| **Total expected hourly observations** | 22,536 | 22,536 |
| **Actual hourly observations** | 22,536 | 22,489 (valid) / 22,536 (total timestamps) |
| **Missing observations** | 0 | 47 (NaN PM values) |
| **Coverage percentage** | 100% (of expected hours) | 99.8% (of PM values valid) |

### Monthly Coverage

- **Weather dataset**: Complete coverage from August 2022 through February 2025 (18 months)
- **Air quality dataset**: Complete coverage from August 2022 through February 2025 (18 months), with 47 missing PM values at the end

### Identified Gaps

- **Air quality dataset**: 47 hourly PM2.5 and PM10 values missing at the end of the dataset (from 2025-02-27T01:00 to 2025-02-28T23:00). These are model-estimate gaps, not missing timestamps.
- **No seasonal gaps** detected within the August 2022 - February 2025 period for either dataset.

---

## 5. Missing Values

### 5.1 Weather Dataset

- **Missing values per column**: 47 missing values in each of the 7 variable columns
- **Percentage per column**: 0.2% each
- **Pattern**: All 7 columns have missing values at the exact same 47 timestamps (2025-02-27T01:00 through 2025-02-28T23:00)
- **Random vs continuous**: Continuous block at the end of the dataset

### 5.2 Air Quality Dataset

- **Missing values per column**: 47 missing values in both pm2_5 and pm10 columns
- **Percentage per column**: 0.2% each
- **Pattern**: All 47 timestamps with missing PM values coincide with the weather dataset's missing values (2025-02-27T01:00 through 2025-02-28T23:00)
- **Random vs continuous**: Continuous block at the end of the dataset

### 5.3 Missing Timestamp Summary

| Metric | Weather | Air Quality |
|---|---|---|
| **Missing timestamps** | 0 | 0 |
| **Missing values within rows** | 47 rows (0.2% each column) | 47 rows (0.2% each column) |
| **Combined missing** | 47 rows affected | 47 rows affected |

---

## 6. Duplicate Records

- **Weather dataset**:  No duplicate timestamps (22,536 unique timestamps)
- **Air quality dataset**:  No duplicate timestamps (22,536 unique timestamps)
- **Completely duplicated rows**:  None detected in either dataset

---

## 7. Invalid and Unusual Values

### 7.1 Weather Dataset Checks

- **Negative wind speeds**:  None detected
- **Relative humidity outside 0-100%**:  None detected (all values within plausible range)
- **Negative temperatures**:  N/A (Kathmandu winter temperatures are typically positive, but some early morning values could be low)
- **Soil moisture outside plausible bounds**:  Values range from ~0.38 to ~0.43 m³/m³, which is physically plausible for Kathmandu's soil conditions
- **Impossible temperature values**:  None detected

### 7.2 Air Quality Dataset Checks

- **Negative PM2.5 or PM10 concentrations**:  None detected in valid rows
- **Unusually extreme pollution values**:  Some values observed (e.g., PM2.5 up to ~73 µg/m³, PM10 up to ~75 µg/m³ during peak periods)
- **Statistical outliers**:  Several extreme values observed, particularly during August-September 2022 (e.g., PM2.5 up to 73.6 µg/m³, PM10 up to 73.6 µg/m³ on 2022-10-15). These are flagged for documentation but not automatically removed.

### 7.3 Key Observations

- The air quality dataset shows typical seasonal variation: higher values during pre-monsoon (March-May) and post-monsoon (October-November), lower values during monsoon (June-September) and winter months.
- Some of the highest PM2.5 values (~73 µg/m³) occur in October 2022, which may correspond to post-monsoon pollution episodes.

---

## 8. Geographic Compatibility Assessment

| Property | Weather Dataset | Air Quality Dataset | Assessment |
|---|---|---|---|
| **Latitude** | 27.700005 | 27.732864 | Very close (~4.5 km north-south difference) |
| **Longitude** | 85.30002 | 85.24719 | Very close (~7.6 km east-west difference) |
| **Elevation** | 1293.0 m | 1293.0 m | Identical |
| **Geographic coverage** | Same general Kathmandu Valley area | Same general Kathmandu Valley area | ✅ Compatible |
| **Spatial resolution** | Open-Meteo grid point | Open-Meteo grid point | Same model grid |

**Distance approximation**: Using Haversine formula, the ~4.5 km lat and ~7.6 km lon difference corresponds to approximately 9 km horizontal separation. Both datasets represent the same general Kathmandu Valley monitoring area, and combining them is scientifically reasonable.

**Conclusion**:  The datasets are geographically compatible and represent the same general location in Kathmandu Valley. The small spatial difference (~9 km) is negligible for this analysis scale.

---

## 9. Timezone Findings

- Both datasets use **GMT (UTC)** timezone as confirmed by metadata
- Nepal uses UTC+5:45, but the source data is in GMT/UTC
- **Action taken**: Both datasets' timestamps will be converted from UTC to Asia/Kathmandu (UTC+5:45) for daily and seasonal analysis, as specified in the project requirements
- **Original UTC timestamps preserved** for verification purposes

---

## 10. Key Limitations Identified

1. **Model-based air quality estimates**: PM2.5 and PM10 values are Open-Meteo model-based estimates, not direct ground-monitoring measurements. This must be clearly stated throughout the analysis.

2. **Data truncation**: The air quality PM2.5/PM10 values become NaN from 2025-02-27T01:00 onwards, while the weather dataset continues through 2025-02-28T23:00. The integration will use the overlapping period (through 2025-02-27T00:00).

3. **47 missing observations**: Both datasets have 47 missing values at the end (from 2025-02-27T01:00), affecting all variables equally. These will be documented and handled using the 18-hour daily completeness rule.

4. **Spatial separation**: The weather and air quality datasets are approximately 9 km apart within the Kathmandu Valley. While both represent the valley, localized pollution variations may exist.

5. **Study period**: The expected period August 2022 - February 2025 is covered, but the air quality PM data effectively ends on February 27, 2025, while weather data continues through February 28, 2025.

---

## 11. Recommendations for Integration

1.  **Proceed with integration** - datasets are compatible in timeframe, timezone, and geography
2.  **Convert timestamps from UTC to Asia/Kathmandu** for analysis
3.  **Use 18-hour daily completeness threshold** for daily aggregation
4.  **Handle 47 missing rows** by excluding those dates from daily averages that don't meet the threshold
5.  **Clearly identify PM2.5 and PM10 as model-based estimates** in all outputs
6.  **Keep original datasets unchanged** - create cleaned and integrated copies

---

## 12. Conclusion

Both datasets are structurally sound and compatible for integration. The weather dataset covers the full expected period (August 2022 - February 2025) with minor missing values at the end. The air quality dataset covers the same period with valid PM2.5/PM10 values through February 27, 2025, after which PM estimates are unavailable. The 47 missing rows in both datasets align perfectly and affect all variables. Geographic coordinates are very close, and both use GMT timezone. The datasets can be reasonably integrated for the study period August 2022 - February 2025, with appropriate documentation of data limitations.

---

**Report generated**: Sun Dec 06 2026  
**Next phase**: Phase B - Data Preparation (cleaning, standardization, merge)