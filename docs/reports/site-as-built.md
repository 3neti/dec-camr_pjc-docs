# Site As-Built Report

## 📋 Overview

The **Site As-Built Report** generates a comprehensive inventory of all gateways and meters at a site. This report serves as infrastructure documentation for turnover, audits, and maintenance planning.

**Controller:** `app/Http/Controllers/SiteAsBuiltController.php`  
**Purpose:** Site infrastructure documentation  
**Template:** `public/template/Meter List.xlsx` (2 sheets)  
**Output:** Excel (.xlsx) file with 2 tabs

---

## 🎯 Purpose

### Key Uses
- **Site Turnover** - Document infrastructure for new operators
- **Audit Trail** - Verify installed equipment matches plans
- **Maintenance Planning** - List all equipment for preventive maintenance
- **Asset Management** - Track serial numbers and configurations
- **Network Documentation** - IDF, switch, port assignments

---

## 🔑 Key Features

### 1. Two-Sheet Workbook
**Sheet 1: Gateway List**
- All gateways at site
- Network infrastructure (IP, MAC, switch, port)
- Location assignments

**Sheet 2: Meter List**  
- All meters at site (Active + Inactive)
- Gateway assignments
- Configuration files
- Multipliers and roles

### 2. Complete Infrastructure View
Unlike operational reports focused on data, this provides a **static snapshot** of physical equipment.

---

## 🔧 Implementation

### Sheet 1: Gateway List

**Query:**
```php
$data_gateway = GatewayModel::join('meter_location_table', 
        'meter_location_table.location_id', '=', 'meter_rtu.location_idx')
    ->where('meter_rtu.site_idx', $site_id)
    ->get([
        'meter_rtu.gateway_sn',
        'meter_rtu.gateway_mac',
        'meter_rtu.gateway_ip',
        'meter_rtu.idf_number',
        'meter_rtu.switch_name',
        'meter_rtu.idf_port',
        'meter_rtu.connection_type',
        'meter_rtu.gateway_description',
        'meter_rtu.last_log_update',
        'meter_rtu.soft_rev',
        'meter_location_table.location_code',
        'meter_location_table.location_description'
    ]);
```

**Excel Columns:**
- \# - Row number
- Gateway S/N
- Gateway IP
- Gateway MAC
- Connection Type (Ethernet/WiFi)
- Description
- IDF Number
- Switch Name
- IDF Port
- Location Code
- Location Description

### Sheet 2: Meter List

**Query:**
```php
$data = MeterModel::selectRaw(
    "meter_details.meter_name,
     meter_details.meter_default_name,
     meter_details.meter_type,
     meter_details.meter_brand,
     meter_details.meter_role,
     meter_details.meter_remarks,
     meter_details.meter_status,
     meter_details.meter_multiplier,
     meter_details.customer_name, 
     meter_configuration_file.config_file,
     meter_rtu.gateway_sn,
     meter_location_table.location_code,
     meter_location_table.location_description")
->where('meter_details.site_idx', $site_id)
// NOTE: Includes BOTH Active and Inactive meters
->join('meter_configuration_file', ...)
->join('meter_rtu', ...)
->join('meter_location_table', ...)
->get();
```

**Excel Columns:**
- \# - Row number
- Customer Name
- Meter Name
- Meter Role (Main, Sub-Main, Tenant, Check)
- Status (Active/Inactive)
- Gateway S/N
- Config File
- Modbus Address (meter_default_name)
- Multiplier
- Meter Type
- Meter Brand
- Remarks
- Location Code
- Location Description

---

## 📊 Report Structure

### Header Section (Both Sheets)
- Building Code
- Building Description

### Gateway Sheet
Sorted by location, then gateway serial number.

**Example:**
```
# | Gateway S/N | IP           | MAC               | IDF | Switch   | Port | Location
--|-------------|--------------|-------------------|-----|----------|------|----------
1 | RTU-001     | 192.168.1.10 | AA:BB:CC:DD:EE:01 | IDF-1F | SW-01 | 12   | EE-1F
2 | RTU-002     | 192.168.1.11 | AA:BB:CC:DD:EE:02 | IDF-1F | SW-01 | 13   | EE-2F
```

### Meter Sheet  
Sorted by customer name.

**Example:**
```
# | Customer      | Meter    | Role   | Status | Gateway | Config          | Modbus | Multiplier
--|---------------|----------|--------|--------|---------|-----------------|--------|------------
1 | Tenant Shop A | METER-001| Tenant | Active | RTU-001 | schneider.xml   | 1      | 20
2 | Tenant Shop B | METER-002| Tenant | Active | RTU-001 | schneider.xml   | 2      | 20
3 | Common Area   | METER-003| Main   | Active | RTU-002 | siemens.xml     | 1      | 200
```

---

## 💡 Usage Scenarios

### 1. Site Turnover
**When:** Handing over site to new operator

**Process:**
1. Generate As-Built report
2. Physical site walkthrough with report
3. Verify all equipment listed is present
4. Update any discrepancies
5. Final report as turnover documentation

### 2. Annual Audit
**When:** Yearly infrastructure review

**Process:**
1. Generate current As-Built
2. Compare to previous year
3. Document additions/removals
4. Update asset register
5. Archive report

### 3. Maintenance Planning
**When:** Scheduling preventive maintenance

**Use Gateway Sheet for:**
- Firmware upgrade schedule
- Network equipment checks
- Physical inspection routes

**Use Meter Sheet for:**
- Meter calibration schedule
- CT/PT inspection
- Configuration backups

---

## 🐛 Troubleshooting

### Missing Gateways/Meters
**Symptom:** Equipment exists but not in report

**Causes:**
1. Not assigned to correct site_idx
2. Deleted from database
3. Wrong site selected

**Solution:** Check database site_idx assignments

### Inactive Meters Included
**Note:** This is **by design**. As-Built shows ALL equipment, even if inactive.

**Rationale:** 
- Inactive meters still physically installed
- May be reactivated later
- Complete inventory needed for audit

---

## 📚 Related Documentation

- [Site Management](../modules/site-management.md) - Site configuration
- [Gateway Management](../modules/gateway-management.md) - Gateway details
- [Meter Management](../modules/meter-management.md) - Meter details
- [Database Schema](../database-schema.md) - Equipment tables

---

**Controller:** SiteAsBuiltController  
**Template:** Meter List.xlsx (2 sheets)  
**Sheets:** Gateway List, Meter List  
**Scope:** Complete site inventory (Active + Inactive)  
**Output:** Excel (.xlsx)
