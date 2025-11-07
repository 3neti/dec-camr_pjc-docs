# Consumption Report

## 📋 Overview

The **Consumption Report** calculates energy consumption over hourly or daily intervals by comparing start and end meter readings. Unlike raw data which shows all readings, this report summarizes consumption per interval for easier analysis.

**Controller:** `app/Http/Controllers/ConsumptionReportController.php`  
**Purpose:** Hourly or daily consumption summaries  
**Template:** `public/template/Meter Consumption.xlsx`  
**Output:** Excel (.xlsx) file

---

## 🎯 Key Features

### 1. Interval Selection
- **Hourly** - 1-hour consumption blocks (e.g., 00:00-01:00, 01:00-02:00)
- **Daily** - 24-hour consumption blocks (e.g., Day 1, Day 2)

### 2. Consumption Calculation
```php
// For each interval
$KWh = (max_wh_total - min_wh_total) * meter_multiplier;
```

**Logic:**
- Find **first reading** at start of interval
- Find **last reading** at end of interval
- Calculate difference × multiplier

### 3. Supports Both Electric & Water Meters
- **Electric Meters:** Reports kWh
- **Water/Gas Meters:** Reports cum (cubic meters)

---

## 🔧 Implementation

### Hourly Consumption

**Interval Logic:**
```php
// Start: -5 minutes buffer
$hourly_start = $hourly - 5 minutes;

// End: +55 minutes 
$hourly_end = $hourly + 55 minutes;

// Example: 10:00 interval covers 09:55 to 10:55
```

### Daily Consumption

**Interval Logic:**
```php
// Start: -5 minutes buffer
$daily_start = $daily_date - 5 minutes;

// End: +1435 minutes (23 hours 55 minutes)
$daily_end = $daily_date + 1435 minutes;

// Example: Nov 7 covers Nov 6 23:55 to Nov 7 23:55
```

### Query

```php
$raw_query = "SELECT 
    a.`meter_id` AS meter_id, 
    a.`datetime` AS min_datetime, 
    a.`wh_total` AS min_wh_total,
    b.`datetime` AS max_datetime,
    b.`wh_total` AS max_wh_total
FROM meter_data a
USE INDEX(meter_data_index)
INNER JOIN meter_data b
WHERE 
    a.meter_id = ? AND 
    a.location = ? AND 
    a.`datetime` >= ? AND 
    b.meter_id = ? AND 
    b.`datetime` >= ? LIMIT 0,1";
```

---

## 📊 Excel Report Structure

### Header
- Customer Name
- Meter ID
- Building Description
- Building Code
- Start Date/Time
- End Date/Time
- Gateway S/N

### Columns

| Column | Description | Example |
|--------|-------------|---------|
| # | Row number | 1 |
| Interval | Hour or day | 2024-11-07 10:00:00 |
| Min Datetime | First reading timestamp | 2024-11-07 09:55:12 |
| Min Reading | First reading value | 1,450,000.000 |
| Max Datetime | Last reading timestamp | 2024-11-07 10:50:45 |
| Max Reading | Last reading value | 1,450,125.000 |
| Multiplier | CT/PT ratio | 20 |
| kWh/cum | Consumption | 2,500.000 |

---

## 💡 Usage Examples

### Peak Demand Analysis
**Objective:** Find highest consumption hours  
**Interval:** Hourly  
**Date Range:** 1 week  
**Analysis:** Sort by kWh descending to find peak hours

### Monthly Consumption Trend
**Objective:** Daily consumption pattern  
**Interval:** Daily  
**Date Range:** 1 month  
**Analysis:** Plot daily consumption to identify trends

---

## 📚 Related Documentation

- [Demand Report](demand-report.md) - kW demand instead of kWh
- [RAW Report](raw-report.md) - Detailed 15-minute data
- [SAP Report](sap-report.md) - Monthly billing

---

**Controller:** ConsumptionReportController  
**Intervals:** Hourly (96 records/day) or Daily (30-31 records/month)  
**Template:** Meter Consumption.xlsx  
**Output:** Excel (.xlsx)
