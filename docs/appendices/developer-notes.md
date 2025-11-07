# 💻 Developer Notes

Technical insights, architecture decisions, and best practices for developers maintaining and enhancing the CAMR PJC system.

---

## 📋 System Architecture Overview

### MVC Pattern

CAMR follows Laravel's MVC (Model-View-Controller) architecture:

```
app/
├── Http/Controllers/          # Business logic
├── Models/                    # Data layer (Eloquent ORM)
resources/
└── views/                     # Presentation layer (Blade templates)
```

### Key Design Decisions

1. **Session-based authentication** (not JWT/tokens)  
   Rationale: Traditional web app, not SPA. Simpler for non-technical users.

2. **Database-driven session storage** (not file/cookie)  
   Rationale: Better scalability and persistent sessions across server restarts.

3. **Server-side DataTables processing**  
   Rationale: Large datasets (millions of meter_data rows) require server-side pagination.

4. **Base64 logo storage in LONGBLOB**  
   Rationale: Simplifies deployment (no file storage management), instant UI updates.

5. **No API authentication for gateways**  
   Rationale: Internal network only, MAC address provides device identification.

---

## 🗄️ Database Design Patterns

### Composite Index Strategy

Critical for performance with millions of meter_data rows:

```sql
CREATE INDEX idx_meter_data_composite ON meter_data(meter_id, datetime);
```

**Why this works**:
- Most queries filter by `meter_id` first, then `datetime`
- Enables index-only scans for common queries
- Reduces disk I/O by 90%+

### Single-Row Tables

**Pattern**: `web_page_settings` has no primary key

```php
protected $primaryKey = null;  // WebPageSettingsModel
```

**Usage**:
```php
$settings = WebPageSettingsModel::first();  // Always returns ONE row
$settings->update(['navigation_header_title' => 'New Title']);
```

**Rationale**: Simplifies configuration management (no need to find correct config ID).

### Activity Logging Pattern

All models use Spatie Activity Log for audit trails:

```php
use LogsActivity;

protected static $logName = 'Site Details';
protected static $logOnlyDirty = true;  // Only log changed fields
protected static $logAttributes = ['site_name', 'site_address', ...];
```

**Performance tip**: Set `logOnlyDirty = true` to reduce log table growth.

---

## 🔧 Laravel-Specific Patterns

### Eloquent Relationships

**Avoid N+1 queries** with eager loading:

```php
// Bad: N+1 query problem
$sites = SiteModel::all();
foreach ($sites as $site) {
    echo $site->gateways->count();  // Queries database N times
}

// Good: Eager loading
$sites = SiteModel::with('gateways')->all();
foreach ($sites as $site) {
    echo $site->gateways->count();  // Uses pre-loaded data
}
```

### Query Optimization

**Use selectRaw for aggregations**:

```php
// Calculates in database (fast)
$consumption = MeterDataModel::selectRaw('
        DATE(datetime) as date,
        MAX(active_energy) - MIN(active_energy) as daily_consumption
    ')
    ->groupBy('date')
    ->get();
```

### Validation Best Practices

**Always validate unique constraints**:

```php
$request->validate([
    'meter_name' => 'required|unique:meter_table,meter_name,'.$meter_id.',meter_id',
    //                                                          ^^^^^^^^^^  ^^^^^^^^^^
    //                                                          Exclude     Primary
    //                                                          this ID     key name
]);
```

---

## 📊 Report Generation Patterns

### SAP Report Cutoff Time

**Critical constant**: `10:14:59`

```php
// SAPReportController.php lines 107, 111, 243, 247
$start_date = $request->year . '-' . $request->month . '-01 10:14:59';
$end_date = date('Y-m-t', strtotime($start_date)) . ' 10:14:59';
```

**Why 10:14:59?**
- Gateway polls every 15 minutes (e.g., 10:00, 10:15, 10:30)
- 14-minute buffer ensures 10:00 reading is captured
- Consistency with SAP billing requirements

**To modify**: Search codebase for `10:14:59` and update all occurrences.

### Export Performance

**For large exports** (> 100,000 rows):

```php
// 1. Chunk the query
Excel::download(new RAWReportExport($data), 'report.xlsx', null, [
    'chunk_size' => 1000  // Process 1000 rows at a time
]);

// 2. Increase PHP limits
ini_set('max_execution_time', 300);
ini_set('memory_limit', '512M');

// 3. Use queued exports for very large datasets
Excel::queue(new RAWReportExport($data), 'report.xlsx')->chain([
    new NotifyUserOfCompletedExport($user),
]);
```

---

## 🔐 Security Considerations

### Session Security

**Current implementation**:
- Session key: `loginID` (stores `user_id`)
- Driver: `database` (sessions table)
- Lifetime: `120 minutes` (2 hours)

**Security measures**:
```php
// Check authentication
if (Session::has('loginID')) {
    // Authenticated
}

// Hash passwords (never store plaintext)
Hash::make($password);  // bcrypt
Hash::check($password, $user->password);
```

### Access Control Pattern

**Admin vs Regular User**:

```php
// Admin: user_access = 'ALL'
$sites = SiteModel::all();  // Access all sites

// Regular User: user_access = 'Selected'
$sites = SiteModel::join('user_access_group', 'meter_site_table.site_id', '=', 'user_access_group.site_id_fk')
    ->where('user_access_group.user_id_fk', $user_id)
    ->get();  // Only authorized sites
```

### SQL Injection Prevention

**Always use parameterized queries**:

```php
// BAD: SQL injection vulnerable
DB::select("SELECT * FROM meter_table WHERE meter_id = $meter_id");

// GOOD: Parameterized
DB::select("SELECT * FROM meter_table WHERE meter_id = ?", [$meter_id]);

// BEST: Eloquent ORM
MeterModel::where('meter_id', $meter_id)->get();
```

---

## 🌐 Gateway Integration Patterns

### MAC Address Identification

Gateways are identified by MAC address in API calls:

```php
// GatewayDeviceAPIController.php
$gateway = GatewayModel::where('gateway_mac', $request->gateway_mac)->first();
```

**Format**: `AA:BB:CC:DD:EE:FF` (case-insensitive, colon-separated)

### 15-Minute Polling Cycle

Gateways poll meters every 15 minutes:

```
00:00 -> 00:15 -> 00:30 -> 00:45 -> 01:00 -> ...
```

**Implication for reporting**:
- Expected: 96 data points per meter per day (24 hours × 4 readings/hour)
- Missing data detection: `COUNT(*) < 96` for a given day

### Bulk Data Insert Pattern

```php
// Efficient: Single insert for multiple meters
DB::table('meter_data')->insert($meter_data_array);

// Less efficient: Loop with individual inserts
foreach ($meter_data_array as $data) {
    DB::table('meter_data')->insert($data);  // Avoid this
}
```

---

## 🎨 Frontend Patterns

### DataTables Server-Side Processing

**Standard implementation**:

```php
// Controller
public function getMeterList(Request $request) {
    $data = MeterModel::select('meter_id', 'meter_name', 'meter_multiplier');
    
    return DataTables::of($data)
        ->addIndexColumn()
        ->addColumn('action', function($row) {
            return '<a href="#" data-id="'.$row->meter_id.'" class="btn-edit">Edit</a>';
        })
        ->rawColumns(['action'])  // Prevent HTML escaping
        ->make(true);
}
```

**Frontend (JavaScript)**:

```javascript
$('#meterTable').DataTable({
    processing: true,
    serverSide: true,
    ajax: '/api/meter-list',
    columns: [
        { data: 'meter_id', name: 'meter_id' },
        { data: 'meter_name', name: 'meter_name' },
        { data: 'action', name: 'action', orderable: false, searchable: false }
    ]
});
```

### AJAX Form Submission Pattern

**Prevents page reload, provides instant feedback**:

```javascript
$('#createMeterForm').on('submit', function(e) {
    e.preventDefault();
    
    $.ajax({
        url: '/meter/create',
        method: 'POST',
        data: $(this).serialize(),
        success: function(response) {
            // Reload DataTable
            $('#meterTable').DataTable().ajax.reload();
            
            // Close modal
            $('#createMeterModal').modal('hide');
            
            // Show success message
            toastr.success(response.success);
        },
        error: function(xhr) {
            // Show validation errors
            let errors = xhr.responseJSON.errors;
            for (let field in errors) {
                toastr.error(errors[field][0]);
            }
        }
    });
});
```

---

## 🔍 Debugging Tips

### Enable Query Log

```php
// In controller method
\DB::enableQueryLog();

// Your code here
$sites = SiteModel::with('gateways')->get();

// View queries
dd(\DB::getQueryLog());
```

### Laravel Debug Bar

```bash
# Install (development only)
composer require barryvdh/laravel-debugbar --dev

# Automatically shows:
# - Queries and execution time
# - Memory usage
# - View rendering time
# - Session data
```

### Common Debugging Patterns

```php
// 1. Dump and die
dd($variable);

// 2. Dump without stopping
dump($variable);

// 3. Log to laravel.log
\Log::info('Debug message', ['data' => $variable]);

// 4. Check if relationship is loaded
$site->relationLoaded('gateways');  // true/false
```

---

## 📈 Performance Optimization

### Caching Strategy

```php
// Cache expensive queries
$sites = Cache::remember('all_sites', 3600, function () {
    return SiteModel::with('gateways', 'meters')->get();
});

// Clear cache when data changes
Cache::forget('all_sites');

// Or use cache tags
Cache::tags(['sites'])->flush();
```

### Database Indexing

**Check missing indexes**:

```sql
-- Find slow queries
SELECT * FROM information_schema.PROCESSLIST WHERE Time > 5;

-- Check index usage
EXPLAIN SELECT * FROM meter_data WHERE meter_id = 1 AND datetime > '2024-01-01';

-- Add composite index if needed
CREATE INDEX idx_meter_datetime ON meter_data(meter_id, datetime);
```

---

## 🚀 Deployment Best Practices

### Pre-Deployment Checklist

```bash
# 1. Clear caches
php artisan config:clear
php artisan cache:clear
php artisan view:clear

# 2. Optimize for production
php artisan config:cache
php artisan route:cache
php artisan view:cache

# 3. Run migrations
php artisan migrate --force

# 4. Set production environment
APP_ENV=production
APP_DEBUG=false
```

### Post-Deployment Verification

```bash
# 1. Check Laravel can connect to database
php artisan migrate:status

# 2. Test key routes
curl http://[server]/api/gateway-heartbeat

# 3. Monitor logs for errors
tail -f storage/logs/laravel.log

# 4. Verify permissions
chmod -R 775 storage bootstrap/cache
chown -R www-data:www-data storage bootstrap/cache
```

---

## 📚 Recommended Reading

### Laravel Documentation
- [Eloquent Relationships](https://laravel.com/docs/8.x/eloquent-relationships)
- [Query Builder](https://laravel.com/docs/8.x/queries)
- [Validation](https://laravel.com/docs/8.x/validation)
- [Task Scheduling](https://laravel.com/docs/8.x/scheduling)

### CAMR-Specific Docs
- [Database Schema](../database-schema.md)
- [Models Documentation](../models.md)
- [Gateway Device API](../api/gateway-device-api.md)
- [Troubleshooting](../maintenance/troubleshooting.md)

---

## 📞 Developer Contact

For technical questions or architecture decisions:

- **Lead Developer**: [developer-email@example.com]
- **System Architect**: [architect-email@example.com]
- **Code Repository**: [git-repo-url]

---

**Property:** PJC  
**Framework:** Laravel 8  
**Last Updated:** 2024-11-07  
**Document Version:** 1.0
