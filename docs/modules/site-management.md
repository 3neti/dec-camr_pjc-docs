# Site Management

## 📋 Overview

The **Site Management** module is the core organizational component of the CAMR PJC system. A site represents a physical property (mall, building, or facility) that contains gateways, meters, and associated infrastructure. This module provides complete CRUD operations, real-time status monitoring, and a comprehensive dashboard for managing all site-related entities.

**Controller:** `app/Http/Controllers/CAMRSiteController.php`  
**Model:** `app/Models/SiteModel.php`  
**Database Table:** `meter_site`  
**Routes:** `/site`, `/site_details/{id}`

---

## 🎯 Key Features

### Core Functionality
- **Site List View** with DataTables (server-side processing)
- **CRUD Operations** (Create, Read, Update, Delete)
- **Site Dashboard** with 5 tabbed sections
- **Real-time Status Monitoring** (Online/Offline detection)
- **Access Control** (Admin vs User permissions)
- **Company & Division Organization**

### Dashboard Components
1. **Status Tab** - Overview with online/offline counts
2. **Gateway Tab** - RTU devices at the site
3. **Meter Tab** - All meters at the site
4. **Building Tab** - Building management
5. **Location Tab** - EE room locations

---

## 🏗️ Architecture

### Data Flow

```mermaid
flowchart TB
    User[User Browser]
    SiteList[Site List Page]
    DataTables[DataTables.js]
    Controller[CAMRSiteController]
    Model[SiteModel]
    DB[(Database)]
    
    User -->|1. Visit /site| SiteList
    SiteList -->|2. Initialize table| DataTables
    DataTables -->|3. AJAX request| Controller
    Controller -->|4. Check access| Model
    Model -->|5. Query sites| DB
    DB -->|6. Return data| Model
    Model -->|7. Calculate status| Controller
    Controller -->|8. JSON response| DataTables
    DataTables -->|9. Render rows| User
    
    User -->|Click site| Dashboard[Site Dashboard]
    Dashboard -->|Load tabs| Controller
    Controller -->|Count metrics| DB
```

### Database Relationships

```mermaid
erDiagram
    SITE ||--o{ BUILDING : contains
    SITE ||--o{ GATEWAY : has
    SITE ||--o{ METER : monitors
    SITE ||--o{ LOCATION : organizes
    SITE }o--|| COMPANY : belongs_to
    SITE }o--|| DIVISION : belongs_to
    USER }o--o{ SITE : accesses
    
    SITE {
        int site_id PK
        int company_idx FK
        int division_idx FK
        datetime last_log_update
    }
    
    BUILDING {
        int building_id PK
        int site_idx FK
        string building_code
        string building_description
    }
```

---

## 🔧 Core Methods

### 1. Site List View

**Method:** `site()`  
**Route:** `GET /site`  
**Purpose:** Load the main site management interface

```php
public function site() {
    if (Session::has('loginID')) {
        $title = 'Site Management';
        $WebPageSettingsdata = WebPageSettingsModel::first();
        $data = User::where('user_id', '=', Session::get('loginID'))->first();
        
        // Clear any existing site tab session
        if (Session::has('site_current_tab')) {
            Session::pull('site_current_tab');
        }
        
        // Load company and division dropdowns
        $division_data = DivisionModel::orderby('division_name')->get();
        $company_data = CompanyModel::orderby('company_name')->get();
        
        return view("amr.site", compact('data', 'title', 'division_data', 'company_data', 'WebPageSettingsdata'));
    }
}
```

**View Components:**
- Company/Division filter dropdowns
- "Create Site" button
- DataTables with server-side processing
- Action buttons (View, Edit, Delete)
- Status indicators (Online/Offline)

---

### 2. DataTables Server-Side Processing

**Method:** `getSiteForAdmin(Request $request)`  
**Route:** `GET /getSiteForAdmin` (AJAX)  
**Purpose:** Return JSON data for DataTables with access control

#### Access Control Pattern

```php
public function getSiteForAdmin(Request $request) {
    if ($request->ajax()) {
        $user_data = User::where('user_id', '=', Session::get('loginID'))->first();
        
        if ($user_data->user_access == 'ALL') {
            // ADMIN: Get all sites
            $user_site_access_data = SiteModel::join('meter_building_table', 'meter_building_table.site_idx', '=', 'meter_site.site_id')
                ->leftjoin('meter_division_table', 'meter_division_table.division_id', '=', 'meter_site.division_idx')
                ->leftjoin('meter_company_table', 'meter_company_table.company_id', '=', 'meter_site.company_idx')
                ->get([/* columns */]);
        } else {
            // REGULAR USER: Filter by user_access_group
            $user_site_access_data = SiteModel::join('meter_building_table', 'meter_building_table.site_idx', '=', 'meter_site.site_id')
                ->leftjoin('meter_division_table', 'meter_division_table.division_id', '=', 'meter_site.division_idx')
                ->leftjoin('meter_company_table', 'meter_company_table.company_id', '=', 'meter_site.company_idx')
                ->join('user_access_group', 'user_access_group.site_idx', '=', 'meter_site.site_id')
                ->where('user_idx', $user_data->user_id)
                ->get([/* columns */]);
        }
        
        return DataTables::of($user_site_access_data)
            ->addIndexColumn()
            ->addColumn('action', function($row) {
                // View, Edit, Delete buttons
            })
            ->addColumn('status', function($row) {
                // Online/Offline status
            })
            ->rawColumns(['status', 'action'])
            ->make(true);
    }
}
```

#### Columns Returned

| Column | Source | Description |
|--------|--------|-------------|
| `site_id` | `meter_site` | Primary key |
| `building_code` | `meter_building_table` | Site code |
| `building_description` | `meter_building_table` | Site name |
| `company_name` | `meter_company_table` | Company |
| `division_code` | `meter_division_table` | Division |
| `last_log_update` | `meter_site` | Last activity timestamp |
| `device_ip_range`, `ip_network`, `ip_netmask`, `ip_gateway` | `meter_building_table` | Network config |
| `cut_off` | `meter_building_table` | Billing cutoff date |

---

### 3. Online/Offline Status Detection

**Logic:** Calculate time difference between current time and `last_log_update`

```php
->addColumn('status', function($row) {
    $last_log_update = $row->last_log_update;
    
    // Parse timestamp
    $_date_format = strtotime($last_log_update);
    $date_format = date('Y-m-d H:i:s', $_date_format);
    
    // Get server time
    $_server_time = date('Y-m-d H:i:s');
    
    // Calculate difference
    $date1 = date_create($_server_time);
    $date2 = date_create($date_format);
    $diff = date_diff($date1, $date2);
    $days_last_active = $diff->format("%a");
    
    // Determine status
    if ($last_log_update == "0000/00/00 00:00") {
        $statusBtn = '<div style="color:black; font-weight:bold; text-align:center;" title="No Meter Connected on the Gateway/Spare">No Data</div>';
    } else if ($diff->format("%a") <= 0) {
        // Updated today = Online
        $statusBtn = '<a href="#" class="btn-circle btn-sm bi bi-cloud-check-fill btn_icon_table btn_icon_table_status_online" title="Last Status Update : '.$last_log_update.'"></a>';
    } else {
        // More than 1 day = Offline
        $statusBtn = '<a href="#" class="btn-circle btn-sm bi bi-cloud-slash-fill btn_icon_table btn_icon_table_status_offline" title="Offline Since : '.$last_log_update.'"></a>';
    }
    
    return '<div align="center" class="row_status_table_site">'.$statusBtn.'</div>';
})
```

**Status States:**
- 🟢 **Online** - Last update < 1 day ago
- 🔴 **Offline** - Last update >= 1 day ago
- ⚫ **No Data** - Never received data (`0000/00/00 00:00`)

---

### 4. Site Dashboard

**Method:** `site_details_2($siteID)`  
**Route:** `GET /site_details/{siteID}`  
**Purpose:** Comprehensive dashboard with all site information

#### Dashboard Features

**Tab Management:**
```php
$site_current_tab = Session::get('site_current_tab');

// Default to status tab
if ($site_current_tab == 'status' || $site_current_tab == '') {
    $status_tab = " active show";
    // ... other tabs inactive
} else if ($site_current_tab == 'gateway') {
    $gateway_tab = " active show";
    // ... other tabs inactive
}
// ... similar for meter, building, meterlocation tabs
```

**Dashboard Metrics Query:**
```php
$raw_query_offline = "SELECT 
    (SELECT COUNT(*) from `meter_rtu` where `site_idx` = ?) AS `total_gateway`,
    (SELECT COUNT(*) from `meter_rtu` where `site_idx` = ? and DATEDIFF(NOW(), meter_rtu.last_log_update) < 0) AS `online_gateway`,
    (SELECT COUNT(*) from `meter_rtu` where `site_idx` = ? and DATEDIFF(NOW(), meter_rtu.last_log_update) >= 1 OR (meter_rtu.last_log_update = '0000-00-00 00:00:00' AND `site_idx` = ?)) AS `offline_gateway`,
    (SELECT COUNT(*) from `meter_details` where `site_idx` = ?) AS `total_meter`,
    (SELECT COUNT(*) from `meter_details` where `site_idx` = ? and DATEDIFF(NOW(), meter_details.last_log_update) < 0) AS `online_meter`,
    (SELECT COUNT(*) from `meter_details` where `site_idx` = ? and DATEDIFF(NOW(), meter_details.last_log_update) >= 1 OR (meter_details.last_log_update = '0000-00-00 00:00:00' AND `site_idx` = ?)) AS `offline_meter`";

$offline_data = DB::select($raw_query_offline, [$siteID, $siteID, $siteID, $siteID, $siteID, $siteID, $siteID, $siteID]);
```

**Dashboard Components:**

| Tab | Content | Data Source |
|-----|---------|-------------|
| **Status** | Overview dashboard with counts | Raw SQL query |
| **Gateway** | Gateway list for this site | `CAMRGatewayController::getGateway()` |
| **Meter** | Meter list for this site | `CAMRMeterController::getMeter()` |
| **Building** | Building management | `CAMRBuildingController::get_Building()` |
| **Location** | EE room locations | `CAMRMeterLocationController::get_MeterLocation()` |

---

## 📝 CRUD Operations

### Create Site

**Method:** `create_site_post(Request $request)`  
**Route:** `POST /create_site_post`

**Validation Rules:**
```php
$request->validate([
    'building_code' => 'required|unique:meter_building_table',
    'building_description' => 'required',
    'company_idx' => 'required',
    'division_idx' => 'required',
    'ip_network' => 'required|ip',
    'ip_netmask' => 'required',
    'ip_gateway' => 'required|ip',
    'cut_off' => 'required|numeric|min:1|max:31'
]);
```

**Process:**
1. Validate input data
2. Create `SiteModel` record
3. Create associated `BuildingModel` record
4. Log activity with Spatie ActivityLog
5. Return JSON success response

### Update Site

**Method:** `update_site_post(Request $request)`  
**Route:** `POST /update_site_post`

**Process:**
1. Find existing site by `site_id`
2. Validate input (unique constraint excludes current record)
3. Update site and building records
4. Log activity
5. Return JSON response

### Delete Site

**Method:** `delete_site_confirmed(Request $request)`  
**Route:** `POST /delete_site_confirmed`

**Cascade Considerations:**
- Deletes site record
- Associated buildings, gateways, meters remain (orphaned)
- **Recommendation:** Add cascade delete or prevent deletion if child records exist

---

## 🔐 Security Features

### Session-Based Authentication

All routes require the `isLoggedIn` middleware:

```php
Route::get('/site', [CAMRSiteController::class, 'site'])
    ->name('site')
    ->middleware('isLoggedIn');
```

### Access Control Levels

**Admin (`user_access = 'ALL'`):**
- View all sites across all companies/divisions
- Full CRUD permissions
- Access to all dashboard tabs

**Regular User (`user_access = 'Selected'`):**
- View only sites in `user_access_group` table
- Limited CRUD based on site access
- Dashboard access restricted to assigned sites

### Activity Logging

All create, update, delete operations are logged:

```php
// In SiteModel
use Spatie\Activitylog\Traits\LogsActivity;

protected static $logAttributes = ['*'];
protected static $logOnlyDirty = true;
```

**Logged Information:**
- User who made the change (from session)
- Action performed (created, updated, deleted)
- Old and new values
- Timestamp

---

## 🎨 User Interface

### Site List Page

**Features:**
- Company/Division filter dropdowns
- Search functionality
- Sortable columns
- Pagination (server-side)
- Action buttons per row
- Status indicators

**DataTable Configuration:**
```javascript
$('#siteTable').DataTable({
    processing: true,
    serverSide: true,
    ajax: "{{ route('getSiteForAdmin') }}",
    columns: [
        { data: 'DT_RowIndex', name: 'DT_RowIndex' },
        { data: 'building_code', name: 'building_code' },
        { data: 'building_description', name: 'building_description' },
        { data: 'company_name', name: 'company_name' },
        { data: 'division_code', name: 'division_code' },
        { data: 'status', name: 'status', orderable: false },
        { data: 'action', name: 'action', orderable: false }
    ]
});
```

### Site Dashboard

**Layout:**
- **Header:** Site name, building code, company/division
- **Metrics Cards:** Total/Online/Offline counts for gateways and meters
- **Navigation Tabs:** Bootstrap tabs for switching between sections
- **Content Area:** DataTables or accordion views per tab

**Tab Navigation:**
```html
<ul class="nav nav-tabs" role="tablist">
    <li class="nav-item">
        <a class="nav-link {{$status_tab}}" data-bs-toggle="tab" href="#status">Status</a>
    </li>
    <li class="nav-item">
        <a class="nav-link {{$gateway_tab}}" data-bs-toggle="tab" href="#gateway">Gateways</a>
    </li>
    <!-- ... other tabs ... -->
</ul>
```

---

## 📊 Common Queries

### Get Site with Company and Division

```php
$site = SiteModel::join('meter_building_table', 'meter_building_table.site_idx', '=', 'meter_site.site_id')
    ->leftjoin('meter_division_table', 'meter_division_table.division_id', '=', 'meter_site.division_idx')
    ->leftjoin('meter_company_table', 'meter_company_table.company_id', '=', 'meter_site.company_idx')
    ->where('meter_site.site_id', $siteID)
    ->first();
```

### Get Sites for User

```php
$sites = SiteModel::join('user_access_group', 'user_access_group.site_idx', '=', 'meter_site.site_id')
    ->where('user_access_group.user_idx', $userId)
    ->get();
```

### Get Online/Offline Counts

```php
$metrics = DB::select("SELECT 
    (SELECT COUNT(*) from meter_rtu where site_idx = ? and DATEDIFF(NOW(), last_log_update) < 0) as online_gateways,
    (SELECT COUNT(*) from meter_rtu where site_idx = ? and DATEDIFF(NOW(), last_log_update) >= 1) as offline_gateways,
    (SELECT COUNT(*) from meter_details where site_idx = ? and DATEDIFF(NOW(), last_log_update) < 0) as online_meters,
    (SELECT COUNT(*) from meter_details where site_idx = ? and DATEDIFF(NOW(), last_log_update) >= 1) as offline_meters
", [$siteID, $siteID, $siteID, $siteID]);
```

---

## 🔧 Configuration

### Network Configuration

Each site has network settings for gateway connectivity:

| Field | Type | Description | Example |
|-------|------|-------------|---------||
| `device_ip_range` | String | IP range for devices | `192.168.1.0/24` |
| `ip_network` | IP Address | Network address | `192.168.1.0` |
| `ip_netmask` | String | Subnet mask | `255.255.255.0` |
| `ip_gateway` | IP Address | Gateway IP | `192.168.1.1` |

### Billing Configuration

| Field | Type | Description | Valid Range |
|-------|------|-------------|-----------|
| `cut_off` | Integer | Monthly billing cutoff day | 1-31 |

---

## 🐛 Troubleshooting

### Issue: Site shows "No Data" status

**Cause:** No gateways have posted data yet, or `last_log_update` is `0000-00-00 00:00:00`

**Solution:**
1. Check if gateways are configured and running
2. Verify gateway network connectivity
3. Check `meter_rtu.last_log_update` for the site's gateways
4. Review gateway device API logs

### Issue: User cannot see expected sites

**Cause:** User access not configured in `user_access_group` table

**Solution:**
1. Go to User Management → Site Access Control
2. Assign the user to specific sites
3. Or change `user_access` to `'ALL'` for admin access

### Issue: Status counts don't match

**Cause:** Orphaned meters/gateways from deleted sites

**Solution:**
```sql
-- Find orphaned gateways
SELECT * FROM meter_rtu WHERE site_idx NOT IN (SELECT site_id FROM meter_site);

-- Find orphaned meters
SELECT * FROM meter_details WHERE site_idx NOT IN (SELECT site_id FROM meter_site);
```

---

## 📚 Related Documentation

- [Gateway Management](gateway-management.md) - Managing RTU devices
- [Meter Management](meter-management.md) - Managing meters
- [Building Management](building-management.md) - Building organization
- [Location Management](meter-location-management.md) - EE room locations
- [Data Flow](../data-flow.md) - System data flow patterns
- [Database Schema](../database-schema.md) - Table structures
- [Models](../models.md) - Eloquent relationships

---

**Controller:** CAMRSiteController  
**Routes:** `/site`, `/getSiteForAdmin`, `/site_details/{id}`  
**Methods:** 10+ methods for CRUD and dashboard  
**Status Detection:** Real-time online/offline monitoring
