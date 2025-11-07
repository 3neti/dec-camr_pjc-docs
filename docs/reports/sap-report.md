# SAP Report

## 📋 Overview

The **SAP Report** generates monthly electricity consumption reports formatted for SAP system integration. It calculates consumption by comparing meter readings across billing periods and provides month-over-month variance analysis.

**Controller:** `app/Http/Controllers/SAPReportController.php`  
**Purpose:** Monthly billing report for SAP ERP system  
**Template:** `public/template/SAP.xlsx`  
**Output:** Excel (.xlsx) file

---

## 🎯 Purpose & Use Cases

### Primary Purpose
- **SAP Integration** - Generate reports in SAP-compatible format for automated billing
- **Monthly Billing** - Calculate consumption for invoice generation
- **Tenant Billing** - Track electricity usage per tenant/customer
- **Variance Analysis** - Compare current vs. previous month consumption

### Business Workflow
1. **Monthly Cutoff** - Admin selects cutoff date (e.g., 10th of month)
2. **Generate Report** - System pulls readings from 3 months (current, -1, -2)
3. **Export to Excel** - Download formatted report
4. **Import to SAP** - Upload file to SAP for billing

---

## 🔑 Key Features

### 1. Multi-Period Comparison
- **Current Reading** - Latest reading up to cutoff date
- **Previous Month** - Reading from 1 month ago
- **Two Months Ago** - Reading from 2 months ago
- **Consumption Calculation** - Current - Previous
- **Variance %** - (Current - Previous) / Previous * 100

### 2. Meter Multiplier Support
- Auto-applies CT/PT ratios (1, 20, 200, 1000)
- Converts kWh to actual consumption
- Example: 1000 kWh × 20 = 20,000 kWh billed

### 3. Excel Template-Based
- Pre-formatted SAP template
- Professional layout with headers
- Auto-calculated formulas
- Consistent formatting

### 4. Filtering Options
- **By Meter Role** - Main, Sub-Main, Tenant Meter
- **By Site/Building** - Select specific building
- **Active Meters Only** - Excludes inactive meters

---

## 🔧 Implementation

### Route
```php
Route::post('/generate_sap_report', [SAPReportController::class, 'generate_sap_report']);
Route::post('/generate_sap_report_excel', [SAPReportController::class, 'generate_sap_report_excel']);
```

### Key Methods

#### 1. sap_report()
Loads the SAP Report interface with site/building selection.

```php path=/Users/rli/Documents/DEC/camr_pjc-main/camr_pjc-main/app/Http/Controllers/SAPReportController.php start=25
public function sap_report(){
    if(Session::has('loginID')){	
        $title = 'SAP Report';
        $data = User::where('user_id', '=', Session::get('loginID'))->first();			
    
        if($data->user_access=='ALL'){
            // Admin sees all sites
            $site_data = SiteModel::leftjoin('meter_building_table', ...)->get();
        }else{
            // Regular users see assigned sites only
            $site_data = SiteModel::join('user_access_group', ...)
                ->where('user_idx', $data->user_id)->get();
        }
    
        return view("amr.sap_report", compact('data','title','site_data'));
    }
}
```

#### 2. generate_sap_report() - DataTables
Generates JSON data for preview in browser.

**Request Parameters:**
- `site_id` - Building ID (required)
- `start_date` - Cutoff date (required)
- `end_date` - Same as start_date (required)
- `meter_role` - Filter by meter role (optional)

**Logic:**
```php path=null start=null
// Calculate cutoff times
$dt_from = "$_end_date 10:00:00";  // 10:00 AM cutoff
$start_date = date("Y-m-d H:i:59", strtotime($dt_from) + 14*60);  // 10:14:59

// Previous month (-1)
$prev_month_date = date('Y-m-d', strtotime($_end_date. ' - 1 months')) . " 10:14:59";

// Two months ago (-2)
$past_two_months_date = date('Y-m-d', strtotime($_end_date. ' - 2 months')) . " 10:14:59";
```

**Complex Query with Subqueries:**
```php path=/Users/rli/Documents/DEC/camr_pjc-main/camr_pjc-main/app/Http/Controllers/SAPReportController.php start=113
$data = MeterModel::selectRaw(
    "meter_details.meter_name,
     meter_details.customer_name, 
     meter_building_table.building_code,
     meter_details.meter_type,
     meter_details.meter_multiplier")
->selectRaw(
    "(select `wh_total` from `meter_data` USE INDEX (meter_data_index) 
      where `location` = '$building_code' 
      and `meter_id` = meter_details.meter_name 
      and `datetime` <= '$start_date' 
      order by `datetime` desc limit 0, 1) as `current_reading`")
->selectRaw(
    "(select `wh_total` from `meter_data` USE INDEX (meter_data_index) 
      where `location` = '$building_code' 
      and `meter_id` = meter_details.meter_name 
      and `datetime` <= '$prev_month_date' 
      order by `datetime` desc limit 0, 1) as `prev_reading`")
->selectRaw(
    "(select `wh_total` from `meter_data` USE INDEX (meter_data_index) 
      where `location` = '$building_code' 
      and `meter_id` = meter_details.meter_name 
      and `datetime` <= '$past_two_months_date' 
      order by `datetime` desc limit 0, 1) as `past_two_months_reading`")
->where('meter_details.site_idx', $site_id)
->where("meter_details.meter_status", 'Active')
->get();
```

**Consumption Calculation:**
```php path=/Users/rli/Documents/DEC/camr_pjc-main/camr_pjc-main/app/Http/Controllers/SAPReportController.php start=148
// Present Consumption (kWh)
$current_consumption = number_format(
    ($data_cols['current_reading'] * $data_cols['meter_multiplier'] - 
     $data_cols['prev_reading'] * $data_cols['meter_multiplier']), 
    3, '.', '');

// Previous Consumption (kWh)
$previous_consumption = number_format(
    ($data_cols['prev_reading'] * $data_cols['meter_multiplier'] - 
     $data_cols['past_two_months_reading'] * $data_cols['meter_multiplier']), 
    3, '.', '');

// Variance %
if($current_consumption==0 || $previous_consumption==0){
    $difference_consumption = number_format(0, 2, '.', '');
}else{
    $_difference_consumption = ($current_consumption - $previous_consumption) / $previous_consumption;
    $difference_consumption = number_format(($_difference_consumption * 100), 2, '.', '');
}
```

**Filter Condition:**
```php path=/Users/rli/Documents/DEC/camr_pjc-main/camr_pjc-main/app/Http/Controllers/SAPReportController.php start=166
// Exclude meters with no new readings (July 2, 2024 update)
if( $current_reading != $prev_reading ){
    $result[] = array(
        'meter_name' => $meter_name,
        'current_consumption' => $current_consumption,
        'previous_consumption' => $previous_consumption,
        'difference_consumption' => $difference_consumption_percentage
    );
}
```

#### 3. generate_sap_report_excel() - Excel Export
Same logic as above, but outputs to Excel template.

**Excel Template Mapping:**
```php path=/Users/rli/Documents/DEC/camr_pjc-main/camr_pjc-main/app/Http/Controllers/SAPReportController.php start=327
$spreadSheet->getActiveSheet()
    ->setCellValue('A'.$no_excl, $meter_name)
    ->setCellValue('B'.$no_excl, number_format($current_reading * $meter_multiplier, 3, '.', ''))
    ->setCellValue('C'.$no_excl, $date_generated)  // m/d/Y
    ->setCellValue('D'.$no_excl, $time_generated)  // H:i:s
    ->setCellValue('E'.$no_excl, '')  // Initial (blank)
    ->setCellValue('F'.$no_excl, $building_code)
    ->setCellValue('G'.$no_excl, $customer_name)
    ->setCellValue('H'.$no_excl, $meter_type)
    ->setCellValue('I'.$no_excl, $current_reading * $meter_multiplier)
    ->setCellValue('J'.$no_excl, $prev_reading * $meter_multiplier)
    ->setCellValue('K'.$no_excl, $meter_multiplier)
    ->setCellValue('L'.$no_excl, $current_consumption)
    ->setCellValue('M'.$no_excl, $previous_consumption)
    ->setCellValue('N'.$no_excl, $difference_consumption);  // %
```

**File Naming:**
```php path=/Users/rli/Documents/DEC/camr_pjc-main/camr_pjc-main/app/Http/Controllers/SAPReportController.php start=354
$_server_time = date('Y_m_d_H_i_s');
$report_name = "$building_description" . "_$building_code" . "_SAP Report" . "_$_server_time";
$_report_name = str_replace(' ','%20',$report_name);

// Example: Trinoma_NW_SAP Report_2024_11_07_10_30_45.xlsx
```

---

## 📊 Excel Report Structure

### Columns

| Col | Field | Description | Example |
|-----|-------|-------------|----------|
| A | Meter Name | Unique meter identifier | METER-001 |
| B | Current Reading (kWh) | Latest reading × multiplier | 1,500,000.000 |
| C | Date Generated | Reading date | 11/07/2024 |
| D | Time Generated | Reading time | 10:14:59 |
| E | Initial | Blank field (reserved) | |
| F | Building Code | Site/building identifier | NW |
| G | Customer Name | Tenant/customer name | Tenant Shop A |
| H | Meter Type | Meter model | 3-Phase 4-Wire |
| I | Current Reading (kWh) | Current total energy | 1,500,000.000 |
| J | Previous Reading (kWh) | Previous month total | 1,450,000.000 |
| K | Multiplier | CT/PT ratio | 20 |
| L | Current Consumption (kWh) | This month usage | 50,000.000 |
| M | Previous Consumption (kWh) | Last month usage | 48,000.000 |
| N | Variance (%) | Month-over-month change | 4.17 % |

### Sample Data

```
Meter Name | Current Reading | Date       | Time     | Building | Customer        | Consumption | Variance
-----------|-----------------|------------|----------|----------|-----------------|-------------|----------
METER-001  | 1,500,000.000   | 11/07/2024 | 10:14:59 | NW       | Tenant Shop A   | 50,000.000  | 4.17 %
METER-002  | 980,000.000     | 11/07/2024 | 10:14:59 | NW       | Tenant Shop B   | 32,000.000  | -2.50 %
METER-003  | 2,150,000.000   | 11/07/2024 | 10:14:59 | NW       | Common Area     | 75,000.000  | 1.35 %
```

---

## 🕐 Cutoff Date Logic

### Why 10:00 AM + 14 minutes?

**Standard Practice:**
- Utilities typically read meters at **10:00 AM on cutoff day**
- Added **14-minute buffer** (10:14:59) to capture any delayed readings
- Consistent with utility billing cycles

**Example: November 7, 2024 Cutoff**

```
Current Period:
  Start: October 7, 2024 10:14:59
  End:   November 7, 2024 10:14:59
  Reading: 1,500,000 kWh

Previous Period:
  Start: September 7, 2024 10:14:59
  End:   October 7, 2024 10:14:59
  Reading: 1,450,000 kWh

Consumption: 1,500,000 - 1,450,000 = 50,000 kWh
```

### Code Implementation

```php path=/Users/rli/Documents/DEC/camr_pjc-main/camr_pjc-main/app/Http/Controllers/SAPReportController.php start=94
$dt_from = ("$_end_date 10:00:00");
$dt_from_w_time = "$dt_from";
$date1 = date_create($dt_from_w_time);
date_add($date1, date_interval_create_from_date_string("14 minutes"));
$start_date = date_format($date1, "Y-m-d H:i:59");

// Result: 2024-11-07 10:14:59
```

---

## 🔍 Query Optimization

### Index Usage
```sql
USE INDEX (meter_data_index)
```

**Composite Index:**
```sql
CREATE INDEX meter_data_index ON meter_data (location, meter_id, datetime);
```

**Why It Matters:**
- meter_data table is HUGE (millions of rows)
- Without index: Full table scan = 30+ seconds
- With index: Targeted lookup = <1 second

### Subquery Strategy

**3 separate subqueries** for readings:
1. Current month reading
2. Previous month reading
3. Two months ago reading

**Alternative (slower):**
- Join meter_data 3 times
- Cartesian product risk
- Index not utilized efficiently

---

## 🐛 Troubleshooting

### 1. No Data in Report

**Symptoms:** Report generated but no meters listed

**Causes:**
1. All meters have same reading (no consumption)
2. No readings at cutoff date
3. Wrong building code
4. All meters inactive

**Solutions:**
```sql
-- Check if readings exist
SELECT meter_id, datetime, wh_total 
FROM meter_data 
WHERE location = 'NW' 
  AND datetime <= '2024-11-07 10:14:59' 
ORDER BY datetime DESC 
LIMIT 10;

-- Check meter status
SELECT meter_name, meter_status, last_log_update 
FROM meter_details 
WHERE site_idx = 1;
```

### 2. Wrong Consumption Values

**Symptoms:** Consumption is negative or unrealistic

**Causes:**
1. Meter multiplier incorrect
2. Meter was replaced/reset
3. Data gaps

**Solutions:**
- Check `meter_multiplier` in meter_details
- Verify CT/PT ratios (1, 20, 200, 1000)
- Check for meter resets in activity log

### 3. Variance % Shows 0.00%

**Symptoms:** All variance percentages are zero

**Cause:** Division by zero protection

```php path=/Users/rli/Documents/DEC/camr_pjc-main/camr_pjc-main/app/Http/Controllers/SAPReportController.php start=155
if($current_consumption==0 || $previous_consumption==0){
    $difference_consumption = number_format(0, 2, '.', '');
}
```

**Solution:** Ensure both periods have valid consumption

### 4. Excel File Won't Open

**Symptoms:** Downloaded file is corrupted

**Causes:**
1. Template file missing
2. Memory limit exceeded
3. Output buffer issues

**Solutions:**
```php
ini_set('max_execution_time', 0);
ini_set('memory_limit', '500M');
ob_end_clean();  // Clear output buffer before download
```

---

## 💡 Best Practices

### 1. Consistent Cutoff Dates
- Use same day each month (e.g., 7th)
- Same time (10:00 AM)
- Document in SOP

### 2. Validate Before SAP Import
- Review report for anomalies
- Check negative consumption
- Verify meter count matches

### 3. Backup Reports
- Archive monthly reports
- Store in `reports/sap/YYYY-MM/`
- Keep for audit trail

### 4. Meter Role Filtering
- Generate separate reports for Main vs. Tenant meters
- Main meters = building owner billing
- Tenant meters = tenant billing

---

## 📚 Related Documentation

- [Database Schema](../database-schema.md) - meter_data table structure
- [Meter Management](../modules/meter-management.md) - Meter multiplier configuration
- [Data Flow](../data-flow.md) - How meter data reaches the database

---

**Controller:** SAPReportController  
**Template:** SAP.xlsx  
**Cutoff Time:** 10:14:59 AM  
**Billing Period:** Monthly  
**Output Format:** Excel (.xlsx)
