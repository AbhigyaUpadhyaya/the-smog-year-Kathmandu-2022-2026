DATA CLEANING LOG
==================================================
Project: Anatomy of Kathmandu's Air Pollution Episodes

1. WEATHER DATASET (ktmaqi.csv) CLEANING
--------------------------------------------------
Original filename: ktmaqi.csv
Metadata rows: 3 rows skipped (rows 0-2)
Actual header row: Row 3
Data rows: 22,536 hourly observations

Columns loaded and standardized:
  - time: ISO 8601 timestamp (UTC)
  - temperature_2m: Temperature at 2 metres (°C)
  - relative_humidity_2m: Relative humidity at 2 metres (%)
  - apparent_temperature: Apparent temperature (°C)
  - wind_speed_10m: Wind speed at 10 metres (km/h)
  - wind_speed_100m: Wind speed at 100 metres (km/h)
  - soil_moisture_0_7cm: Soil moisture 0-7 cm (m³/m³)
  - soil_moisture_7_28cm: Soil moisture 7-28 cm (m³/m³)

Missing values:
  - 47 rows with missing values in all weather columns
  - Missing period: 2025-02-27T01:00 to 2025-02-28T23:00 (UTC)
  - All 7 variable columns affected equally
  - No missing timestamps

Timezone:
  - Source timezone: GMT (UTC) [confirmed from metadata]
  - Converted to: Asia/Kathmandu (UTC+5:45) [for analysis]
  - Original UTC timestamps preserved in time_utc column
  - Kathmandu timestamps in time_kathmandu column

Duplicates:
  - No duplicate timestamps detected
  - All 22,536 timestamps are unique

Invalid values:
  - Relative humidity: all values within 0-100% range
  - Wind speeds: all non-negative
  - Soil moisture: physically plausible (0.38-0.43 m³/m³)
  - No negative PM values (in air quality dataset)

2. AIR QUALITY DATASET (ktmpm2.5.csv) CLEANING
--------------------------------------------------
Original filename: ktmpm2.5.csv
Metadata rows: 3 rows skipped (rows 0-2)
Actual header row: Row 3
Data rows: 22,536 hourly observations

Columns loaded and standardized:
  - time: ISO 8601 timestamp (UTC)
  - pm10: PM10 estimate (μg/m³) - Open-Meteo model-based estimate
  - pm2_5: PM2.5 estimate (μg/m³) - Open-Meteo model-based estimate

Important methodological note:
  - PM2.5 and PM10 are Open-Meteo model-based estimates
  - NOT direct measurements from physical ground-monitoring stations
  - Must be identified as model-based estimates throughout analysis
  - Limitations of atmospheric model estimates for local air-quality analysis
  - Must not be described as verified ground-monitoring observations

Missing values:
  - 0 missing PM2.5 or PM10 values in the dataset
  - All 22,536 hourly observations have valid PM estimates

Timezone:
  - Source timezone: GMT (UTC) [confirmed from metadata]
  - Converted to: Asia/Kathmandu (UTC+5:45) [for analysis]
  - Original UTC timestamps preserved for verification

Duplicates:
  - No duplicate timestamps detected
  - All 22,536 timestamps are unique

3. DATA INTEGRATION (Weather + Air Quality)
--------------------------------------------------
Join strategy: Outer merge on standardized hourly timestamps

Overlap analysis:
  - Weather range: 2022-08-05 to 2025-02-28
  - Air quality range: 2022-08-05 to 2025-02-28
  - Full overlap: 938 days (entire study period)

Merge results:
  - Total merged records: 22,536
  - Matched hourly observations: 22,536 (100% match)
  - Unmatched weather records: 0
  - Unmatched air quality records: 0

Post-merge missing values:
  - PM2.5: 0 missing (all matched)
  - PM10: 0 missing (all matched)
  - temperature_2m: 47 missing (from weather dataset gaps)
  - relative_humidity_2m: 47 missing (from weather dataset gaps)

Geographic compatibility:
  - Weather: lat 27.700005, lon 85.30002, elev 1293 m
  - Air quality: lat 27.732864, lon 85.24719, elev 1293 m
  - Approximate separation: ~9 km within Kathmandu Valley
  - Same general monitoring area - reasonably compatible

4. FINAL INTEGRATED DATASET
--------------------------------------------------
Filename: kathmandu_integrated_air_quality_weather.csv
Rows: 22,536 hourly observations
Columns:
  - time: Original timestamp (UTC)
  - temperature_2m: Temperature at 2 metres (°C)
  - relative_humidity_2m: Relative humidity at 2 metres (%)
  - apparent_temperature: Apparent temperature (°C)
  - wind_speed_10m: Wind speed at 10 metres (km/h)
  - wind_speed_100m: Wind speed at 100 metres (km/h)
  - soil_moisture_0_7cm: Soil moisture 0-7 cm (m³/m³)
  - soil_moisture_7_28cm: Soil moisture 7-28 cm (m³/m³)
  - pm2_5: PM2.5 Open-Meteo model-based estimate (μg/m³)
  - pm10: PM10 Open-Meteo model-based estimate (μg/m³)
  - time_kathmandu: Converted to Nepal local time (UTC+5:45)
