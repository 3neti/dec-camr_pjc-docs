# Application Architecture

## 📋 Overview

This document describes the architecture and structure of the CAMR PJC application, built on Laravel 8's MVC (Model-View-Controller) pattern.

## 🏛️ Architectural Pattern

### MVC Architecture

The application follows Laravel's MVC pattern with clear separation of concerns:

```mermaid
flowchart LR
    User[User/Browser]
    Routes[Routes]
    Middleware[Middleware]
    Controller[Controller]
    Model[Model]
    View[Blade View]
    Database[(Database)]
    
    User -->|HTTP Request| Routes
    Routes --> Middleware
    Middleware --> Controller
    Controller --> Model
    Model --> Database
    Database --> Model
    Model --> Controller
    Controller --> View
    View -->|HTTP Response| User
```

**Components:**

- **Models** - Data layer (Eloquent ORM)
- **Views** - Presentation layer (Blade templates)
- **Controllers** - Business logic layer
- **Routes** - Request routing
- **Middleware** - Request/response filtering

## 📂 Directory Structure

### Root Level

```
camr_pjc-main/
├── app/                  # Application core
├── bootstrap/            # Framework bootstrap
├── config/               # Configuration files
├── database/             # Migrations, seeds, factories
├── public/               # Web root (index.php, assets)
├── resources/            # Views, raw assets
├── routes/               # Route definitions
├── storage/              # Logs, cache, uploads
├── tests/                # Unit and feature tests
├── vendor/               # Composer dependencies
├── .env                  # Environment configuration
├── artisan               # CLI tool
├── composer.json         # PHP dependencies
├── package.json          # NPM dependencies
└── webpack.mix.js        # Asset compilation
```

### App Directory

```
app/
├── Console/
│   └── Kernel.php        # Command scheduler
├── Exceptions/
│   └── Handler.php       # Exception handling
├── Http/
│   ├── Controllers/      # 28 controllers
│   ├── Middleware/       # 12 middleware classes
│   └── Kernel.php        # HTTP kernel
├── Mail/
│   └── [Mail classes]    # Email templates
├── Models/               # 14 Eloquent models
└── Providers/            # Service providers
```

## 🎮 Controllers

### Controller Organization

The application has **28 controllers** organized by functionality:

#### Core Management Controllers

| Controller | Purpose | Key Methods |
|------------|---------|-------------|
| `CAMRSiteController` | Site management | `site()`, `create_site_post()`, `update_site_post()`, `site_details_2()` |
| `CAMRGatewayController` | Gateway/RTU management | `getGateway()`, `create_gateway_post()`, `update_gateway_post()`, `import_meters()` |
| `CAMRMeterController` | Meter management | `getMeter()`, `create_meter_post()`, `update_meter_post()` |
| `CAMRBuildingController` | Building management | `get_Building()`, `create_building_post()`, `update_building_post()` |
| `CAMRMeterLocationController` | Location management | `get_MeterLocation()`, `create_meter_location_post()` |

#### Report Controllers

| Controller | Purpose | Key Methods |
|------------|---------|-------------|
| `SAPReportController` | SAP report generation | `sap_report()`, `generate_sap_report()`, `generate_sap_report_excel()` |
| `RAWReportController` | Raw data reports | `raw_report()`, `generate_raw_report()`, `generate_raw_report_excel()` |
| `SiteReportController` | Site-specific reports | `site_report()`, `generate_site_report()` |
| `ConsumptionReportController` | Consumption analysis | `generate_consumption_report()` |
| `DemandReportController` | Demand analysis | `generate_demand_report()` |
| `OfflineReportController` | Offline device reports | `download_offline_gateway()`, `download_offline_meter()` |
| `SiteAsBuiltController` | Infrastructure reports | `generate_site_asbuilt()` |

#### Configuration Controllers

| Controller | Purpose | Key Methods |
|------------|---------|-------------|
| `CompanyController` | Company management | CRUD operations |
| `DivisionController` | Division management | CRUD operations |
| `ConfigurationFileController` | Meter config files | CRUD operations |
| `ReportSettingsController` | Report configuration | `generate_building_list()`, `generate_meter_list()` |
| `CAMRWebpageController` | Web UI customization | Settings management |

#### User & Authentication

| Controller | Purpose | Key Methods |
|------------|---------|-------------|
| `CAMRUserAuthController` | Authentication | `login()`, `loginUser()`, `logout()`, `passwordreset()` |
| `UserController` | User management | CRUD operations |
| `UserSiteAccessController` | Site access control | Manage user permissions |

#### API Controllers

| Controller | Purpose | Key Methods |
|------------|---------|-------------|
| `CAMRGatewayDeviceController` | Gateway device API | Receive meter data from RTUs |
| `LoadProfileController` | Load profile data | Receive load profile data |

#### Utility Controllers

| Controller | Purpose |
|------------|----------|
| `EmailController` | Email operations |
| `ReportController` | Base report functionality |
| `Controller` | Base controller class |

### Controller Structure Example

```php path=/Users/rli/Documents/DEC/camr_pjc-main/camr_pjc-main/app/Http/Controllers/CAMRSiteController.php start=null
class CAMRSiteController extends Controller
{
    // Display site list page
    public function site()
    {
        // Check user authentication and permissions
        // Return site list view with data
    }
    
    // Get sites for admin (DataTables)
    public function getSiteForAdmin(Request $request)
    {
        // Build query with Eloquent
        // Return JSON for DataTables
    }
    
    // Create new site
    public function create_site_post(Request $request)
    {
        // Validate input
        // Create site record
        // Log activity
        // Return response
    }
    
    // Site details dashboard
    public function site_details_2($siteID)
    {
        // Load site data
        // Load related gateways, meters
        // Return dashboard view
    }
}
```

## 📊 Models

### Eloquent Models

The application has **14 Eloquent models** representing database tables:

#### Organizational Models

```
CompanyModel          → meter_company_table
DivisionModel         → meter_division_table
```

#### Core Entity Models

```
SiteModel             → meter_site
BuildingModel         → meter_building_table
MeterLocationModel    → meter_location_table
GatewayModel          → meter_rtu
MeterModel            → meter_details
```

#### Data Models

```
MeterDataModel        → meter_data
(LiveMeterData)       → live_meter_data
(LoadProfile)         → load_profile
```

#### User Models

```
User                  → user_tb
UserAccountModel      → user_tb (alias)
UserSiteAccessModel   → user_access_group
```

#### System Models

```
ConfigurationFileModel → meter_configuration_file
WebPageSettingsModel   → web_page_settings
```

### Model Relationships

```php path=null start=null
// Example: SiteModel relationships
class SiteModel extends Model
{
    // One site has many gateways
    public function gateways()
    {
        return $this->hasMany(GatewayModel::class, 'site_idx');
    }
    
    // One site has many meters
    public function meters()
    {
        return $this->hasMany(MeterModel::class, 'site_idx');
    }
    
    // One site has many buildings
    public function buildings()
    {
        return $this->hasMany(BuildingModel::class, 'site_idx');
    }
    
    // Site belongs to a company
    public function company()
    {
        return $this->belongsTo(CompanyModel::class, 'company_idx');
    }
    
    // Site belongs to a division
    public function division()
    {
        return $this->belongsTo(DivisionModel::class, 'division_idx');
    }
}
```

## 🚦 Middleware

### Authentication Middleware

| Middleware | Purpose | Usage |
|------------|---------|-------|
| `CAMRAuthCheck` | Check if user is logged in | Applied to protected routes |
| `CAMRAlreadyLoggedIn` | Redirect if already authenticated | Applied to login page |
| `Authenticate` | Laravel default auth | Standard authentication |
| `RedirectIfAuthenticated` | Guest middleware | Standard guest pages |

### Built-in Laravel Middleware

| Middleware | Purpose |
|------------|----------|
| `EncryptCookies` | Encrypt/decrypt cookies |
| `VerifyCsrfToken` | CSRF token validation |
| `TrimStrings` | Trim input strings |
| `TrustProxies` | Trusted proxy configuration |
| `TrustHosts` | Trusted host configuration |
| `CheckForMaintenanceMode` | Maintenance mode check |

### Middleware Application

```php path=/Users/rli/Documents/DEC/camr_pjc-main/camr_pjc-main/routes/web.php start=null
// Protected route example
Route::get('/site', [CAMRSiteController::class, 'site'])
    ->name('site')
    ->middleware('isLoggedIn');

// Guest route example
Route::get('/', [CAMRUserAuthController::class, 'login'])
    ->middleware('alreadyLoggedIn');
```

## 🛋️ Routes

### Route Organization

**File:** `routes/web.php`

Routes are organized by functionality:

1. **Authentication Routes** - Login, logout, password reset
2. **Site Management Routes** - CRUD for sites
3. **Gateway Management Routes** - CRUD for gateways
4. **Meter Management Routes** - CRUD for meters
5. **Building Management Routes** - CRUD for buildings
6. **Location Management Routes** - CRUD for locations
7. **Report Routes** - Various report generation
8. **Configuration Routes** - System configuration
9. **API Routes** - Gateway device endpoints

### Route Examples

```php path=/Users/rli/Documents/DEC/camr_pjc-main/camr_pjc-main/routes/web.php start=null
// Authentication
Route::post('login-user', [CAMRUserAuthController::class, 'loginUser'])->name('login-user');

// Site Management
Route::get('/site', [CAMRSiteController::class, 'site'])->name('site')->middleware('isLoggedIn');
Route::post('/create_site_post', [CAMRSiteController::class, 'create_site_post'])
    ->name('create_site_post')->middleware('isLoggedIn');

// Gateway Management
Route::get('getGateway/', [CAMRGatewayController::class, 'getGateway'])
    ->name('getGateway')->middleware('isLoggedIn');

// Reports
Route::get('/sap_report/', [SAPReportController::class, 'sap_report'])
    ->name('SAPReport')->middleware('isLoggedIn');
```

### Route Naming Convention

- **GET routes:** Descriptive names (e.g., `site`, `getGateway`)
- **POST routes:** Action-based names (e.g., `create_site_post`, `update_meter_post`)
- **Named routes:** Used for URL generation in views

## 🎨 Views (Blade Templates)

### View Organization

```
resources/views/
├── layouts/
│   ├── app.blade.php        # Main layout
│   └── navigation.blade.php # Navigation components
├── auth/
│   ├── login.blade.php      # Login page
│   └── password-reset.blade.php
├── site/
│   ├── list.blade.php       # Site list
│   └── details.blade.php    # Site dashboard
├── gateway/
│   └── [gateway views]
├── meter/
│   └── [meter views]
├── reports/
│   ├── sap.blade.php
│   ├── raw.blade.php
│   └── [other report views]
└── components/
    └── [reusable components]
```

### Blade Features Used

- **Template Inheritance:** `@extends`, `@section`, `@yield`
- **Components:** Reusable UI elements
- **Directives:** `@if`, `@foreach`, `@auth`
- **CSRF Protection:** `@csrf` token
- **Asset Management:** `asset()`, `route()` helpers

## 🔄 Request Flow

### Typical Request Lifecycle

```mermaid
sequenceDiagram
    participant Browser
    participant Route
    participant Middleware
    participant Controller
    participant Model
    participant Database
    participant View
    
    Browser->>Route: HTTP Request
    Route->>Middleware: Route Match
    Middleware->>Middleware: Check Auth
    Middleware->>Controller: Pass Request
    Controller->>Model: Query Data
    Model->>Database: SQL Query
    Database->>Model: Result Set
    Model->>Controller: Eloquent Collection
    Controller->>View: Pass Data
    View->>Browser: HTML Response
```

### Example: Viewing Site List

1. **Request:** User navigates to `/site`
2. **Route:** Matches `Route::get('/site', ...)`
3. **Middleware:** `isLoggedIn` checks session
4. **Controller:** `CAMRSiteController@site()`
5. **Model:** Queries `SiteModel` with joins
6. **View:** Renders `site/list.blade.php`
7. **Response:** HTML with DataTable
8. **AJAX:** DataTables makes server-side request
9. **Controller:** `getSiteForAdmin()` returns JSON
10. **Response:** Table populated with data

## 📦 Service Providers

### Registered Providers

```
app/Providers/
├── AppServiceProvider       # Application services
├── AuthServiceProvider      # Authentication services
├── EventServiceProvider     # Event listeners
├── RouteServiceProvider     # Route registration
└── BroadcastServiceProvider # Broadcasting
```

### Service Provider Purpose

- **Dependency Injection:** Bind interfaces to implementations
- **Configuration:** Set up services
- **Bootstrapping:** Initialize application components

## 💾 Data Flow

### Overview

The CAMR PJC system has **three primary data flows**:

1. **Gateway Data Collection** - RTU devices POST meter readings to the server
2. **User Interface Operations** - Web users manage sites, gateways, and meters
3. **Report Generation** - Users generate and download various reports

---

### 1. Gateway Data Collection Flow

#### Architecture Diagram

```mermaid
flowchart TB
    subgraph Field["🏭 Field Devices"]
        Meter1[Meter 1]
        Meter2[Meter 2]
        Meter3[Meter N]
        Gateway[RTU Gateway Device]
    end
    
    subgraph Server["☁️ CAMR Server"]
        API[Gateway Device API Endpoints]
        Controller[CAMRGatewayDeviceController]
        Model[MeterDataModel]
        Storage[File Storage]
    end
    
    subgraph Database["💾 Database"]
        MeterData[(meter_data)]
        LiveData[(live_meter_data)]
        LoadProfile[(load_profile)]
    end
    
    Meter1 -.->|Modbus/Serial| Gateway
    Meter2 -.->|Modbus/Serial| Gateway
    Meter3 -.->|Modbus/Serial| Gateway
    
    Gateway -->|1. Check Time| API
    Gateway -->|2. Check Config Update| API
    Gateway -->|3. Download Meter List CSV| API
    Gateway -->|4. POST Meter Data| API
    Gateway -->|5. Upload Load Profile CSV| API
    
    API --> Controller
    Controller --> Model
    Controller --> Storage
    Model --> MeterData
    Model --> LiveData
    Storage --> LoadProfile
```

#### Data Collection Endpoints

**File:** `app/Http/Controllers/CAMRGatewayDeviceController.php`

The gateway device controller provides **8 API endpoints** for RTU communication:

| Endpoint | Method | Purpose | Response |
|----------|--------|---------|----------|
| `/gateway_device/check_time/{mac}` | GET | Sync gateway time | Server timestamp |
| `/gateway_device/csv_update_status/{mac}` | GET | Check if meter list needs update | `0` or `1` |
| `/gateway_device/csv_download/{mac}` | GET | Download meter configuration CSV | CSV content |
| `/gateway_device/csv_update_status_reset/{mac}` | POST | Reset CSV download flag | Success |
| `/gateway_device/site_code_update_status/{mac}` | GET | Check if site code needs update | `0` or `1` |
| `/gateway_device/site_code_download/{mac}` | GET | Download site code | Site code string |
| `/gateway_device/http_post_server` | POST | **Receive meter data** | "OK, timestamp" |
| `/gateway_device/force_load_profile_status/{mac}` | GET | Check if LP collection forced | `0` or `1` |

#### Meter Data POST Flow

**Endpoint:** `POST /gateway_device/http_post_server`

**No Authentication Required** - These endpoints are designed for internal network access by RTU devices.

```mermaid
sequenceDiagram
    participant Gateway as RTU Gateway
    participant API as Gateway API
    participant Controller as CAMRGatewayDeviceController
    participant Model as MeterDataModel
    participant DB as Database
    
    Gateway->>API: POST /http_post_server
    Note over Gateway,API: Sends 40+ parameters<br/>(vrms, irms, watt, wh_total, etc.)
    
    API->>Controller: Route to http_post_server()
    Controller->>Controller: Extract & validate parameters
    Controller->>Controller: Convert strings to numbers
    
    alt save_to_meter_data = 1
        Controller->>Model: Create MeterDataModel instance
        Note over Controller,Model: Saves to meter_data<br/>(historical data)
        Model->>DB: INSERT into meter_data
    else save_to_meter_data = 0
        Controller->>Model: Create MeterDataModel instance
        Note over Controller,Model: Saves to live_meter_data<br/>(latest readings only)
        Model->>DB: INSERT/UPDATE live_meter_data
    end
    
    DB-->>Model: Success
    Model-->>Controller: Saved
    Controller-->>Gateway: "OK, 2024-01-15 10:30:45"
```

#### Meter Data Parameters

The gateway sends **40+ electrical parameters** per reading:

```php path=/Users/rli/Documents/DEC/camr_pjc-main/camr_pjc-main/app/Http/Controllers/CAMRGatewayDeviceController.php start=214
// Voltage & Current
$vrms_a = $request->vrms_a + 0;  // Phase A voltage
$vrms_b = $request->vrms_b + 0;  // Phase B voltage
$vrms_c = $request->vrms_c + 0;  // Phase C voltage
$irms_a = $request->irms_a + 0;  // Phase A current
$irms_b = $request->irms_b + 0;  // Phase B current
$irms_c = $request->irms_c + 0;  // Phase C current

// Power Measurements
$freq = $request->freq + 0;      // Frequency
$pf = $request->pf + 0;          // Power factor
$watt = $request->watt + 0;      // Active power (W)
$va = $request->va + 0;          // Apparent power (VA)
$var = $request->var + 0;        // Reactive power (VAR)

// Energy Registers
$wh_del = $request->wh_del + 0;       // Delivered energy
$wh_rec = $request->wh_rec + 0;       // Received energy
$wh_net = $request->wh_net + 0;       // Net energy
$wh_total = $request->wh_total + 0;   // Total energy (billing)

// Demand Values
$max_del_kw_dmd = $request->max_del_kw_dmd + 0;  // Max delivered demand
$max_rec_kw_dmd = $request->max_rec_kw_dmd + 0;  // Max received demand

// Gateway Information
$gateway_mac = $request->gateway_mac;  // Gateway MAC address
$meter_id = $request->meter_id;        // Meter identifier
$location = $request->location;        // Site code
$datetime = $request->datetime;        // Reading timestamp
```

#### Load Profile Upload Flow

**Endpoint:** `POST /api/load_profile`  
**Controller:** `LoadProfileController@LoadProfile()`

Gateways upload load profile CSV files containing time-series data:

```mermaid
flowchart LR
    Gateway[RTU Gateway]
    API[Load Profile API]
    Controller[LoadProfileController]
    Storage[File Storage]
    FileSystem[(storage/app/files/)]
    
    Gateway -->|POST CSV File| API
    API --> Controller
    Controller -->|Validate CSV| Controller
    Controller -->|Store File| Storage
    Storage --> FileSystem
```

**File Storage Pattern:**
```
storage/app/files/{site_code}/{date}/{meter_name}.csv
```

---

### 2. User Authentication & Session Flow

#### Login Flow

```mermaid
sequenceDiagram
    participant User as User Browser
    participant Route as Routes
    participant Middleware as alreadyLoggedIn
    participant Controller as CAMRUserAuthController
    participant Model as User Model
    participant DB as Database
    participant Session as Session Store
    
    User->>Route: GET /
    Route->>Middleware: Check if logged in
    
    alt Already logged in
        Middleware->>User: Redirect to /site
    else Not logged in
        Middleware->>Controller: login()
        Controller->>User: Show login.blade.php
    end
    
    User->>Route: POST /login-user
    Route->>Controller: loginUser(request)
    Controller->>Controller: Validate credentials
    Controller->>Model: Query user by username
    Model->>DB: SELECT * FROM user_tb
    DB-->>Model: User record
    Model-->>Controller: User object
    
    Controller->>Controller: Hash::check(password)
    
    alt Password correct
        Controller->>Session: put('loginID', user_id)
        Session-->>Controller: Stored
        Controller->>User: redirect('site')
    else Password incorrect
        Controller->>User: back()->with('fail', 'Incorrect Password')
    end
```

#### Session-Based Authentication

**All protected routes use session-based authentication:**

```php path=/Users/rli/Documents/DEC/camr_pjc-main/camr_pjc-main/app/Http/Controllers/CAMRUserAuthController.php start=26
public function loginUser(Request $request) {
    $request->validate([
        'user_name' => 'required|min:1|max:50',
        'InputPassword' => 'required|min:6|max:50'
    ]);
    
    $user = User::where('user_name', '=', $request->user_name)->first();
    
    if ($user) {
        if (Hash::check($request->InputPassword, $user->user_password)) {
            // Store user ID in session
            $request->session()->put('loginID', $user->user_id);
            return redirect('site');
        }
    }
}
```

**Session Storage:**
- **Driver:** Database (sessions table)
- **Session Key:** `loginID`
- **Session Value:** `user_id`

---

### 3. User Management Data Flow

#### Site List with DataTables (Server-Side Processing)

```mermaid
sequenceDiagram
    participant Browser as User Browser
    participant View as Blade View
    participant DataTable as DataTables.js
    participant Route as Routes
    participant Middleware as isLoggedIn
    participant Controller as CAMRSiteController
    participant Session as Session
    participant Model as SiteModel
    participant DB as Database
    
    Browser->>Route: GET /site
    Route->>Middleware: Check authentication
    Middleware->>Session: get('loginID')
    
    alt Not logged in
        Middleware->>Browser: Redirect to /
    else Logged in
        Middleware->>Controller: site()
        Controller->>Session: get('loginID')
        Controller->>Model: Query User
        Model->>DB: Get user details
        DB-->>Controller: User data + access level
        Controller->>View: Return site.blade.php
        View->>Browser: Render HTML + DataTables
    end
    
    Browser->>DataTable: Initialize table
    DataTable->>Route: AJAX GET /getSiteForAdmin
    Route->>Controller: getSiteForAdmin()
    Controller->>Session: get('loginID')
    Controller->>Model: Query User access
    
    alt Admin (access = 'ALL')
        Controller->>Model: Get all sites
    else User (access = 'Selected')
        Controller->>Model: Join with user_access_group
        Note over Controller,Model: Only sites user has access to
    end
    
    Model->>DB: Complex JOIN query
    Note over Model,DB: Joins: site, building, gateway,<br/>meter, company, division
    DB-->>Model: Result set
    Model-->>Controller: Site collection
    Controller->>Controller: Calculate online/offline status
    Controller->>DataTable: Return JSON
    DataTable->>Browser: Render table rows
```

#### Access Control Pattern

All management controllers follow this pattern:

```php path=/Users/rli/Documents/DEC/camr_pjc-main/camr_pjc-main/app/Http/Controllers/CAMRSiteController.php start=null
public function getSiteForAdmin(Request $request) {
    if (Session::has('loginID')) {
        $data = User::where('user_id', '=', Session::get('loginID'))->first();
        
        // Check user access level
        if ($data->user_access == 'ALL') {
            // Admin: Get all sites
            $query = SiteModel::select(/*...*/)
                ->leftjoin('meter_company_table', /*...*/);
        } else {
            // Regular user: Filter by access
            $query = SiteModel::select(/*...*/)
                ->join('user_access_group', 'user_access_group.site_idx', '=', 'meter_site.site_id')
                ->where('user_access_group.user_idx', $data->user_id);
        }
        
        return DataTables::of($query)->make(true);
    }
}
```

---

### 4. Report Generation Flow

#### SAP Report Generation (Detailed Example)

```mermaid
flowchart TB
    subgraph Browser["🖥️ User Browser"]
        ReportPage[SAP Report Page]
        Form[Date Range Form]
        Table[DataTables Preview]
        DownloadBtn[Download Excel Button]
    end
    
    subgraph Server["⚙️ Laravel Server"]
        Controller[SAPReportController]
        Query[Complex SQL Query]
        Excel[PhpSpreadsheet]
    end
    
    subgraph Database["💾 Database"]
        Sites[(meter_site)]
        Buildings[(meter_building_table)]
        Meters[(meter_details)]
        MeterData[(meter_data)]
    end
    
    ReportPage -->|1. Load| Controller
    Controller -->|2. Query sites/buildings| Sites
    Sites -->|3. Return options| ReportPage
    
    Form -->|4. Submit (AJAX)| Controller
    Controller -->|5. Validate dates| Controller
    Controller -->|6. Build query| Query
    
    Query -->|7a. Get meter list| Meters
    Query -->|7b. Get current readings| MeterData
    Query -->|7c. Get previous readings| MeterData
    Query -->|7d. Calculate consumption| Query
    
    Query -->|8. Return JSON| Table
    Table -->|9. Display preview| Browser
    
    DownloadBtn -->|10. Request Excel| Controller
    Controller -->|11. Fetch data again| Query
    Query -->|12. Generate Excel| Excel
    Excel -->|13. Download .xlsx| Browser
```

#### SAP Report Query Logic

**File:** `app/Http/Controllers/SAPReportController.php`

The SAP report uses **complex subqueries** to get historical data:

```php path=/Users/rli/Documents/DEC/camr_pjc-main/camr_pjc-main/app/Http/Controllers/SAPReportController.php start=113
$data = MeterModel::selectRaw("meter_details.meter_name, meter_details.customer_name")
    // Get current reading (as of selected date)
    ->selectRaw("(SELECT `wh_total` FROM `meter_data` 
                  WHERE `location` = '$building_code' 
                  AND `meter_id` = meter_details.meter_name 
                  AND `datetime` <= '$start_date' 
                  ORDER BY `datetime` DESC LIMIT 1) as `current_reading`")
    
    // Get previous month reading (30 days ago)
    ->selectRaw("(SELECT `wh_total` FROM `meter_data` 
                  WHERE `location` = '$building_code' 
                  AND `meter_id` = meter_details.meter_name 
                  AND `datetime` <= '$prev_month_date' 
                  ORDER BY `datetime` DESC LIMIT 1) as `prev_reading`")
    
    ->where('meter_details.site_idx', $site_id)
    ->where('meter_details.meter_status', 'Active')
    ->get();

// Calculate consumption in controller
foreach ($data as $meter) {
    $current_consumption = ($meter->current_reading * $meter->meter_multiplier) 
                         - ($meter->prev_reading * $meter->meter_multiplier);
}
```

#### Report Types & Data Sources

| Report Type | Controller | Primary Data Source | Export Format |
|-------------|------------|---------------------|---------------|
| SAP Report | `SAPReportController` | `meter_data` (monthly consumption) | Excel |
| RAW Report | `RAWReportController` | `meter_data` (raw readings) | Excel |
| Site Report | `SiteReportController` | `meter_data` (site summary) | Excel |
| Consumption | `ConsumptionReportController` | `meter_data` (time-series) | Excel |
| Demand | `DemandReportController` | `meter_data` (max demand) | Excel |
| Offline Report | `OfflineReportController` | `meter_rtu`, `meter_details` (status) | Excel |
| Site As-Built | `SiteAsBuiltController` | All infrastructure tables | Excel |

---

### 5. CRUD Operations Data Flow

#### Create/Update Pattern (Example: Site Creation)

```mermaid
sequenceDiagram
    participant User as User Browser
    participant Modal as Bootstrap Modal
    participant Form as Form with CSRF
    participant Route as POST Route
    participant Controller as CAMRSiteController
    participant Validator as Laravel Validator
    participant Model as SiteModel
    participant Activity as Spatie ActivityLog
    participant DB as Database
    participant Response as JSON Response
    
    User->>Modal: Click "Create Site" button
    Modal->>Form: Show form
    Form->>User: Display fields
    User->>Form: Fill site details
    Form->>Route: POST /create_site_post
    Route->>Controller: create_site_post(request)
    
    Controller->>Validator: Validate input
    alt Validation fails
        Validator->>Response: Return errors (422)
        Response->>Form: Show validation errors
    else Validation passes
        Controller->>Model: Create new SiteModel
        Model->>DB: INSERT INTO meter_site
        DB-->>Model: site_id (auto-increment)
        Model->>Activity: Log creation
        Activity->>DB: INSERT INTO activity_log
        Model-->>Controller: Success
        Controller->>Response: Return success JSON
        Response->>User: Show success toast
        User->>User: Refresh DataTable
    end
```

#### Activity Logging

All CRUD operations are logged using **Spatie ActivityLog**:

```php path=null start=null
use Spatie\Activitylog\Traits\LogsActivity;

class SiteModel extends Model
{
    use LogsActivity;
    
    protected static $logAttributes = ['*'];
    protected static $logOnlyDirty = true;
    
    // Automatically logs:
    // - created (when new site created)
    // - updated (when site modified)
    // - deleted (when site removed)
}
```

Activity log captures:
- **User:** Who made the change (via session)
- **Action:** created, updated, deleted
- **Model:** What was changed (e.g., SiteModel)
- **Attributes:** Old and new values
- **Timestamp:** When it happened

---

### 6. Real-Time Status Updates

#### Online/Offline Detection Logic

```mermaid
flowchart TB
    RTU[RTU Gateway]
    PostData[POST Meter Data]
    Controller[CAMRGatewayDeviceController]
    UpdateTimestamp[Update last_log_update]
    
    StatusCheck[Site Dashboard]
    Query[SQL Query]
    Calculate[Calculate DATEDIFF]
    
    Display{Display Status}
    Online[🟢 Online]
    Offline[🔴 Offline]
    NoData[⚫ No Data]
    
    RTU --> PostData
    PostData --> Controller
    Controller --> UpdateTimestamp
    
    StatusCheck --> Query
    Query --> Calculate
    
    Calculate -->|DATEDIFF < 1 day| Display
    Calculate -->|DATEDIFF >= 1 day| Display
    Calculate -->|last_log_update = '0000-00-00'| Display
    
    Display -->|< 1 day| Online
    Display -->|>= 1 day| Offline
    Display -->|Never| NoData
```

**Status Logic:**

```php path=/Users/rli/Documents/DEC/camr_pjc-main/camr_pjc-main/app/Http/Controllers/CAMRSiteController.php start=236
if ($last_log_update == "0000/00/00 00:00") {
    // No meter connected or spare gateway
    $status = 'No Data';
} else if ($days_since_last_update <= 0) {
    // Updated today = Online
    $status = 'Online';
} else {
    // More than 1 day = Offline
    $status = 'Offline';
}
```

---

### 7. Configuration Update Flow (Gateway Management)

#### Dynamic Meter List Update

```mermaid
sequenceDiagram
    participant Admin as Admin User
    participant Web as Web Interface
    participant DB as Database
    participant Gateway as RTU Gateway
    participant API as Gateway API
    
    Admin->>Web: Add/Remove meter from gateway
    Web->>DB: UPDATE meter_details
    Web->>DB: Set update_rtu = 1 for gateway
    DB-->>Web: Success
    
    Note over Gateway: Next polling cycle (15 min)
    
    Gateway->>API: GET /csv_update_status/{mac}
    API->>DB: SELECT update_rtu WHERE gateway_mac = {mac}
    DB-->>API: update_rtu = 1
    API-->>Gateway: Return "1"
    
    Gateway->>API: GET /csv_download/{mac}
    API->>DB: Query active meters for gateway
    DB-->>API: Meter list with config files
    API-->>Gateway: Return CSV content
    Note over Gateway: meter_name,config_file,address<br/>Meter1,schneider.xml,1<br/>Meter2,siemens.xml,2
    
    Gateway->>Gateway: Update local meter list
    Gateway->>Gateway: Restart data collection
    
    Gateway->>API: POST /csv_update_status_reset/{mac}
    API->>DB: UPDATE update_rtu = 0
    DB-->>API: Success
```

---

### 8. Data Retention & Archival

#### Data Growth Pattern

```
Assumptions:
- 500 meters
- 15-minute intervals (96 readings/day)
- 40 columns per reading
- ~1 KB per row

Daily growth: 500 meters × 96 readings × 1 KB = 48 MB/day
Monthly growth: 48 MB × 30 days = 1.44 GB/month
Yearly growth: 1.44 GB × 12 months = 17.28 GB/year
```

#### Recommended Archival Strategy

```mermaid
flowchart LR
    subgraph Current["🟢 Current Data"]
        Live[live_meter_data]
        Recent[meter_data<br/>Last 90 days]
    end
    
    subgraph Archive["📦 Archived Data"]
        Historical[meter_data_archive<br/>>90 days]
    end
    
    subgraph Backup["💾 Backup"]
        S3[Cloud Storage]
        Tape[Tape Backup]
    end
    
    Live -->|Real-time| Recent
    Recent -->|Monthly job| Historical
    Historical -->|Yearly| S3
    Historical -->|Yearly| Tape
```

## 🔍 Code Organization Principles

### Single Responsibility

- Each controller handles one resource type
- Models represent single database tables
- Middleware performs one specific check

### DRY (Don't Repeat Yourself)

- Blade components for reusable UI
- Base controller for shared functionality
- Helper functions for common operations

### Separation of Concerns

- **Models:** Data access only
- **Controllers:** Business logic
- **Views:** Presentation only
- **Middleware:** Request filtering

## 🛠️ Configuration

### Configuration Files

```
config/
├── app.php          # Application settings
├── database.php     # Database connections
├── mail.php         # Email configuration
├── session.php      # Session settings
├── filesystems.php  # Storage configuration
└── datatables.php   # DataTables settings
```

### Environment-based Configuration

- **Development:** `.env` with debug enabled
- **Production:** `.env` with optimizations
- **Testing:** `.env.testing` for tests

## 📈 Performance Considerations

### Database Optimization

- **Eager Loading:** Prevent N+1 queries
- **Query Optimization:** Use joins instead of multiple queries
- **Indexing:** Database indexes on foreign keys
- **Chunking:** Process large datasets in chunks

### Caching Strategy

```php path=null start=null
// Configuration caching
php artisan config:cache

// Route caching
php artisan route:cache

// View caching
php artisan view:cache
```

### Asset Optimization

- **Minification:** Laravel Mix minifies JS/CSS in production
- **Versioning:** Cache busting with Mix versioning
- **CDN:** Consider CDN for static assets

## 🔐 Security Architecture

### Defense Layers

```mermaid
flowchart TB
    Request[HTTP Request]
    HTTPS[HTTPS/TLS]
    CSRF[CSRF Protection]
    Auth[Authentication]
    Authz[Authorization]
    Validation[Input Validation]
    Eloquent[Eloquent ORM]
    Database[(Database)]
    
    Request --> HTTPS
    HTTPS --> CSRF
    CSRF --> Auth
    Auth --> Authz
    Authz --> Validation
    Validation --> Eloquent
    Eloquent --> Database
```

### Security Measures

1. **HTTPS:** Encrypt data in transit
2. **CSRF Tokens:** Prevent cross-site attacks
3. **Authentication:** Session-based login
4. **Authorization:** Role-based access control
5. **Input Validation:** Sanitize all inputs
6. **SQL Injection Prevention:** Eloquent parameterized queries
7. **XSS Prevention:** Blade template escaping
8. **Password Hashing:** Bcrypt algorithm

## 📚 Related Documentation

- [Technology Stack](technology-stack.md) - Technologies used
- [Database Schema](database-schema.md) - Database structure
- [Models](models.md) - Eloquent models details
- [Installation](installation.md) - Setup guide

---

**Property:** PJC  
**Framework:** Laravel 8 (MVC)  
**Controllers:** 28  
**Models:** 14  
**Middleware:** 12
