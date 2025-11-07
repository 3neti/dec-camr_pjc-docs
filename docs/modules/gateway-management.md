# Gateway Management

## 📋 Overview

The **Gateway Management** module manages RTU (Remote Terminal Unit) devices that collect data from meters and transmit it to the CAMR server. Gateways are the critical link between field devices and the central system. This module provides full CRUD operations, configuration management, and real-time monitoring of gateway status.

**Controller:** `app/Http/Controllers/CAMRGatewayController.php`  
**Model:** `app/Models/GatewayModel.php`  
**Database Table:** `meter_rtu`  
**Key Feature:** Dynamic configuration updates via API

---

## 🎯 Key Features

### Core Functionality
- **Gateway List View** with DataTables (server-side processing)
- **CRUD Operations** (Create, Read, Update, Delete)
- **Real-time Status Monitoring** (Online/Offline detection)
- **Configuration Management** (CSV meter list, Site code, SSH, Load Profile)
- **Meter Assignment** (Bulk import/assign meters to gateways)
- **Network Configuration** (IP, MAC address, IDF port, switch)

### Configuration Flags
1. **CSV Update** (`update_rtu`) - Update gateway meter list
2. **Site Code Update** (`update_rtu_location`) - Update building code
3. **SSH Enable** (`update_rtu_ssh`) - Remote SSH access (optional)
4. **Force Load Profile** (`update_rtu_force_lp`) - Force LP download (optional)

---

## 🔧 Core Methods

### 1. Gateway List

**Method:** `getGateway(Request $request)`  
**Route:** `GET /getGateway` (AJAX)  
**Purpose:** Return gateway list for a site

```php
public function getGateway(Request $request) {
    $siteID = $request->siteID;
    
    if ($request->ajax()) {
        $data = GatewayModel::leftjoin('meter_location_table', 'meter_location_table.location_id', '=', 'meter_rtu.location_idx')
            ->where('site_idx', $siteID)
            ->get([
                'meter_rtu.rtu_id',
                'meter_rtu.gateway_sn',
                'meter_rtu.gateway_mac',
                'meter_rtu.gateway_ip',
                'meter_rtu.update_rtu',
                'meter_rtu.update_rtu_location',
                'meter_rtu.update_rtu_ssh',
                'meter_rtu.update_rtu_force_lp',
                'meter_rtu.idf_number',
                'meter_rtu.switch_name',
                'meter_rtu.idf_port',
                'meter_rtu.last_log_update',
                'meter_rtu.soft_rev',
                'meter_location_table.location_code'
            ]);
        
        return DataTables::of($data)
            ->addIndexColumn()
            ->addColumn('update', function($row) {
                // Configuration toggle switches
            })
            ->addColumn('action', function($row) {
                // Upload, View, Edit, Delete buttons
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
| `gateway_sn` | Serial number | Gateway identifier |
| `gateway_mac` | MAC address | Device API authentication |
| `gateway_ip` | IP address | Network configuration |
| `idf_number`, `switch_name`, `idf_port` | Network infrastructure | Physical location |
| `soft_rev` | Software revision | Firmware version |
| `last_log_update` | Last communication | Status calculation |
| `location_code` | EE room | Physical placement |

### 2. Configuration Toggles

The gateway list includes **toggle switches** for dynamic configuration:

```php
->addColumn('update', function($row) {
    $update_rtu = $row->update_rtu;
    $update_rtu_location = $row->update_rtu_location;
    
    // CSV Update Toggle
    if ($update_rtu == 1) {
        $csv_update_input_value = '<input class="form-check-input disablecsvUpdate" type="checkbox" data-id="'.$row->rtu_id.'" checked>';
    } else {
        $csv_update_input_value = '<input class="form-check-input enablecsvUpdate" type="checkbox" data-id="'.$row->rtu_id.'">';
    }
    
    // Site Code Update Toggle
    if ($update_rtu_location == 1) {
        $location_update_input_value = '<input class="form-check-input disablesitecodeUpdate" type="checkbox" data-id="'.$row->rtu_id.'" checked>';
    } else {
        $location_update_input_value = '<input class="form-check-input enablesitecodeUpdate" type="checkbox" data-id="'.$row->rtu_id.'">';
    }
    
    return '<nav class="d-flex justify-content-center gateway_config">
        <ol class="breadcrumb">
            <li class="breadcrumb-item">
                <div class="form-check form-switch">
                    '.$csv_update_input_value.'
                    <label class="form-check-label" title="Click to Update Gateway Meter Batch File">CSV</label>
                </div>
            </li>
            <b style="color:red; margin:1px; margin-left: 5px; margin-right: 5px;">|</b>
            <li class="breadcrumb-item">
                <div class="form-check form-switch">
                    '.$location_update_input_value.'
                    <label class="form-check-label" title="Click to Update Gateway Building Code">Building</label>
                </div>
            </li>
        </ol>
    </nav>';
})
```

**How It Works:**
1. Admin toggles the switch (e.g., CSV Update)
2. JavaScript makes AJAX call to update `update_rtu = 1` in database
3. Gateway polls `/gateway_device/csv_update_status/{mac}` every 15 minutes
4. API returns `1` → Gateway downloads new meter list via `/gateway_device/csv_download/{mac}`
5. Gateway updates local configuration
6. Gateway resets flag via `/gateway_device/csv_update_status_reset/{mac}`

### 3. Meter Assignment (Bulk Import)

**Method:** `import_meters(Request $request)`  
**Route:** `POST /import_meters`  
**Purpose:** Bulk import/update meters for a gateway

**Process:**
1. Admin uploads Excel file with meter list
2. Controller validates each meter entry
3. Creates or updates meter records with `rtu_idx` = gateway ID
4. Sets `update_rtu = 1` to trigger CSV update
5. Gateway downloads updated meter list on next poll

---

## 📝 CRUD Operations

### Create Gateway

**Validation Rules:**
```php
$request->validate([
    'gateway_sn' => 'required|unique:meter_rtu',
    'gateway_mac' => 'required|unique:meter_rtu|mac_address',
    'gateway_ip' => 'required|ip|unique:meter_rtu',
    'site_idx' => 'required',
    'location_idx' => 'nullable',
    'idf_number' => 'nullable',
    'switch_name' => 'nullable',
    'idf_port' => 'nullable'
]);
```

### Update Gateway

**Key Fields:**
- Network info (IP, MAC, serial number)
- Physical location (IDF number, switch, port)
- EE room assignment (`location_idx`)
- Site assignment (`site_idx`)

### Delete Gateway

**Cascade Considerations:**
- Meters assigned to this gateway will be orphaned
- **Recommendation:** Reassign meters before deletion or cascade delete

---

## 🔄 Configuration Update Flow

```mermaid
sequenceDiagram
    participant Admin
    participant WebUI
    participant DB
    participant Gateway
    participant API
    
    Admin->>WebUI: Toggle CSV Update
    WebUI->>DB: UPDATE meter_rtu SET update_rtu = 1
    
    Note over Gateway: Next 15-min polling cycle
    
    Gateway->>API: GET /csv_update_status/{mac}
    API->>DB: SELECT update_rtu
    DB-->>API: update_rtu = 1
    API-->>Gateway: Return "1"
    
    Gateway->>API: GET /csv_download/{mac}
    API->>DB: Query active meters for gateway
    DB-->>API: Meter list + config files
    API-->>Gateway: CSV content
    
    Gateway->>Gateway: Update local batch file
    Gateway->>Gateway: Restart data collection
    
    Gateway->>API: POST /csv_update_status_reset/{mac}
    API->>DB: UPDATE update_rtu = 0
```

---

## 🔐 Security

- **Authentication:** Session-based (`isLoggedIn` middleware)
- **Gateway API:** No authentication (internal network only)
- **MAC Address Validation:** Ensures valid format
- **IP Uniqueness:** Prevents IP conflicts
- **Activity Logging:** Spatie ActivityLog tracks all changes

---

## 🎨 User Interface

**Action Buttons:**
- 📤 **Upload** - Bulk import meters
- 👁️ **View** - Gateway details and assigned meters
- ✏️ **Edit** - Update gateway configuration
- 🗑️ **Delete** - Remove gateway

**Configuration Toggles:**
- **CSV** - Update meter list
- **Building** - Update site code

---

## 📚 Related Documentation

- [Site Management](site-management.md) - Parent site context
- [Meter Management](meter-management.md) - Meters assigned to gateways
- [Location Management](meter-location-management.md) - EE room placement
- [Gateway Device API](../api/gateway-device-api.md) - API endpoints
- [Data Flow](../data-flow.md) - Configuration update flow

---

**Controller:** CAMRGatewayController  
**Routes:** `/getGateway`, `/create_gateway_post`, `/import_meters`  
**Key Feature:** Dynamic configuration via API polling  
**Max Meters per Gateway:** 32 (configured in CSV download)
