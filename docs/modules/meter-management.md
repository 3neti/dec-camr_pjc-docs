# Meter Management

## 📋 Overview

The **Meter Management** module manages electrical meters that measure energy consumption. Meters are connected to gateways (RTUs) which collect readings and transmit them to the server. This module provides comprehensive CRUD operations, configuration management, and real-time status monitoring for all meters in the system.

**Controller:** `app/Http/Controllers/CAMRMeterController.php`  
**Model:** `app/Models/MeterModel.php`  
**Database Table:** `meter_details`  
**Relationship:** Each meter belongs to one gateway and one site

---

## 🎯 Key Features

### Core Functionality
- **Meter List View** with DataTables (server-side processing)
- **CRUD Operations** (Create, Read, Update, Delete)
- **Real-time Status Monitoring** (Online/Offline detection)
- **Gateway Assignment** (Assign meter to specific RTU)
- **Configuration File Management** (XML config per meter type)
- **Location Assignment** (EE room placement)
- **Meter Role Classification** (Main, Sub, Check, Tenant)
- **Multiplier Management** (For CT/PT ratios)

### Meter Attributes
- **meter_name** - Unique identifier (used in data collection)
- **customer_name** - Tenant or equipment name
- **meter_role** - Main, Sub-Main, Check Meter, Tenant Meter
- **meter_type** - Schneider, Siemens, etc.
- **meter_multiplier** - CT/PT ratio (for demand calculations)
- **meter_default_name** - Modbus address (1-32)
- **meter_status** - Active/Inactive

---

## 🔧 Core Methods

### 1. Meter List

**Method:** `getMeter(Request $request)`  
**Route:** `GET /getMeter` (AJAX)  
**Purpose:** Return meter list for a site (optionally filtered by location)

```php
public function getMeter(Request $request) {
    $siteID = $request->siteID;
    $location_id = $request->location_id;
    
    if ($request->ajax()) {
        $data = MeterModel::LeftJoin('meter_location_table', 'meter_location_table.location_id', '=', 'meter_details.location_idx')
            ->Leftjoin('meter_rtu', 'meter_rtu.rtu_id', '=', 'meter_details.rtu_idx')
            ->leftjoin('meter_configuration_file', 'meter_configuration_file.config_id', '=', 'meter_details.config_idx')
            ->where('meter_details.site_idx', $siteID)
            ->where(function ($r) use($location_id) {
                if ($location_id) {
                    $r->where('meter_details.location_idx', $location_id);
                }
            })
            ->get([
                'meter_details.meter_id',
                'meter_details.meter_name',
                'meter_details.customer_name',
                'meter_details.meter_role',
                'meter_details.meter_status',
                'meter_details.last_log_update',
                'meter_details.meter_remarks',
                'meter_details.meter_default_name',
                'meter_location_table.location_description',
                'meter_configuration_file.config_file',
                'meter_rtu.gateway_sn',
                'meter_location_table.location_code'
            ]);
        
        return DataTables::of($data)
            ->addIndexColumn()
            ->addColumn('action', function($row) {
                // Edit, Delete buttons
            })
            ->addColumn('status', function($row) {
                // Online/Offline status
            })
            ->rawColumns(['update', 'status', 'action'])
            ->make(true);
    }
}
```

**Columns Returned:**

| Column | Description | Usage |
|--------|-------------|-------|
| `meter_name` | Unique identifier | Data collection key |
| `customer_name` | Tenant/equipment | Display name |
| `meter_role` | Classification | Report grouping |
| `meter_status` | Active/Inactive | Filter active meters |
| `meter_default_name` | Modbus address | 1-32 (gateway slot) |
| `gateway_sn` | Gateway serial | Which RTU reads this meter |
| `location_code` | EE room | Physical location |
| `config_file` | XML filename | Meter protocol config |
| `last_log_update` | Last reading | Status calculation |

### 2. Meters Per Gateway

**Method:** `getMetersPerGateway(Request $request)`  
**Route:** `GET /getMetersPerGateway` (AJAX)  
**Purpose:** Show all meters assigned to a specific gateway

```php
public function getMetersPerGateway(Request $request) {
    $gatewayID = $request->gatewayID;
    
    if ($request->ajax()) {
        $data = MeterModel::leftjoin('meter_location_table', 'meter_location_table.location_id', '=', 'meter_details.location_idx')
            ->leftjoin('meter_configuration_file', 'meter_configuration_file.config_id', '=', 'meter_details.config_idx')
            ->where('meter_details.rtu_idx', $gatewayID)
            ->get([/* columns */]);
        
        return DataTables::of($data)
            ->addIndexColumn()
            ->addColumn('action', function($row) {
                // View, Edit, Delete buttons
            })
            ->addColumn('status', function($row) {
                // Online/Offline status
            })
            ->rawColumns(['update', 'status', 'action'])
            ->make(true);
    }
}
```

**Use Case:** Gateway details page shows which meters are assigned

---

## 📝 CRUD Operations

### Create Meter

**Validation Rules:**
```php
$request->validate([
    'meter_name' => 'required|unique:meter_details',
    'customer_name' => 'required',
    'meter_role' => 'required|in:Main,Sub-Main,Check Meter,Tenant Meter',
    'meter_type' => 'required',
    'meter_multiplier' => 'required|numeric|min:1',
    'meter_default_name' => 'required|numeric|min:1|max:32',
    'meter_status' => 'required|in:Active,Inactive',
    'site_idx' => 'required',
    'rtu_idx' => 'required',
    'location_idx' => 'nullable',
    'config_idx' => 'required'
]);
```

**Key Validations:**
- `meter_default_name` (Modbus address) must be 1-32
- `meter_name` must be globally unique
- `meter_multiplier` typically 1, 10, 100, or 1000 (for CT/PT)
- `config_idx` references `meter_configuration_file` (XML protocol)

### Update Meter

**Process:**
1. Find meter by `meter_id`
2. Validate input (unique constraint excludes current record)
3. Update meter record
4. If gateway changed: Set `update_rtu = 1` on both old and new gateway
5. Log activity
6. Return JSON response

**Impact:** Changing gateway or Modbus address triggers CSV update on gateway

### Delete Meter

**Cascade Considerations:**
- Historical data in `meter_data` table remains (orphaned)
- Gateway will remove meter from collection on next CSV update
- **Recommendation:** Set `meter_status = 'Inactive'` instead of deleting

---

## 📊 Meter Roles

| Role | Description | Typical Use |
|------|-------------|-------------|
| **Main** | Main incoming meter | Building/floor main supply |
| **Sub-Main** | Sub-distribution meter | Major equipment groups |
| **Check Meter** | Verification meter | Accuracy checking |
| **Tenant Meter** | Individual tenant meter | Billing individual tenants |

**Reporting:** Reports can filter by role (e.g., Main meters for consumption analysis)

---

## ⚙️ Configuration Files

**Table:** `meter_configuration_file`

Each meter type requires an XML configuration file that defines:
- Modbus register addresses
- Data types and scaling factors
- Communication parameters
- Supported parameters (voltage, current, power, energy, etc.)

**Common Config Files:**
- `schneider_pm5560.xml` - Schneider PM5560
- `siemens_7km2200.xml` - Siemens 7KM2200
- `ge_epm6000.xml` - GE EPM6000

**Assignment:** When creating a meter, select appropriate config file based on meter model

---

## 🔢 Meter Multiplier

**Purpose:** Convert meter readings to actual values for CT/PT installations

**Formula:**
```
Actual Value = Meter Reading × Multiplier
```

**Examples:**
| CT/PT Ratio | Multiplier | Meter Reads | Actual Value |
|-------------|------------|-------------|---------------|
| 1:1 (Direct) | 1 | 100 A | 100 A |
| 100:5 | 20 | 5 A | 100 A |
| 1000:5 | 200 | 5 A | 1000 A |
| 1000:1 | 1000 | 1 A | 1000 A |

**Usage:** Reports multiply meter readings by this value for accurate consumption calculations

---

## 🎨 User Interface

**Meter List Features:**
- Filter by EE room location
- Search by meter name or customer name
- Sort by any column
- Color-coded status (Online/Offline)
- Action buttons per row

**Action Buttons:**
- ✏️ **Edit** - Update meter configuration
- 🗑️ **Delete** - Remove meter (or set Inactive)

**Create/Edit Form Fields:**
- Meter Name (unique identifier)
- Customer Name (display name)
- Meter Role (dropdown)
- Meter Type (text)
- Multiplier (numeric)
- Modbus Address (1-32)
- Status (Active/Inactive)
- Gateway (dropdown)
- Location (dropdown)
- Config File (dropdown)
- Remarks (optional)

---

## 🔐 Security

- **Authentication:** Session-based (`isLoggedIn` middleware)
- **Access Control:** Site-based (users see only meters at assigned sites)
- **Activity Logging:** All CRUD operations logged with Spatie ActivityLog
- **Validation:** Strict input validation to prevent invalid configurations

---

## 🐛 Troubleshooting

### Issue: Meter shows "No Data" status

**Causes:**
1. Meter not physically connected
2. Wrong Modbus address (`meter_default_name`)
3. Wrong config file selected
4. Gateway offline
5. Communication error (wiring, baud rate, parity)

**Solution:**
1. Check physical Modbus connection
2. Verify Modbus address matches meter DIP switches/settings
3. Verify config file matches meter model
4. Check gateway status
5. Review gateway error logs

### Issue: Readings are wrong (too high/low)

**Cause:** Incorrect multiplier

**Solution:**
1. Verify CT/PT ratios on physical installation
2. Calculate correct multiplier
3. Update meter record
4. Historical data may need retroactive correction

### Issue: Meter won't appear in gateway collection

**Cause:** Gateway hasn't updated CSV

**Solution:**
1. Check `update_rtu` flag for gateway
2. Toggle CSV update in Gateway Management
3. Wait for next 15-minute polling cycle
4. Check gateway logs for CSV download

---

## 📚 Related Documentation

- [Site Management](site-management.md) - Parent site
- [Gateway Management](gateway-management.md) - Gateway assignment
- [Location Management](meter-location-management.md) - EE room placement
- [Database Schema](../database-schema.md) - meter_details table
- [Data Flow](../data-flow.md) - Data collection flow

---

**Controller:** CAMRMeterController  
**Routes:** `/getMeter`, `/getMetersPerGateway`, `/create_meter_post`  
**Key Relationships:** Site → Gateway → Meter → Data  
**Max per Gateway:** 32 meters
