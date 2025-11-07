# Site Report

## 📋 Overview

The **Site Report** (also called "Building Report") calculates consumption for ALL meters at a site over a custom date range. This provides a comprehensive site-wide consumption summary, useful for monthly billing rollups or building-level energy analysis.

**Controller:** `app/Http/Controllers/SiteReportController.php`  
**Purpose:** Site-wide consumption summary for all meters  
**Template:** `public/template/Site Report ALL.xlsx`  
**Output:** Excel (.xlsx) file

---

## 🎯 Purpose & Use Cases

### Primary Use Cases
- **Monthly Site Billing** - Total consumption for entire building
- **Sub-Metering Validation** - Main meter vs. sum of sub-meters
- **Energy Management** - Track building-wide consumption trends
- **Budget Planning** - Historical consumption for forecasting
- **Tenant Billing Rollup** - Summary of all tenant meters

### How It Differs from Other Reports

| Report Type | Scope | Date Range | Purpose |
|-------------|-------|------------|---------|
| **Site Report** | ALL meters at site | Custom start/end | Site-wide summary |
| SAP Report | Per meter | Monthly (3 periods) | Individual billing |
| Consumption Report | Single meter | Hourly/daily | Detailed analysis |
| Site As-Built | Equipment only | N/A (no data) | Infrastructure inventory |

---

## 🔑 Key Features

### 1. Site-Wide Scope
- Reports ALL active meters at a site in one Excel file
- Includes electric meters OR water meters (filtered by usage_type)
- No need to run report for each meter individually

### 2. Flexible Date Range
- Custom start date + time
- Custom end date + time
- Not limited to monthly cutoffs like SAP Report

### 3. Consumption Calculation
```php
// For each meter:
$KWh = (ending_reading - start_reading) * meter_multiplier;
```

### 4. Usage Type Filtering
- **Electric Meters:** Report shows kWh
- **Water/Gas Meters:** Report shows cum (cubic meters)

---

## 📊 Excel Report Structure

### Columns

| Column | Description | Example |
|--------|-------------|---------|
| # | Row number | 1 |
| Customer Name | Tenant/customer | Tenant Shop A |
| Meter Name | Meter ID | METER-001 |
| Gateway S/N | RTU serial number | RTU-001 |
| Location Code | EE room code | EE-1F |
| Start DateTime | First reading time | 2024-11-01 00:05:12 |
| Start Reading | First reading value | 1,450,000.000 |
| End DateTime | Last reading time | 2024-11-30 23:50:45 |
| End Reading | Last reading value | 1,500,000.000 |
| Multiplier | CT/PT ratio | 20 |
| kWh/cum | Consumption | 1,000,000.000 |

---

## 💡 Usage Examples

### 1. Monthly Site Billing
**Objective:** Calculate total building consumption for utility bill

**Process:**
1. Select site and "Electric Meter"
2. Date range: Nov 1 00:00:00 to Nov 30 23:59:59
3. Run report
4. Sum kWh column → Total site consumption
5. Compare to main utility meter for validation

### 2. Sub-Metering Validation
**Objective:** Verify main meter vs. sum of sub-meters

**Process:**
1. Run Site Report for ALL meters
2. Separate main meters from tenant meters
3. Main Meter Reading: 20,000,000 kWh
4. Sum of Tenant Meters: 19,500,000 kWh
5. Difference: 500,000 kWh (2.5%) → Common areas

---

## 🐛 Troubleshooting

### Missing Meters in Report
**Symptom:** Expected meters not showing

**Causes:**
1. Zero consumption (KWh = 0)
2. No data in date range
3. Wrong usage_type selected
4. Meter status = Inactive

### Incorrect Consumption Values
**Symptom:** Consumption seems wrong

**Causes:**
1. Meter was reset/replaced during period
2. Wrong multiplier
3. Missing data (gaps)

### Mismatch with Utility Bill
**Expected Variance:**
- Common areas (lights, HVAC, elevators)
- Electrical losses (transformers, wiring)
- Typical: 2-5% difference

---

## 📚 Related Documentation

- [SAP Report](sap-report.md) - Individual meter billing with variance
- [Consumption Report](consumption-report.md) - Hourly/daily analysis for single meter
- [Site As-Built](site-as-built.md) - Infrastructure inventory (no data)
- [Database Schema](../database-schema.md) - meter_data table structure

---

**Controller:** SiteReportController  
**Template:** Site Report ALL.xlsx  
**Scope:** All meters at site  
**Date Range:** Flexible (custom start/end)  
**Output:** Excel (.xlsx)
