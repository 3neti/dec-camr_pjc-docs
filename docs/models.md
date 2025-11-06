# Eloquent Models

## 📋 Overview

This document provides comprehensive documentation of all Eloquent ORM models used in the CAMR PJC application, including their properties, relationships, and usage patterns.

## 📊 Model Inventory

The application uses **14 Eloquent models** organized into functional groups:

### Organizational Models (2)
- `CompanyModel` - Company records
- `DivisionModel` - Business divisions

### Core Entity Models (5)
- `SiteModel` - Property sites
- `BuildingModel` - Buildings within sites
- `MeterLocationModel` - EE room locations
- `GatewayModel` - RTU/Gateway devices
- `MeterModel` - Individual meters

### Data Models (3)
- `MeterDataModel` - Historical readings
- *(Live meter data - no dedicated model)*
- *(Load profile - no dedicated model)*

### User Models (3)
- `User` - User accounts (extends Authenticatable)
- `UserAccountModel` - User management
- `UserSiteAccessModel` - Site permissions

### System Models (1)
- `ConfigurationFileModel` - Meter configurations
- `WebPageSettingsModel` - UI customization

## 📝 Model Details

### 1. CompanyModel

**Table:** `meter_company_table`  
**Primary Key:** `company_id`

**Purpose:** Represents top-level organizational entities.

```php path=/Users/rli/Documents/DEC/camr_pjc-main/camr_pjc-main/app/Models/CompanyModel.php start=9
class CompanyModel extends Model
{
    use LogsActivity;
    
    protected $table = 'meter_company_table';
    protected $primaryKey = 'company_id';
    
    protected $fillable = [
        'company_code',
        'company_name',
        'created_at',
        'created_by_user_idx',
        'updated_at',
        'modified_by_user_idx'
    ];
    
    // Activity logging configuration
    protected static $logName = 'Company Details';
    protected static $logOnlyDirty = true;
}
```

**Relationships:**
```php path=null start=null
public function divisions()
{
    return $this->hasMany(DivisionModel::class, 'company_idx', 'company_id');
}

public function sites()
{
    return $this->hasMany(SiteModel::class, 'company_idx', 'company_id');
}
```

---

### 2. DivisionModel

**Table:** `meter_division_table`  
**Primary Key:** `division_id`

**Purpose:** Represents business divisions within a company.

```php path=/Users/rli/Documents/DEC/camr_pjc-main/camr_pjc-main/app/Models/DivisionModel.php start=9
class DivisionModel extends Model
{
    use LogsActivity;
    
    protected $table = 'meter_division_table';
    protected $primaryKey = 'division_id';
    
    protected $fillable = [
        'division_code',
        'division_name',
        'created_at',
        'created_by_user_idx',
        'updated_at',
        'modified_by_user_idx'
    ];
}
```

**Relationships:**
```php path=null start=null
public function company()
{
    return $this->belongsTo(CompanyModel::class, 'company_idx', 'company_id');
}

public function sites()
{
    return $this->hasMany(SiteModel::class, 'division_idx', 'division_id');
}
```

---

### 3. SiteModel

**Table:** `meter_site`  
**Primary Key:** `site_id`

**Purpose:** Represents physical property locations (malls, buildings).

```php path=/Users/rli/Documents/DEC/camr_pjc-main/camr_pjc-main/app/Models/SiteModel.php start=10
class SiteModel extends Model
{
    use LogsActivity;
    
    protected $table = 'meter_site';
    protected $primaryKey = 'site_id';
    
    protected $fillable = [
        'division_idx',
        'company_idx',
        'building_idx',
        'site_code',
        'created_at',
        'created_by_user_idx',
        'updated_at',
        'modified_by_user_idx'
    ];
}
```

**Relationships:**
```php path=null start=null
// Belongs to relationships
public function company()
{
    return $this->belongsTo(CompanyModel::class, 'company_idx', 'company_id');
}

public function division()
{
    return $this->belongsTo(DivisionModel::class, 'division_idx', 'division_id');
}

// Has many relationships
public function buildings()
{
    return $this->hasMany(BuildingModel::class, 'site_idx', 'site_id');
}

public function gateways()
{
    return $this->hasMany(GatewayModel::class, 'site_idx', 'site_id');
}

public function meters()
{
    return $this->hasMany(MeterModel::class, 'site_idx', 'site_id');
}

public function locations()
{
    return $this->hasMany(MeterLocationModel::class, 'site_idx', 'site_id');
}

public function userAccess()
{
    return $this->hasMany(UserSiteAccessModel::class, 'site_idx', 'site_id');
}
```

---

### 4. BuildingModel

**Table:** `meter_building_table`  
**Primary Key:** `building_id`

**Purpose:** Represents buildings or structures within a site.

```php path=/Users/rli/Documents/DEC/camr_pjc-main/camr_pjc-main/app/Models/BuildingModel.php start=9
class BuildingModel extends Model
{
    use LogsActivity;
    
    protected $table = 'meter_building_table';
    protected $primaryKey = 'building_id';
    
    protected $fillable = [
        'site_idx',
        'building_code',
        'building_description',
        'cut_off',
        'device_ip_range',
        'ip_network',
        'ip_netmask',
        'ip_gateway',
        'created_at',
        'created_by_user_idx',
        'updated_at',
        'modified_by_user_idx'
    ];
}
```

**Relationships:**
```php path=null start=null
public function site()
{
    return $this->belongsTo(SiteModel::class, 'site_idx', 'site_id');
}

public function locations()
{
    return $this->hasMany(MeterLocationModel::class, 'building_id', 'building_id');
}

public function meters()
{
    return $this->hasMany(MeterModel::class, 'building_idx', 'building_id');
}
```

---

### 5. MeterLocationModel

**Table:** `meter_location_table`  
**Primary Key:** `location_id`

**Purpose:** Represents specific EE room locations within buildings.

```php path=/Users/rli/Documents/DEC/camr_pjc-main/camr_pjc-main/app/Models/MeterLocationModel.php start=9
class MeterLocationModel extends Model
{
    use LogsActivity;
    
    protected $table = 'meter_location_table';
    protected $primaryKey = 'location_id';
    
    protected $fillable = [
        'site_idx',
        'location_code',
        'location_description',
        'created_at',
        'created_by_user_idx',
        'updated_at',
        'modified_by_user_idx'
    ];
}
```

**Relationships:**
```php path=null start=null
public function site()
{
    return $this->belongsTo(SiteModel::class, 'site_idx', 'site_id');
}

public function building()
{
    return $this->belongsTo(BuildingModel::class, 'building_id', 'building_id');
}

public function meters()
{
    return $this->hasMany(MeterModel::class, 'location_idx', 'location_id');
}

public function gateways()
{
    return $this->hasMany(GatewayModel::class, 'location_idx', 'location_id');
}
```

---

### 6. GatewayModel

**Table:** `meter_rtu`  
**Primary Key:** `rtu_id`

**Purpose:** Represents RTU/Gateway devices that collect meter data.

```php path=/Users/rli/Documents/DEC/camr_pjc-main/camr_pjc-main/app/Models/GatewayModel.php start=9
class GatewayModel extends Model
{
    use LogsActivity;
    
    protected $table = 'meter_rtu';
    protected $primaryKey = 'rtu_id';
    
    protected $fillable = [
        'gateway_sn',
        'gateway_mac',
        'gateway_ip',
        'rtu_physical_location',
        'update_rtu',
        'update_rtu_location',
        'update_rtu_ssh',
        'update_rtu_force_lp',
        'idf_number',
        'switch_name',
        'idf_port',
        'last_log_update',
        'soft_rev',
        'created_at',
        'created_by_user_idx',
        'updated_at',
        'modified_by_user_idx'
    ];
}
```

**Relationships:**
```php path=null start=null
public function site()
{
    return $this->belongsTo(SiteModel::class, 'site_idx', 'site_id');
}

public function location()
{
    return $this->belongsTo(MeterLocationModel::class, 'location_idx', 'location_id');
}

public function meters()
{
    return $this->hasMany(MeterModel::class, 'rtu_idx', 'rtu_id');
}
```

---

### 7. MeterModel

**Table:** `meter_details`  
**Primary Key:** `meter_id`

**Purpose:** Represents individual electricity meters.

```php path=/Users/rli/Documents/DEC/camr_pjc-main/camr_pjc-main/app/Models/MeterModel.php start=9
class MeterModel extends Model
{
    use LogsActivity;
    
    protected $table = 'meter_details';
    protected $primaryKey = 'meter_id';
    
    protected $fillable = [
        'site_idx',
        'rtu_idx',
        'location_idx',
        'config_idx',
        'site_code',
        'meter_name',
        'meter_name_addressable',
        'meter_default_name',
        'meter_type',
        'meter_brand',
        'meter_role',
        'usage_type',
        'meter_remarks',
        'customer_name',
        'meter_multiplier',
        'meter_status',
        'created_at',
        'created_by_user_idx',
        'updated_at',
        'modified_by_user_idx'
    ];
}
```

**Relationships:**
```php path=null start=null
public function site()
{
    return $this->belongsTo(SiteModel::class, 'site_idx', 'site_id');
}

public function gateway()
{
    return $this->belongsTo(GatewayModel::class, 'rtu_idx', 'rtu_id');
}

public function location()
{
    return $this->belongsTo(MeterLocationModel::class, 'location_idx', 'location_id');
}

public function building()
{
    return $this->belongsTo(BuildingModel::class, 'building_idx', 'building_id');
}

public function configuration()
{
    return $this->belongsTo(ConfigurationFileModel::class, 'config_idx', 'config_id');
}

public function meterData()
{
    return $this->hasMany(MeterDataModel::class, 'meter_id', 'meter_name');
}

public function liveMeterData()
{
    return $this->hasOne(LiveMeterData::class, 'meter_id', 'meter_name');
}
```

---

### 8. User

**Table:** `user_tb`  
**Primary Key:** `user_id`

**Purpose:** User authentication and account management.

**Extends:** `Illuminate\Foundation\Auth\User as Authenticatable`

```php path=/Users/rli/Documents/DEC/camr_pjc-main/camr_pjc-main/app/Models/User.php start=11
class User extends Authenticatable
{
    protected $table = 'user_tb';
    
    protected $fillable = [
        'user_real_name',
        'user_name',
        'user_password',
    ];
    
    protected $hidden = [
        'user_password',
        'remember_token'
    ];
}
```

**Relationships:**
```php path=null start=null
public function siteAccess()
{
    return $this->hasMany(UserSiteAccessModel::class, 'user_idx', 'user_id');
}
```

---

## 🔗 Relationship Diagram

```mermaid
erDiagram
    COMPANY ||--o{ DIVISION : has
    DIVISION ||--o{ SITE : has
    SITE ||--o{ BUILDING : has
    SITE ||--o{ GATEWAY : has
    SITE ||--o{ LOCATION : has
    BUILDING ||--o{ LOCATION : has
    GATEWAY ||--o{ METER : has
    LOCATION ||--o{ METER : has
    SITE ||--o{ METER : has
    METER ||--o{ METER_DATA : generates
    METER ||--|| LIVE_DATA : has
    USER ||--o{ USER_SITE_ACCESS : has
    SITE ||--o{ USER_SITE_ACCESS : has
    CONFIG ||--o{ METER : configures
```

## 🔍 Common Model Patterns

### Activity Logging

All models (except User) use **Spatie Activity Log** trait:

```php path=null start=null
use LogsActivity;

public function tapActivity(Activity $activity, string $eventName)
{
    $activity->causer_id = Session::get('loginID');
}

protected static $logName = 'Model Name';
protected static $logOnlyDirty = true;
protected static $logAttributes = [/* tracked fields */];
```

**Benefits:**
- Automatic audit trail
- Track who made changes
- Track what was changed
- Query activity history

### Timestamps

All models use Laravel's automatic timestamps:
- `created_at` - Auto-set on creation
- `updated_at` - Auto-updated on modification

Additional tracking fields:
- `created_by_user_idx` - User who created
- `modified_by_user_idx` - User who last modified

### Fillable vs Guarded

All models use `$fillable` (whitelist approach) rather than `$guarded` for mass assignment protection.

## 📊 Usage Examples

### Querying with Relationships

```php path=null start=null
// Get site with all related data
$site = SiteModel::with([
    'company',
    'division', 
    'buildings.locations',
    'gateways.meters',
    'meters.meterData'
])->find($siteId);

// Get all meters for a site with gateway info
$meters = MeterModel::where('site_idx', $siteId)
    ->with(['gateway', 'location', 'building'])
    ->get();

// Get offline gateways
$offlineGateways = GatewayModel::where('site_idx', $siteId)
    ->where(function($query) {
        $query->where('last_log_update', '<', now()->subHours(24))
              ->orWhere('last_log_update', '0000-00-00 00:00:00');
    })
    ->with('site')
    ->get();
```

### Creating Records

```php path=null start=null
// Create a new site
$site = SiteModel::create([
    'division_idx' => $divisionId,
    'company_idx' => $companyId,
    'site_code' => 'SITE001',
    'created_by_user_idx' => $userId,
    'created_at' => now(),
]);

// Create gateway with relationship
$gateway = new GatewayModel([
    'gateway_sn' => 'RTU123456',
    'gateway_mac' => '00:11:22:33:44:55',
    'gateway_ip' => '192.168.1.100',
    'created_by_user_idx' => $userId,
]);
$site->gateways()->save($gateway);
```

### Updating Records

```php path=null start=null
// Update with activity logging
$meter = MeterModel::find($meterId);
$meter->update([
    'meter_status' => 'Active',
    'customer_name' => 'New Tenant',
    'modified_by_user_idx' => $userId,
]);
// Activity is automatically logged
```

### Complex Queries

```php path=null start=null
// Get sites with meter count
$sites = SiteModel::withCount('meters')
    ->having('meters_count', '>', 0)
    ->get();

// Get meters with latest reading
$meters = MeterModel::select('meter_details.*')
    ->leftJoin('live_meter_data', 'meter_details.meter_name', '=', 'live_meter_data.meter_id')
    ->where('meter_details.site_idx', $siteId)
    ->get();
```

## 🔐 Model Security

### Mass Assignment Protection

```php path=null start=null
// Only fillable fields can be mass-assigned
$site = SiteModel::create($request->all()); // Safe

// Primary keys and non-fillable fields are protected
$site = SiteModel::create([
    'site_id' => 999, // Ignored - not in fillable
    'site_code' => 'SITE001', // Accepted - in fillable
]);
```

### Query Scopes

```php path=null start=null
// Add to model for reusable queries
public function scopeActive($query)
{
    return $query->where('deleted_at', null);
}

public function scopeForUser($query, $userId)
{
    return $query->whereHas('userAccess', function($q) use ($userId) {
        $q->where('user_idx', $userId);
    });
}

// Usage
$activeSites = SiteModel::active()->forUser($userId)->get();
```

## 📚 Related Documentation

- [Database Schema](database-schema.md) - Table structures
- [Application Architecture](architecture.md) - MVC overview
- [Site Management](modules/site-management.md) - Using SiteModel
- [Gateway Management](modules/gateway-management.md) - Using GatewayModel
- [Meter Management](modules/meter-management.md) - Using MeterModel

---

**Property:** PJC  
**Framework:** Laravel 8 Eloquent ORM  
**Total Models:** 14  
**Activity Logging:** Spatie ActivityLog
