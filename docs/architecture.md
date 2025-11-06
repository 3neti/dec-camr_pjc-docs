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

### Gateway Data Collection

```mermaid
flowchart LR
    Gateway[RTU Gateway]
    API[Gateway Device API]
    Controller[CAMRGatewayDeviceController]
    Model[MeterDataModel]
    LiveData[(live_meter_data)]
    HistData[(meter_data)]
    
    Gateway -->|HTTP POST JSON| API
    API --> Controller
    Controller --> Model
    Model --> LiveData
    Model --> HistData
```

### Report Generation Flow

```mermaid
flowchart TB
    User[User]
    ReportView[Report Blade View]
    Controller[Report Controller]
    Query[Eloquent Query]
    Excel[Excel Export]
    
    User -->|Request Report| ReportView
    ReportView -->|Form Submit| Controller
    Controller -->|Build Query| Query
    Query -->|Get Data| Controller
    Controller -->|Generate| Excel
    Excel -->|Download| User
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
