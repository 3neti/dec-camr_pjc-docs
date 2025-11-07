# Demand Report

## 📋 Overview

The **Demand Report** calculates power demand (kW) for hourly or 15-minute intervals. Unlike consumption reports which show energy (kWh), this report shows instantaneous power demand for peak load analysis and demand charge calculations.

**Controller:** `app/Http/Controllers/DemandReportController.php`  
**Purpose:** kW demand analysis for billing and load management  
**Template:** `public/template/Meter Demand.xlsx`  
**Output:** Excel (.xlsx) file

---

## 🎯 Key Features

### 1. Interval Selection
- **Hourly** - Average kW per hour
- **15-minute** - Interval demand (standard for utility billing)

### 2. Demand Calculation Formula

```php
// kW Demand = (Energy / Time) × 60 × Multiplier
$kw_demand = (60 / $total_intervaltime) * ($_wh_total) * $meter_multiplier;

// Example:
// Energy consumed: 10 kWh in 15 minutes
// kW Demand = (60/15) × 10 × 1 = 40 kW
```

**Why this formula?**
- Energy in kWh over interval time
- Normalized to 1 hour (× 60 / interval_minutes)
- Applied meter multiplier

###3. Peak Demand Tracking
- Identifies maximum demand in period
- Used for utility demand charges
- Critical for load management

---

## 🔧 Implementation

### 15-Minute Demand

**Interval Logic:**
```php
// Start: -5 minutes buffer
$interval_start = $datetime - 5 minutes;

// End: +14 minutes
$interval_end = $datetime + 14 minutes;

// Example: 10:00 interval covers 09:55 to 10:14
```

### Demand Calculation

```php
$raw_query = "SELECT 
    (SELECT `wh_total` FROM `meter_data` 
     WHERE `location`= ? and `datetime`<= ? and `meter_id`= ? 
     ORDER BY `datetime` DESC LIMIT 0,1) as `min_wh_total`,
    (SELECT `datetime` FROM `meter_data` 
     WHERE `location`=? and `datetime`<=? and `meter_id`=? 
     ORDER BY `datetime` DESC LIMIT 0,1) as `min_datetime`,
    (SELECT `wh_total` FROM `meter_data` 
     WHERE `location`=? and `datetime`>=? and `meter_id`=? 
     LIMIT 0,1) AS `max_wh_total`,
    (SELECT `datetime` FROM `meter_data` 
     WHERE `location`= ? and `datetime`>= ? and `meter_id`= ? 
     LIMIT 0,1) AS `max_datetime`";

// Calculate interval time
$to_time = strtotime($min_datetime);
$from_time = strtotime($max_datetime);
$total_intervaltime = round((abs($to_time - $from_time)) / 60, 0);

// Calculate kW demand
$_wh_total = $max_wh_total - $min_wh_total;
$kw_demand = number_format((60/$total_intervaltime) * ($_wh_total) * $meter_multiplier, 2, '.', '');
```

---

## 📊 Excel Report Structure

### Columns

| Column | Description | Example |
|--------|-------------|---------|
| # | Row number | 1 |
| Interval | Timestamp | 2024-11-07 10:00:00 |
| Min Datetime | Start reading time | 2024-11-07 09:55:12 |
| Min Reading | Start energy (kWh) | 1,450,000.00 |
| Max Datetime | End reading time | 2024-11-07 10:14:45 |
| Max Reading | End energy (kWh) | 1,450,040.00 |
| Multiplier | CT/PT ratio | 20 |
| kW Demand | Calculated demand | 128.00 |

---

## 💡 Usage Examples

### 1. Peak Demand Identification
**Objective:** Find maximum kW for demand charges  
**Interval:** 15-minute  
**Date Range:** 1 month  
**Analysis:** Sort by kW descending → identify peak demand period

### 2. Load Management
**Objective:** Reduce peak demand  
**Interval:** Hourly  
**Date Range:** 1 week  
**Analysis:** Identify consistently high-demand hours → shift loads

### 3. Capacity Planning
**Objective:** Determine transformer sizing  
**Interval:** 15-minute  
**Date Range:** 1 year  
**Analysis:** Find absolute maximum demand + 20% safety margin

---

## 🐛 Troubleshooting

### Zero Demand Values
**Cause:** Both readings are same (no consumption)

**Solution:** Check if meter is active and gateway is online

### Unrealistic High Demand
**Cause:** Incorrect multiplier or data gap

**Solution:** Verify meter_multiplier, check for missing readings

---

## 📚 Related Documentation

- [Consumption Report](consumption-report.md) - kWh consumption analysis
- [SAP Report](sap-report.md) - Monthly billing
- [Database Schema](../database-schema.md) - meter_data structure

---

**Controller:** DemandReportController  
**Intervals:** Hourly or 15-minute  
**Template:** Meter Demand.xlsx  
**Key Metric:** kW (power), not kWh (energy)  
**Output:** Excel (.xlsx)
