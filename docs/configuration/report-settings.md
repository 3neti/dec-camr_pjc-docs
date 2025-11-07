# 📊 Report Settings

The CAMR PJC system generates various reports with configurable parameters including cutoff dates, date ranges, export formats, and data aggregation settings. Understanding these configuration options ensures accurate and consistent report generation across the organization.

---

## 📋 Overview

### Report Types

The CAMR system provides seven primary report types:

| Report Type | Purpose | Key Configuration |
|-------------|---------|-------------------|
| **SAP Report** | Monthly billing for SAP integration | Cutoff time: 10:14:59 AM |
| **RAW Report** | Unprocessed meter data export | Customizable columns (40+ parameters) |
| **Site Report** | Site-wide consumption summary | Date range, site selection |
| **Consumption Report** | Hourly/daily kWh analysis | Aggregation level, time period |
| **Demand Report** | kW demand analysis | 15-minute intervals, peak detection |
| **Offline Report** | Equipment health monitoring | Offline threshold: >= 1 day |
| **Site As-Built** | Infrastructure inventory | No time-series data |

### Configuration Locations

Report settings are configured in:

1. **Hardcoded constants** - Critical cutoff times (10:14:59 for SAP)
2. **User interface** - Date range selection, site filters, export format
3. **Controller logic** - Aggregation rules, data transformation
4. **Database** - Historical report generation logs (future enhancement)

---

## 🕐 SAP Report Configuration

### Cutoff Time: 10:14:59 AM

The SAP Report uses a specific cutoff time of **10:14:59 AM** to capture monthly consumption data. This time was chosen to allow a 14-minute buffer after the 10:00 AM cutoff for data processing delays.

**Implementation:**

```php
// File: app/Http/Controllers/SAPReportController.php

// For current month
$start_date = $request->year . '-' . $request->month . '-01 10:14:59';
$end_date = date('Y-m-t', strtotime($start_date)) . ' 10:14:59';

// For previous months (3-period comparison)
$previous_month_start = date('Y-m-01', strtotime('-1 month', strtotime($start_date))) . ' 10:14:59';
$previous_month_end = date('Y-m-t', strtotime($previous_month_start)) . ' 10:14:59';
```

### SAP Report Parameters

| Parameter | Description | Example Value |
|-----------|-------------|---------------|
| **Year** | Reporting year | 2024 |
| **Month** | Reporting month | 01 (January) |
| **Site** | Site ID or "ALL" | 5 or "ALL" |
| **Cutoff Time** | Data cutoff timestamp | 10:14:59 |
| **Comparison Periods** | Number of prior months | 3 (Current, Previous, 2 months ago) |

### Why 10:14:59?

```
10:00:00 - Desired cutoff time
10:00:00 to 10:14:59 - Buffer for:
  - Gateway polling delays (15-minute cycles)
  - Network latency
  - Database write delays
  - Ensures all 10:00 AM data is captured
```

!!! warning "Critical Configuration"
    Do not modify the 10:14:59 cutoff time without consulting with SAP integration team. Changing this value will cause billing discrepancies.

---

## 📅 Date Range Configuration

### User-Selectable Date Ranges

Most reports allow users to specify custom date ranges:

```php
// Standard date range inputs
<input type="date" name="start_date" value="{{ date('Y-m-01') }}">
<input type="date" name="end_date" value="{{ date('Y-m-d') }}">

// Controller validation
$request->validate([
    'start_date' => 'required|date',
    'end_date' => 'required|date|after_or_equal:start_date'
]);

// Query with date range
$data = MeterDataModel::whereBetween('datetime', [$start_date, $end_date])
    ->where('meter_id', $meter_id)
    ->get();
```

### Date Range Presets

Common date range shortcuts:

| Preset | Start Date | End Date |
|--------|------------|----------|
| **Today** | Today 00:00:00 | Today 23:59:59 |
| **Yesterday** | Yesterday 00:00:00 | Yesterday 23:59:59 |
| **This Week** | Monday 00:00:00 | Today 23:59:59 |
| **This Month** | 1st of month 00:00:00 | Today 23:59:59 |
| **Last Month** | 1st of last month 00:00:00 | Last day of last month 23:59:59 |

---

## 🔧 RAW Report Configuration

### Customizable Columns

The RAW Report supports 40+ parameters for export. Users can select which columns to include:

```php
// Available parameters
$available_columns = [
    'datetime',           // Timestamp
    'meter_id',           // Meter identifier
    'meter_name',         // Meter name
    'site_name',          // Site name
    'building_name',      // Building name
    'location_name',      // Meter location
    'voltage_l1',         // Line 1 voltage (V)
    'voltage_l2',         // Line 2 voltage (V)
    'voltage_l3',         // Line 3 voltage (V)
    'current_l1',         // Line 1 current (A)
    'current_l2',         // Line 2 current (A)
    'current_l3',         // Line 3 current (A)
    'active_power',       // Active power (kW)
    'reactive_power',     // Reactive power (kVAR)
    'apparent_power',     // Apparent power (kVA)
    'active_energy',      // Active energy (kWh)
    'reactive_energy',    // Reactive energy (kVARh)
    'power_factor',       // Power factor
    'frequency',          // Frequency (Hz)
    'demand_kw',          // Demand (kW)
    'max_demand_kw',      // Maximum demand (kW)
    // ... 20+ more parameters
];

// User selection (checkboxes)
$selected_columns = $request->input('columns', ['datetime', 'meter_name', 'active_power', 'active_energy']);

// Build SELECT query dynamically
$query = MeterDataModel::select($selected_columns);
```

### Export Formats

| Format | Extension | MIME Type | Use Case |
|--------|-----------|-----------|----------|
| **Excel (XLSX)** | .xlsx | application/vnd.openxmlformats-officedocument.spreadsheetml.sheet | Data analysis, charts |
| **CSV** | .csv | text/csv | Import to other systems |
| **PDF** | .pdf | application/pdf | Reports, documentation |

**Implementation:**

```php
// File: app/Http/Controllers/RAWReportController.php

use Maatwebsite\Excel\Facades\Excel;
use App\Exports\RAWReportExport;

// Excel export
return Excel::download(new RAWReportExport($data), 'raw_report.xlsx');

// CSV export
return Excel::download(new RAWReportExport($data), 'raw_report.csv', \Maatwebsite\Excel\Excel::CSV);

// PDF export (requires dompdf or similar)
$pdf = PDF::loadView('reports.raw_report_pdf', compact('data'));
return $pdf->download('raw_report.pdf');
```

---

## 📈 Consumption Report Configuration

### Aggregation Levels

```php
// Aggregation options
$aggregation_options = [
    'hourly'  => 'Hourly (96 data points per day)',
    'daily'   => 'Daily (1 data point per day)',
    'weekly'  => 'Weekly (7-day periods)',
    'monthly' => 'Monthly (calendar months)'
];

// Aggregation query (daily example)
$consumption = MeterDataModel::selectRaw('
        DATE(datetime) as date,
        meter_id,
        MAX(active_energy) - MIN(active_energy) as daily_consumption
    ')
    ->whereBetween('datetime', [$start_date, $end_date])
    ->groupBy('date', 'meter_id')
    ->get();
```

### Calculation Methods

| Method | Formula | Use Case |
|--------|---------|----------|
| **Difference** | MAX(kWh) - MIN(kWh) | Daily/hourly consumption |
| **Sum** | SUM(kWh_diff) | Aggregating intervals |
| **Average** | AVG(kW) | Average demand |
| **Peak** | MAX(kW) | Peak demand |

---

## ⚡ Demand Report Configuration

### 15-Minute Interval Logic

Demand reports analyze kW demand in 15-minute intervals:

```php
// Group by 15-minute intervals
$demand = MeterDataModel::selectRaw('
        DATE_FORMAT(datetime, "%Y-%m-%d %H:%i") as interval_time,
        FLOOR(MINUTE(datetime) / 15) as interval_slot,
        AVG(active_power) as avg_demand,
        MAX(active_power) as peak_demand
    ')
    ->whereBetween('datetime', [$start_date, $end_date])
    ->groupBy('interval_time', 'interval_slot')
    ->get();
```

### Peak Demand Detection

```php
// Find peak demand for the period
$peak_demand = MeterDataModel::select('datetime', 'active_power as demand_kw')
    ->where('meter_id', $meter_id)
    ->whereBetween('datetime', [$start_date, $end_date])
    ->orderBy('active_power', 'DESC')
    ->first();

echo "Peak Demand: {$peak_demand->demand_kw} kW at {$peak_demand->datetime}";
```

---

## 🔴 Offline Report Configuration

### Offline Threshold

Meters are considered offline if `DATEDIFF(NOW(), last_log_update) >= 1` (24 hours or more):

```php
// File: app/Http/Controllers/OfflineReportController.php

$offline_meters = MeterModel::selectRaw('
        meter_id,
        meter_name,
        last_log_update,
        DATEDIFF(NOW(), last_log_update) as days_offline
    ')
    ->whereRaw('DATEDIFF(NOW(), last_log_update) >= 1')
    ->orderBy('days_offline', 'DESC')
    ->get();
```

### Offline Alert Levels

| Days Offline | Severity | Action Required |
|--------------|----------|-----------------|
| **1-2 days** | Warning | Check gateway connection |
| **3-7 days** | Critical | Inspect gateway hardware |
| **> 7 days** | Urgent | On-site maintenance required |

---

## 🏗️ Site As-Built Report Configuration

### Static Configuration Report

The Site As-Built report generates infrastructure documentation with NO time-series data:

```php
// File: app/Http/Controllers/SiteAsBuiltController.php

$site_infrastructure = [
    'site' => SiteModel::find($site_id),
    'gateways' => GatewayModel::where('site_id', $site_id)->get(),
    'meters' => MeterModel::where('site_id', $site_id)->get(),
    'buildings' => BuildingModel::where('site_id', $site_id)->get(),
    'locations' => MeterLocationModel::where('site_id', $site_id)->get()
];

return view('reports.site_as_built', $site_infrastructure);
```

### Report Contents

- Site details (name, address, contact)
- Gateway list (MAC address, IP, model)
- Meter list (meter ID, model, multiplier, location)
- Building hierarchy
- Meter location mapping

---

## 🌐 Web Page Settings

The `web_page_settings` table stores UI customization that affects report headers and branding:

```sql
-- Table: web_page_settings
CREATE TABLE web_page_settings (
    default_web_settings INT NULL DEFAULT 1,
    navigation_header_title VARCHAR(255) NULL DEFAULT 'Lighting Automation System',
    image_logo LONGBLOB,
    header_navigation_width DOUBLE NULL DEFAULT 70,
    login_page_logo_width DOUBLE NULL,
    created_at DATETIME NULL,
    created_by_user_idx INT NULL,
    updated_at DATETIME NULL,
    modified_by_user_idx INT NULL
);
```

**Usage in Reports:**

```php
// Fetch web page settings
$WebPageSettingsdata = WebPageSettingsModel::first();

// Pass to report view
return view('reports.sap_report', compact('data', 'WebPageSettingsdata'));

// In Blade template
<img src="data:image/png;base64,{{ base64_encode($WebPageSettingsdata->image_logo) }}" width="{{ $WebPageSettingsdata->header_navigation_width }}">
<h1>{{ $WebPageSettingsdata->navigation_header_title }}</h1>
```

---

## 🚨 Troubleshooting

### Problem: SAP report data mismatch

**Cause**: Cutoff time not applied correctly

**Solution**:
```php
// Verify cutoff time in controller
$start_date = $request->year . '-' . $request->month . '-01 10:14:59';  // Must include time
$end_date = date('Y-m-t', strtotime($start_date)) . ' 10:14:59';
```

### Problem: RAW report export timeout

**Cause**: Too many records (> 100,000 rows)

**Solution**:
```php
// Implement chunking for large exports
Excel::download(new RAWReportExport($data), 'raw_report.xlsx', null, [
    'chunk_size' => 1000  // Process 1000 rows at a time
]);

// Or paginate the export
$data = MeterDataModel::whereBetween('datetime', [$start, $end])
    ->paginate(10000);  // 10,000 rows per export file
```

### Problem: Demand report shows incorrect peak

**Cause**: Not accounting for meter multipliers

**Solution**:
```php
// Apply multiplier to power readings
$demand = MeterDataModel::join('meter_table', 'meter_data.meter_id', '=', 'meter_table.meter_id')
    ->selectRaw('
        meter_data.datetime,
        (meter_data.active_power * meter_table.multiplier) as actual_demand
    ')
    ->orderBy('actual_demand', 'DESC')
    ->first();
```

### Problem: Offline report includes recently updated meters

**Cause**: Timezone mismatch or incorrect DATEDIFF calculation

**Solution**:
```php
// Ensure NOW() uses correct timezone
DB::statement("SET time_zone = '+08:00'");  // PHT (Philippine Time)

// Verify DATEDIFF calculation
$offline = MeterModel::whereRaw('DATEDIFF(NOW(), last_log_update) >= 1')->get();
```

---

## ✅ Report Generation Best Practices

### Performance Optimization

1. **Index critical columns**
   ```sql
   CREATE INDEX idx_meter_data_datetime ON meter_data(datetime);
   CREATE INDEX idx_meter_data_meter_id ON meter_data(meter_id);
   ```

2. **Use query caching** for frequently run reports
   ```php
   $data = Cache::remember("sap_report_{$year}_{$month}", 3600, function() use ($year, $month) {
       return $this->generateSAPReport($year, $month);
   });
   ```

3. **Limit date ranges** to prevent excessive data retrieval
   ```php
   if ($date_diff > 365) {
       return response()->json(['error' => 'Date range cannot exceed 1 year']);
   }
   ```

### Data Accuracy

1. **Apply meter multipliers** consistently
2. **Handle missing data** with clear indicators (N/A, --, 0 with note)
3. **Validate date ranges** (end_date >= start_date)
4. **Document calculation methods** in report headers

---

## 📚 Related Documentation

- [Configuration Overview](../configuration.md) - Complete configuration guide
- [SAP Report](../reports/sap-report.md) - SAP report generation
- [RAW Report](../reports/raw-report.md) - Raw data export
- [Consumption Report](../reports/consumption-report.md) - Consumption analysis
- [Demand Report](../reports/demand-report.md) - Demand analysis
- [Offline Report](../reports/offline-report.md) - Equipment health monitoring
- [Site As-Built](../reports/site-as-built.md) - Infrastructure documentation

---

**Property:** PJC  
**Framework:** Laravel 8  
**Key Constant:** 10:14:59 (SAP cutoff time)  
**Export Library:** maatwebsite/excel
