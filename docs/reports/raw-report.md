# RAW Report

## 📋 Overview

The **RAW Report** exports unprocessed meter data with customizable columns for detailed analysis. Unlike the SAP Report which aggregates consumption, this report provides granular 15-minute interval data with all electrical parameters.

**Controller:** `app/Http/Controllers/RAWReportController.php`  
**Purpose:** Export raw time-series meter data for analysis  
**Template:** `public/template/Raw Data.xlsx`  
**Output:** Excel (.xlsx) file

---

## 🎯 Purpose & Use Cases

### Primary Use Cases
- **Energy Audits** - Detailed consumption analysis
- **Power Quality Studies** - Voltage sags, harmonics, phase imbalance
- **Load Profile Analysis** - 15-minute demand curves
- **Billing Verification** - Validate monthly bills
- **Troubleshooting** - Diagnose meter or electrical issues

---

## 🔑 Key Features

### 1. Customizable Column Selection
Users can select which data columns to export:

| Column Set | Parameters | Use Case |
|------------|-----------|----------|
| **Set 1: Voltages** | `vrms_a`, `vrms_b`, `vrms_c` | Voltage monitoring |
| **Set 2: Currents** | `irms_a`, `irms_b`, `irms_c` | Load balancing |
| **Set 3: Power** | `freq`, `pf`, `watt`, `va`, `var` | Power quality |
| **Set 4: Energy** | `wh_del`, `wh_rec`, `wh_net`, `wh_total` | Always included |
| **Set 5: Reactive** | `varh_neg`, `varh_pos`, `varh_net`, `varh_total`, `vah_total` | Reactive energy |
| **Set 6: Demand** | `max_rec_kw_dmd`, `max_rec_kw_dmd_time` | Demand tracking |
| **Set 7: System** | `soft_rev`, `mac_addr` | Gateway info |

### 2. Flexible Date Range
- Select start date + time
- Select end date + time
- Supports: hours, days, weeks, months

### 3. Excel Template with Meter Info Header
```
Customer Name: Tenant Shop A
Meter ID:      METER-001
Building:      NW
Description:   North Wing
Start Date:    2024-11-01 00:00:00
End Date:      2024-11-07 23:59:59
Gateway S/N:   RTU-001
Usage Type:    Electric Meter
```

---

## 🔧 Implementation

### Key Method: generate_raw_report()

**Request Parameters:**
- `site_id` - Building ID (required)
- `meter_id` - Meter name (required)
- `start_date` - Start date (required)
- `start_time` - Start time (required)
- `end_date` - End date (required)
- `end_time` - End time (required)
- `cols_set1` to `cols_set7` - Boolean flags for column sets

**Dynamic Column Building:**
```php
$cols_set1 = $request->cols_set1;
if($cols_set1=='true'){ 
    $column_set1 = "`vrms_a`,`vrms_b`,`vrms_c`,"; 
}else{ 
    $column_set1 = ""; 
}

// Repeat for sets 2-7...

$_custom_column = "`datetime`,`wh_del`,`wh_rec`,`wh_net`,`wh_total`,$column_set1$column_set2$column_set3$column_set5$column_set6$column_set7";
$custom_column = rtrim($_custom_column, ',');
```

**Query:**
```php
$data = DB::select(
    "SELECT * FROM meter_data USE INDEX (meter_data_index) 
     WHERE meter_id = ? 
       and location = ? 
       and datetime >= ? 
       and datetime <= ? 
     ORDER BY datetime ASC", 
    [$meter_id, $building_code, "$start_date $start_time", "$end_date $end_time"]
);
```

---

## 📊 Excel Report Structure

### Header Section (Rows 2-9)
- Customer Name
- Meter ID
- Building Code
- Building Description
- Start DateTime
- End DateTime
- Gateway S/N
- Usage Type

### Data Section (Row 12+)
Dynamic columns based on user selection.

**Example with all columns:**
```
# | Datetime            | vrms_a | vrms_b | vrms_c | irms_a | ... | kwh_total
--|---------------------|--------|--------|--------|--------|-----|----------
1 | 2024-11-07 00:00:00 | 230.5  | 231.2  | 229.8  | 45.3   | ... | 1500000
2 | 2024-11-07 00:15:00 | 230.7  | 231.0  | 230.1  | 46.2   | ... | 1500125
```

---

## 💡 Usage Examples

### 1. Power Quality Study
**Objective:** Check voltage stability  
**Columns:** datetime, vrms_a/b/c, freq  
**Date Range:** 1 week  
**Analysis:** Plot voltage over time, identify sags/swells

### 2. Load Profile Analysis
**Objective:** 24-hour demand curve  
**Columns:** datetime, watt, pf  
**Date Range:** 1 day  
**Analysis:** Identify peak hours for demand management

### 3. Billing Verification
**Objective:** Validate monthly consumption  
**Columns:** datetime, wh_total  
**Date Range:** 1 month  
**Analysis:** Compare start vs. end reading

---

## 🐛 Troubleshooting

### Large File Size
**Problem:** Excel file > 50MB, slow to open

**Solutions:**
1. Reduce date range
2. Export fewer columns
3. Use CSV instead of Excel
4. Split into multiple reports

### Missing Data
**Problem:** Gaps in timestamp

**Cause:** Gateway offline or meter communication loss

**Solution:** Check gateway status, verify meter communication

---

## 📚 Related Documentation

- [SAP Report](sap-report.md) - Monthly consumption billing
- [Consumption Report](consumption-report.md) - Hourly/daily summaries
- [Database Schema](../database-schema.md) - meter_data table structure

---

**Controller:** RAWReportController  
**Max Records:** ~3,000 per 15-min interval day  
**Template:** Raw Data.xlsx  
**Output:** Excel (.xlsx)
